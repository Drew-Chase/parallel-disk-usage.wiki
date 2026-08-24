# Sizes and Formatting

Three modules cooperate to answer the question "how big is this file, and how should that number be
printed": `size` defines the units, `get_size` decides how a unit is read off a file, and
`bytes_format` decides how it is rendered.

## The `Size` trait

`size::Size` is the bound that every measurement unit satisfies. It requires the usual arithmetic
and ordering operations, plus multiplication by the unsigned integer types, so that trees can be
summed, compared, and scaled.

```rust
pub trait Size: /* Debug + Default + Copy + Ord + Add + Sub + Sum + ... */ {
    type Inner: From<Self> + Into<Self> + Mul<Self, Output = Self>;
    type DisplayFormat: Copy;
    type DisplayOutput: Display;
    fn display(self, input: Self::DisplayFormat) -> Self::DisplayOutput;
}
```

* `Inner` is the underlying primitive, always `u64` for the built-in units.
* `DisplayFormat` is the configuration that rendering needs.
* `display` renders the value.

The trait is implemented for exactly two types. There is no reason to implement it yourself unless
you are inventing a new unit.

## `Bytes` and `Blocks`

Both are `#[repr(transparent)]`-style newtypes over `u64` with the same small API.

| Item | `Bytes` | `Blocks` |
| --- | --- | --- |
| Meaning | A count of bytes. | A count of 512-byte filesystem blocks. |
| `DisplayFormat` | `BytesFormat` | `()` |
| `DisplayOutput` | `bytes_format::Output` | `u64` |

```rust
use parallel_disk_usage::size::{Bytes, Size};
use parallel_disk_usage::bytes_format::BytesFormat;

let size = Bytes::new(1_500_000);
assert_eq!(size.inner(), 1_500_000);
assert_eq!(size.display(BytesFormat::MetricUnits).to_string(), "1.5M");
```

`new` and `inner` are both `const fn`. `From<u64>` and `Into<u64>` are derived, so `1234.into()`
and `size.into()` work wherever the target type is unambiguous. Addition, subtraction, `Sum`, and
multiplication by `u8` through `u64` and `usize` are all available, which is what lets the tree
arithmetic and hardlink deduplication be written naturally.

## `GetSize`

`get_size::GetSize` maps a `std::fs::Metadata` to a size. It is the parameter that decides whether
`pdu` reports apparent size or on-disk usage.

```rust
pub trait GetSize {
    type Size;
    fn get_size(&self, metadata: &Metadata) -> Self::Size;
}
```

| Implementation | `Size` | Returns | Platform |
| --- | --- | --- | --- |
| `GetApparentSize` | `Bytes` | `metadata.len()`, the logical file length. | All |
| `GetBlockSize` | `Bytes` | `metadata.blocks() * 512`, the space actually occupied. | Unix only |
| `GetBlockCount` | `Blocks` | `metadata.blocks()`. | Unix only |

The difference matters for sparse files and for files whose tail does not fill a block.
`GetApparentSize` reports what an application would read; `GetBlockSize` reports what the
filesystem spends. Because the block-based implementations depend on
`std::os::unix::fs::MetadataExt`, cross-platform code must gate them behind `#[cfg(unix)]`.

All three are zero-sized types, so passing them by value into `FsTreeBuilder` costs nothing.

### Writing your own

Any custom rule for what counts as size is a `GetSize` implementation. For example, counting files
rather than bytes:

```rust
use parallel_disk_usage::get_size::GetSize;
use parallel_disk_usage::size::Blocks;
use std::fs::Metadata;

#[derive(Clone, Copy)]
struct CountFiles;

impl GetSize for CountFiles {
    type Size = Blocks;
    fn get_size(&self, metadata: &Metadata) -> Self::Size {
        if metadata.is_dir() { Blocks::new(0) } else { Blocks::new(1) }
    }
}
```

`FsTreeBuilder` requires the getter to be `Sync`, and the CLI's `Sub` additionally requires `Copy`.
Keep implementations stateless.

## Formatting bytes

`bytes_format::BytesFormat` is the `DisplayFormat` of `Bytes` and mirrors the `--bytes-format`
flag.

| Variant | Behaviour | Example for 1,500,000 |
| --- | --- | --- |
| `PlainNumber` | The raw count, no unit. | `1500000` |
| `MetricUnits` | Powers of 1000. | `1.5M` |
| `BinaryUnits` | Powers of 1024. | `1.4M` |

`BytesFormat::format(bytes) -> Output` performs the conversion, and is what `Bytes::display` calls.

```rust
use parallel_disk_usage::bytes_format::BytesFormat;

assert_eq!(BytesFormat::MetricUnits.format(1_500_000).to_string(), "1.5M");
assert_eq!(BytesFormat::PlainNumber.format(1_500_000).to_string(), "1500000");
```

### The pieces underneath

* `bytes_format::Formatter` performs the scaling. It is constructed with a scale base, and the
  constants `formatter::METRIC` and `formatter::BINARY` cover the two standard ones. The bases
  themselves are `scale_base::METRIC` (1000) and `scale_base::BINARY` (1024).
* `Formatter::parse_value(value)` returns a `ParsedValue`, which is either `Small { value }` for
  anything below the scale base or `Big { coefficient, unit, scale, exponent }` otherwise. The unit
  is one of `K`, `M`, `G`, `T`, or `P`.
* `bytes_format::Output` is the `Display` type: either `PlainNumber(u64)` or `Units(ParsedValue)`.

`ParsedValue` renders `Big` with one decimal place and pads `Small` with trailing spaces so that a
column of values lines up. Use `Formatter` directly when you want the components rather than the
rendered string:

```rust
use parallel_disk_usage::bytes_format::{ParsedValue, formatter::BINARY};

match BINARY.parse_value(3_221_225_472) {
    ParsedValue::Big { coefficient, unit, exponent, .. } => {
        assert_eq!(unit, 'G');
        assert_eq!(exponent, 3);
        assert!((coefficient - 3.0).abs() < f32::EPSILON);
    }
    ParsedValue::Small { .. } => unreachable!(),
}
```

## Choosing a unit at run time

Because `Size` is a trait and the builders are generic over it, the choice of unit is made at
compile time within any one call. A program that must decide at run time, as `pdu` does, ends up
with one code path per unit. The CLI resolves this by dispatching once in `app::Sub` and then
running fully monomorphized code. Mirror that structure rather than trying to box the size type,
since `Size` is not object-safe.
