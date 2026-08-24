# Building Trees

A [`DataTree`](Library-DataTree) can be produced three ways: by walking the real filesystem with
`FsTreeBuilder`, by walking an arbitrary hierarchy with `TreeBuilder`, or by converting a
[`Reflection`](Library-DataTree#reflection). This page covers the first two.

## `FsTreeBuilder`

`fs_tree_builder::FsTreeBuilder` walks a real directory tree. It is a struct of parameters, and
the traversal is performed by its `From` implementation, so the measurement starts when you call
`.into()`.

```rust
use parallel_disk_usage::data_tree::DataTree;
use parallel_disk_usage::device::DeviceBoundary;
use parallel_disk_usage::fs_tree_builder::FsTreeBuilder;
use parallel_disk_usage::get_size::GetApparentSize;
use parallel_disk_usage::hardlink::HardlinkIgnorant;
use parallel_disk_usage::os_string_display::OsStringDisplay;
use parallel_disk_usage::reporter::{ErrorOnlyReporter, ErrorReport};
use parallel_disk_usage::size::Bytes;

let builder = FsTreeBuilder {
    root: "/usr/share".into(),
    size_getter: GetApparentSize,
    hardlinks_recorder: &HardlinkIgnorant,
    reporter: &ErrorOnlyReporter::new(ErrorReport::SILENT),
    device_boundary: DeviceBoundary::Cross,
    max_depth: 10,
};

let data_tree: DataTree<OsStringDisplay, Bytes> = builder.into();
```

### Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `root` | `PathBuf` | The directory or file at the top of the walk. It becomes the name of the resulting root node. |
| `size_getter` | `impl GetSize<Size = Size> + Sync` | Decides what a file's size is. See [Sizes and Formatting](Library-Sizes-And-Formatting#getsize). |
| `hardlinks_recorder` | `&impl RecordHardlinks<Size, Report>` | Detects and records hardlinks during the walk. Use `&HardlinkIgnorant` to skip detection. See [Hardlinks](Library-Hardlinks). |
| `reporter` | `&impl Reporter<Size> + Sync` | Receives progress and error events. See [Reporters](Library-Reporters). |
| `device_boundary` | `DeviceBoundary` | `Cross` descends into other filesystems, `Stay` does not. |
| `max_depth` | `u64` | Deepest level retained as nodes. |

### The output type selects the size unit

`From<FsTreeBuilder<..>>` is implemented for `DataTree<OsStringDisplay, Size>`, where `Size` is
determined by the `size_getter`. The name type is always `OsStringDisplay` because names come from
the filesystem. In practice the type annotation on the destination binding is what pins everything
down, so write it explicitly.

### `max_depth`

`max_depth` limits the depth of the *stored* tree, not the depth of the *walk*. Everything below
the cutoff is still measured and still contributes to its ancestors' totals; it simply is not kept
as a separate node. A `max_depth` of `1` yields a root node with no children whose size is the
total of the whole tree. Use `u64::MAX` for no limit.

This matters for performance: lowering `max_depth` reduces memory usage but does not reduce the
amount of filesystem traversal.

### `device_boundary`

`device::DeviceBoundary::Stay` reproduces the `--one-file-system` flag. It works by reading the
device ID of `root` once up front and skipping any directory whose device ID differs. When `root`
itself cannot be stated, the builder reports a `SymlinkMetadata` error and returns a single
zero-sized file node.

`DeviceBoundary::Cross` is the default behaviour and performs no device check at all.

### Errors during the walk

`FsTreeBuilder` never fails as a whole. Every I/O problem is turned into an
`Event::EncounterError` handed to the reporter, and the affected subtree is recorded with a size of
zero and no children. The three operations that can produce an error are `SymlinkMetadata`,
`ReadDirectory`, and `AccessEntry`. See [Reporters](Library-Reporters#error-reports).

Note that the walk uses `symlink_metadata`, so symbolic links are measured as links and are never
followed.

## `TreeBuilder`

`tree_builder::TreeBuilder` is the generic engine underneath `FsTreeBuilder`. It knows nothing
about the filesystem: you supply two closures and it performs the parallel recursion. Use it to
measure a hierarchy that is not a directory tree, such as an archive index, an object store
listing, or a test fixture.

```rust
use parallel_disk_usage::data_tree::DataTree;
use parallel_disk_usage::size::Bytes;
use parallel_disk_usage::tree_builder::{Info, TreeBuilder};

let builder = TreeBuilder::<String, String, Bytes, _, _> {
    path: "root".to_string(),
    name: "root".to_string(),
    get_info: |path| Info {
        size: Bytes::new(path.len() as u64),
        children: Vec::new(),
    },
    join_path: |prefix, name| format!("{prefix}/{name}"),
    max_depth: 10,
};

let data_tree: DataTree<String, Bytes> = builder.into();
```

### Fields

| Field | Meaning |
| --- | --- |
| `path` | The address of the root in whatever address space you are walking. |
| `name` | The label of the root node. `Path` and `Name` may be different types. |
| `get_info` | `Fn(&Path) -> Info<Name, Size>`. Returns the node's own size and the names of its children. |
| `join_path` | `Fn(&Path, &Name) -> Path`. Combines a parent path with a child name to form the child's path. |
| `max_depth` | Same meaning as in `FsTreeBuilder`. |

### `Info`

`tree_builder::Info` is the return value of `get_info`.

```rust
pub struct Info<Name, Size> {
    pub size: Size,
    pub children: Vec<Name>,
}
```

`size` is the node's *own* size, excluding its children. `TreeBuilder` recurses into each child and
`DataTree::dir` adds the children's totals on top.

### Closure requirements

Both closures are `Copy + Send + Sync` because they are cloned into every Rayon task. That rules
out closures capturing by mutable reference or owning non-`Sync` state. If `get_info` needs shared
mutable state, capture a shared reference to something internally synchronized, which is exactly
what `FsTreeBuilder` does with its reporter and its hardlink recorder.

`get_info` must not panic; there is no error channel, so failures should be reported out of band
and reported as `Info { size: default, children: vec![] }`. Again, `FsTreeBuilder` demonstrates the
pattern.

## Choosing between the two

Use `FsTreeBuilder` for real directories. Reach for `TreeBuilder` only when the source is not a
filesystem, or when you need to control name and path types that `FsTreeBuilder` fixes for you.
