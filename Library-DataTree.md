# DataTree

`data_tree::DataTree<Name, Size>` is the measured tree. Every other part of the library either
produces one, transforms one, or renders one.

```rust
pub struct DataTree<Name, Size: size::Size> {
    name: Name,
    size: Size,
    children: Vec<Self>,
}
```

The fields are private, which is what guarantees the tree's central invariant: **a node's `size` is
always greater than or equal to the sum of its children's sizes.** The constructors maintain it,
and `Reflection::par_try_into_tree` verifies it when converting untrusted data.

## Construction

Trees are normally built by [`FsTreeBuilder` or `TreeBuilder`](Library-Building-Trees). The direct
constructors are useful for tests and for adapting data from elsewhere.

| Constructor | Description |
| --- | --- |
| `DataTree::file(name, size)` | A leaf node of the given size. |
| `DataTree::dir(name, inode_size, children)` | A directory whose total size is `inode_size` plus the sum of the children's sizes. |
| `DataTree::fixed_size_dir_constructor(inode_size)` | Returns a `Fn(Name, Vec<Self>) -> Self` that applies the same inode size to every directory. Handy when constructing fixtures. |

Note that `dir` takes the directory's *own* size, not its total. The total is computed for you.

```rust
use parallel_disk_usage::data_tree::DataTree;
use parallel_disk_usage::size::Bytes;

let dir = DataTree::<&str, Bytes>::fixed_size_dir_constructor(Bytes::new(4096));

let tree = dir("root", vec![
    DataTree::file("a.txt", Bytes::new(1024)),
    dir("nested", vec![DataTree::file("b.txt", Bytes::new(2048))]),
]);

assert_eq!(tree.size().inner(), 4096 + 1024 + 4096 + 2048);
```

## Inspection

| Method | Returns |
| --- | --- |
| `name()` | `&Name` |
| `name_mut()` | `&mut Name` |
| `size()` | `Size` (by copy) |
| `children()` | `&Vec<Self>` |

There is no method that mutates size or children in place, again to protect the invariant. To
restructure a tree, either use the parallel transformations below or round-trip through a
[`Reflection`](#reflection).

Walking the tree yourself is a matter of ordinary recursion over `children()`:

```rust
fn print_tree<Name: std::fmt::Display, Size: parallel_disk_usage::size::Size>(
    tree: &parallel_disk_usage::data_tree::DataTree<Name, Size>,
    depth: usize,
) {
    println!("{:indent$}{} {:?}", "", tree.name(), tree.size(), indent = depth * 2);
    for child in tree.children() {
        print_tree(child, depth + 1);
    }
}
```

## Sorting

Sorting is recursive and runs in parallel. The comparator receives two sibling subtrees.

| Method | Description |
| --- | --- |
| `par_sort_by(compare)` | Sorts every level of the tree in place. |
| `into_par_sorted(compare)` | The same, consuming and returning the tree so it can be chained. |

The ordering `pdu` itself uses is descending by size:

```rust
let tree = tree.into_par_sorted(|left, right| left.size().cmp(&right.size()).reverse());
```

The comparator must be `Copy + Sync`, since it is shared across worker threads. Sorting is
unstable, so equal-sized siblings may end up in any order. Add a tiebreaker on `name()` if you need
deterministic output.

## Filtering with `par_retain`

| Method | Description |
| --- | --- |
| `par_retain(predicate)` | Recursively drops every descendant for which `predicate` returns `false`. |
| `into_par_retained(predicate)` | The consuming, chainable form. |

The predicate is `Fn(&Self, u64) -> bool`, where the second argument is the depth of the node's
*parent*, starting at `0` for the root's children.

Dropping a node also drops its entire subtree, and the surviving ancestors keep their original
sizes. That is deliberate: the chart is meant to show that a directory is large even when its
contents are too small to list individually.

Trim a tree to a fixed depth:

```rust
let tree = tree.into_par_retained(|_, depth| depth < 3);
```

Drop anything under one mebibyte:

```rust
use parallel_disk_usage::size::Bytes;

let tree = tree.into_par_retained(|node, _| node.size() >= Bytes::new(1024 * 1024));
```

### `par_cull_insignificant_data`

*(feature: `cli`)* `par_cull_insignificant_data(min_ratio)` drops every descendant whose size is
less than `min_ratio` of the root's size. It is the implementation of the `--min-ratio` flag. A
ratio that is zero, negative, or NaN is a no-op. Without the `cli` feature, write the equivalent
`par_retain` yourself:

```rust
let minimal = tree.size().inner() as f32 * min_ratio;
tree.par_retain(|node, _| node.size().inner() as f32 >= minimal);
```

## Deduplicating hardlinks

When a file has several links inside the measured tree, its bytes are counted once per link. Fixing
that is the job of `DeduplicateSharedSize::deduplicate`, which subtracts the surplus from each
affected ancestor. See [Hardlinks](Library-Hardlinks) for the whole story.

## Reflection

`data_tree::Reflection<Name, Size>` (also exported as `DataTreeReflection`) is a structurally
identical mirror of `DataTree` whose fields are public.

```rust
pub struct Reflection<Name, Size: size::Size> {
    pub name: Name,
    pub size: Size,
    pub children: Vec<Self>,
}
```

It exists for two reasons: it is the serializable form of a tree, and it lets tests construct a
tree literally, including invalid ones.

### Converting between the two

| Direction | API | Notes |
| --- | --- | --- |
| `DataTree` to `Reflection` | `into_reflection()`, or `Reflection::from` | Always succeeds. Every valid tree is a valid reflection. |
| `Reflection` to `DataTree` | `par_try_into_tree()` | Validates the size invariant in parallel and may fail. |

`par_try_into_tree` returns `ConversionError::ExcessiveChildren` when a node's size is smaller than
one of its children's. The error carries the `path` from the root to the offending node as a
`VecDeque<Name>`, the parent's `size`, and the offending `child`, and it implements `Display`.

```rust
use parallel_disk_usage::data_tree::reflection::{ConversionError, Reflection};
use parallel_disk_usage::size::Bytes;

let reflection = Reflection {
    name: "root".to_string(),
    size: Bytes::new(100),
    children: vec![Reflection {
        name: "child".to_string(),
        size: Bytes::new(200),
        children: Vec::new(),
    }],
};

match reflection.par_try_into_tree() {
    Ok(_) => unreachable!("the child is larger than its parent"),
    Err(ConversionError::ExcessiveChildren { path, .. }) => {
        assert_eq!(path.len(), 1);
    }
}
```

`ConversionError` is `#[non_exhaustive]`, so match with a trailing `_ => {}` arm in code that must
keep compiling across versions.

### Transforming a reflection

| Method | Description |
| --- | --- |
| `par_try_map(transform)` | Applies `Fn(Name, Size) -> Result<(TargetName, TargetSize), Error>` to every node in parallel. Use it to change the name type, the size unit, or both. |
| `par_convert_names_to_utf8()` | Converts `OsString`-like names to `String`, returning the first offending name as the error. This is the step `pdu` performs before emitting JSON. |

```rust
let reflection = data_tree
    .into_reflection()
    .par_convert_names_to_utf8()
    .expect("all names are valid UTF-8");
```

### Serialization

*(feature: `json`)* `Reflection` derives `Serialize` and `Deserialize` with
`rename_all = "kebab-case"`. `DataTree` deliberately does not, so that deserialization cannot
produce a tree that violates the invariant. Serialize a reflection and deserialize back into one,
then validate with `par_try_into_tree`.

For the full document format that `pdu --json-output` emits, which wraps a reflection in schema and
version metadata, see [JSON Data](Library-JSON-Data).
