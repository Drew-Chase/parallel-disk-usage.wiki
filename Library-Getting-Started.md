# Getting Started

## Installation

The crate's default feature is `cli`, which builds the `pdu` binary and pulls in `clap`. Library
consumers rarely want that, so disable default features and opt back in to only what you need.

```toml
[dependencies]
parallel-disk-usage = { version = "0.24", default-features = false }
```

To also get JSON serialization of the measured tree:

```toml
[dependencies]
parallel-disk-usage = { version = "0.24", default-features = false, features = ["json"] }
```

See [Feature Flags](Library-Feature-Flags) for the full list and for the handful of items that are
gated behind `cli`.

The crate name contains hyphens, but the library is imported with underscores:

```rust
use parallel_disk_usage::data_tree::DataTree;
```

## Your first measurement

The shortest useful program measures the current directory and prints its total size.

```rust
use parallel_disk_usage::data_tree::DataTree;
use parallel_disk_usage::device::DeviceBoundary;
use parallel_disk_usage::fs_tree_builder::FsTreeBuilder;
use parallel_disk_usage::get_size::GetApparentSize;
use parallel_disk_usage::hardlink::HardlinkIgnorant;
use parallel_disk_usage::os_string_display::OsStringDisplay;
use parallel_disk_usage::reporter::{ErrorOnlyReporter, ErrorReport};
use parallel_disk_usage::size::Bytes;

fn main() {
    let builder = FsTreeBuilder {
        root: std::env::current_dir().expect("get the current directory"),
        size_getter: GetApparentSize,
        hardlinks_recorder: &HardlinkIgnorant,
        reporter: &ErrorOnlyReporter::new(ErrorReport::SILENT),
        device_boundary: DeviceBoundary::Cross,
        max_depth: u64::MAX,
    };

    let data_tree: DataTree<OsStringDisplay, Bytes> = builder.into();

    println!("{} bytes", data_tree.size().inner());
}
```

A few things are worth pointing out.

* `FsTreeBuilder` is a plain struct of parameters. The work happens in the `From` implementation,
  which is why the measurement is triggered by `builder.into()`.
* The target type of the conversion determines `Size`, so the type annotation on `data_tree` is
  what selects `Bytes` here.
* `reporter` and `hardlinks_recorder` are borrowed, not owned, because they are shared across the
  worker threads.
* `max_depth` limits how deep the tree is *stored*, not how deep it is *measured*. Sizes below the
  cutoff still contribute to their ancestors' totals.

## Adding a chart

Feeding the same tree to a [`Visualizer`](Library-Visualizer) produces the ASCII chart that `pdu`
prints. Sort the tree first so that the largest entries lead.

```rust
use parallel_disk_usage::bytes_format::BytesFormat;
use parallel_disk_usage::visualizer::{BarAlignment, ColumnWidthDistribution, Direction, Visualizer};

let data_tree = data_tree.into_par_sorted(|left, right| left.size().cmp(&right.size()).reverse());

let visualizer = Visualizer {
    data_tree: &data_tree,
    bytes_format: BytesFormat::MetricUnits,
    direction: Direction::BottomUp,
    bar_alignment: BarAlignment::Left,
    column_width_distribution: ColumnWidthDistribution::total(100),
};

println!("{visualizer}");
```

Like `FsTreeBuilder`, `Visualizer` is a struct of parameters whose work is performed by a trait
implementation, in this case `Display`.

## Reporting errors as they happen

`ErrorReport::SILENT` discards every error. The other ready-made handler, `ErrorReport::TEXT`,
prints each error to stderr through the library's status board:

```rust
use parallel_disk_usage::reporter::{ErrorOnlyReporter, ErrorReport};

let reporter = ErrorOnlyReporter::new(ErrorReport::TEXT);
```

Both are just `fn(ErrorReport)` values, so you can supply any `Fn(ErrorReport)` closure instead and
inspect the report's `operation`, `path`, and `error` fields yourself:

```rust
let reporter = ErrorOnlyReporter::new(|report: ErrorReport| {
    eprintln!(
        "[error] {operation} {path:?}: {error}",
        operation = report.operation.name(),
        path = report.path,
        error = report.error,
    );
});
```

For live progress counters as well, use `ProgressAndErrorReporter`. See
[Reporters](Library-Reporters).

## Next steps

* [Building Trees](Library-Building-Trees) covers every `FsTreeBuilder` field and the generic
  `TreeBuilder`.
* [DataTree](Library-DataTree) covers inspection, sorting, filtering, and serialization.
* [Recipes](Library-Recipes) has end-to-end examples for common tasks.
