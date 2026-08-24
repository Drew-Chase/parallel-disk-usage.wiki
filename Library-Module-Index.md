# Module Index

A map of the `parallel_disk_usage` crate. Items marked *(cli)*, *(json)*, or *(unix)* are
conditional; see [Feature Flags](Library-Feature-Flags).

The generated rustdoc for the crate lives at
[docs.rs/parallel-disk-usage](https://docs.rs/parallel-disk-usage). This page is a guide to which
module to open, not a replacement for it.

## Measurement

### `fs_tree_builder`

`FsTreeBuilder` walks a real directory tree. Covered in
[Building Trees](Library-Building-Trees#fstreebuilder).

### `tree_builder`

`TreeBuilder` and `Info`. The generic parallel recursion underneath `FsTreeBuilder`. Covered in
[Building Trees](Library-Building-Trees#treebuilder).

### `get_size`

`GetSize`, and the implementations `GetApparentSize`, `GetBlockSize` *(unix)*, and
`GetBlockCount` *(unix)*. Covered in
[Sizes and Formatting](Library-Sizes-And-Formatting#getsize).

## The tree

### `data_tree`

`DataTree`, the measured tree, along with its constructors, getters, and the parallel `par_sort_by`
and `par_retain` transformations.

* `data_tree::reflection` holds `Reflection`, also exported as `DataTreeReflection`, and
  `ConversionError`.

Covered in [DataTree](Library-DataTree).

### `size`

The `Size` trait and the units `Bytes` and `Blocks`. Covered in
[Sizes and Formatting](Library-Sizes-And-Formatting#the-size-trait).

### `os_string_display`

`OsStringDisplay`, the name type that `FsTreeBuilder` produces. It wraps an `OsString`, displays
valid UTF-8 as text, and falls back to the `Debug` form otherwise. `os_string_from` constructs one
from anything convertible into an `OsString`; `as_os_str` and `inner` read it back. It derefs to
its inner value and derives `Serialize` and `Deserialize` *(json)*.

## Presentation

### `visualizer`

`Visualizer` and its parameters `Direction`, `BarAlignment`, and `ColumnWidthDistribution`, plus
the rendering components `ProportionBar`, `ProportionBarBlock`, `TreeSkeletalComponent`,
`TreeHorizontalSlice`, `ChildPosition`, and `Parenthood`. Covered in
[Visualizer](Library-Visualizer).

### `bytes_format`

`BytesFormat`, `Formatter`, `ParsedValue`, `Output`, and the `scale_base` constants. Covered in
[Sizes and Formatting](Library-Sizes-And-Formatting#formatting-bytes).

### `status_board`

`StatusBoard` and the `GLOBAL_STATUS_BOARD` static, which arbitrate between transient and permanent
messages on stderr. Covered in [Reporters](Library-Reporters#the-status-board).

## Progress and errors

### `reporter`

`Reporter`, `ParallelReporter`, `Event`, and the implementations `ErrorOnlyReporter` and
`ProgressAndErrorReporter`, together with `ErrorReport`, `error_report::Operation`, and
`ProgressReport`. Covered in [Reporters](Library-Reporters).

## Hardlinks and filesystem identity

### `hardlink`

`RecordHardlinks` and `DeduplicateSharedSize`, the implementations `HardlinkIgnorant` and
`HardlinkAware` *(unix)*, and the storage types `HardlinkList`, `LinkPathList`, their reflections,
and `SharedLinkSummary`. Covered in [Hardlinks](Library-Hardlinks).

### `inode`

`InodeNumber`, a newtype over `u64`. `InodeNumber::get(&metadata)` *(unix)* reads one from
`Metadata`.

### `device`

`DeviceBoundary`, the `Cross` or `Stay` choice passed to `FsTreeBuilder`, and `DeviceNumber`, whose
`get(&metadata)` *(unix)* reads a filesystem's device number. Both newtypes implement `Display` and
the hexadecimal and octal formatting traits.

## Interchange

### `json_data`

`JsonData`, `JsonDataBody`, `JsonTree`, `JsonShared`, `SchemaVersion`, and `BinaryVersion`, plus
the `SCHEMA_VERSION` and `CURRENT_VERSION` constants. Covered in
[JSON Data](Library-JSON-Data).

## Command-line program

These modules implement `pdu` itself. They are public so the binary can use them, but they are not
intended as a stable library surface. `app::Sub::run` is nonetheless worth reading as the reference
example of how the whole pipeline fits together.

| Module | Contents |
| --- | --- |
| `app` *(cli)* | `App::from_env` and `App::run`, and the generic `app::Sub` that performs the measure, transform, render sequence. |
| `args` *(cli)* | The `clap` argument definitions, including `Depth` and `Fraction`. |
| `runtime_error` *(cli)* | `RuntimeError` and its exit codes. |
| `man_page` *(cli)* | Man page generation. |
| `usage_md` *(cli)* | `USAGE.md` generation. |

The crate also provides `parallel_disk_usage::main`, the entry point of the `pdu` binary.

## Re-exports

The crate re-exports several dependencies so that consumers can use the exact versions it was
compiled against.

| Re-export | Condition |
| --- | --- |
| `zero_copy_pads` | Always |
| `serde`, `serde_json` | *(json)* |
| `clap`, `clap_complete`, `clap_utilities` | *(cli)* |
