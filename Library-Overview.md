# Library Overview

`parallel-disk-usage` ships both the `pdu` command-line program and a reusable Rust library named
`parallel_disk_usage`. This page explains the shape of the library so that the rest of the
documentation makes sense. If you are looking for the command-line program instead, see
[CLI Usage](CLI-Usage).

## What the library does

The library measures disk usage of a filesystem tree in parallel, stores the result in an
in-memory tree, and optionally renders that tree as an ASCII chart or as JSON.

## The pipeline

Almost every use of the library follows the same four stages. Each stage is an independent piece,
so you may stop after any of them or substitute your own implementation.

```text
   ┌─────────────────────────────────────────────────────────────────────────┐
   │ 1. Measure                                                              │
   │    FsTreeBuilder  (real filesystem)                                     │
   │    TreeBuilder    (any hierarchical source)                             │
   └────────────────────────────────┬────────────────────────────────────────┘
                                    │  DataTree<Name, Size>
   ┌────────────────────────────────┴────────────────────────────────────────┐
   │ 2. Transform                                                            │
   │    par_sort_by, par_retain, par_cull_insignificant_data,                │
   │    DeduplicateSharedSize::deduplicate                                   │
   └────────────────────────────────┬────────────────────────────────────────┘
                                    │  DataTree<Name, Size>
   ┌────────────────────────────────┴────────────────────────────────────────┐
   │ 3. Render                                                               │
   │    Visualizer (ASCII chart)      DataTree::into_reflection (JSON)       │
   └─────────────────────────────────────────────────────────────────────────┘
```

Progress and errors are delivered out of band during stage 1 by a
[`Reporter`](Library-Reporters), so measurement never needs to be interrupted to print a message.

## The central types

| Type | Module | Role |
| --- | --- | --- |
| [`FsTreeBuilder`](Library-Building-Trees) | `fs_tree_builder` | Walks a real directory tree and produces a `DataTree`. |
| [`TreeBuilder`](Library-Building-Trees) | `tree_builder` | Generic parallel tree construction from any source. |
| [`DataTree`](Library-DataTree) | `data_tree` | The measured tree itself. |
| [`Reflection`](Library-DataTree#reflection) | `data_tree::reflection` | Public-field mirror of `DataTree`, used for serialization and for construction in tests. |
| [`Visualizer`](Library-Visualizer) | `visualizer` | Renders a `DataTree` into an ASCII chart. |
| [`Reporter`](Library-Reporters) | `reporter` | Receives progress and error events during measurement. |
| [`GetSize`](Library-Sizes-And-Formatting#getsize) | `get_size` | Decides what "size" means for a given file. |
| [`Size`](Library-Sizes-And-Formatting#the-size-trait) | `size` | Trait implemented by `Bytes` and `Blocks`. |
| [`RecordHardlinks`](Library-Hardlinks) | `hardlink` | Detects hardlinks so their size is not counted twice. |
| [`JsonData`](Library-JSON-Data) | `json_data` | The schema of `--json-output` and `--json-input`. |

## Generic parameters you will meet repeatedly

The library is generic in a small number of parameters, and the same names are used consistently
throughout the source.

* `Name` is the type of a node's label. `FsTreeBuilder` always produces
  [`OsStringDisplay`](Library-Module-Index#os_string_display), which displays a valid UTF-8 path as
  text and falls back to the `Debug` form otherwise.
* `Size` is the unit of measurement and implements the `Size` trait. The library provides
  `Bytes` and `Blocks`.
* `Report` (or `Reporter`) is the progress sink, and is almost always taken by reference so it can
  be shared across Rayon worker threads.

## Parallelism

Measurement and most tree transformations use [Rayon](https://docs.rs/rayon). Methods that run in
parallel carry a `par_` prefix, such as `par_sort_by` and `par_retain`. Because the closures you
supply are handed to multiple threads, they generally must be `Copy + Sync`. The library does not
create or manage a thread pool of its own, so it uses the ambient Rayon global pool. If you need to
bound the level of concurrency, install your own pool with
[`rayon::ThreadPoolBuilder`](https://docs.rs/rayon/latest/rayon/struct.ThreadPoolBuilder.html) and
run the measurement inside it.

## Where to go next

* [Getting Started](Library-Getting-Started) for installation and a first working program.
* [Feature Flags](Library-Feature-Flags) to trim the dependency tree when you only need the library.
* [Recipes](Library-Recipes) for complete, task-oriented examples.
