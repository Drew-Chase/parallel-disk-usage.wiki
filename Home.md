Welcome to the parallel-disk-usage wiki!

`parallel-disk-usage` is a highly parallelized directory tree analyzer. It ships as the `pdu`
command-line program and as a reusable Rust library.

## Using the command-line program

* [CLI Usage](CLI-Usage) documents every flag and argument of `pdu`.

## Using the crate as a library

* [Library Overview](Library-Overview) explains the measure, transform, render pipeline and the
  central types.
* [Getting Started](Library-Getting-Started) walks through installation and a first program.
* [Feature Flags](Library-Feature-Flags) covers what to enable, and what is conditional on
  platform.

### Core API

* [Building Trees](Library-Building-Trees): `FsTreeBuilder` and `TreeBuilder`.
* [DataTree](Library-DataTree): inspecting, sorting, filtering, and reflecting the measured tree.
* [Sizes and Formatting](Library-Sizes-And-Formatting): `Size`, `Bytes`, `Blocks`, `GetSize`, and
  `BytesFormat`.
* [Reporters](Library-Reporters): progress and error reporting during a scan.
* [Visualizer](Library-Visualizer): rendering the ASCII chart.
* [Hardlinks](Library-Hardlinks): detecting shared inodes and correcting for them.
* [JSON Data](Library-JSON-Data): the interchange format shared with `--json-output`.

### Reference

* [Recipes](Library-Recipes): complete examples for common tasks.
* [Module Index](Library-Module-Index): a map of the crate.

The generated API documentation is at
[docs.rs/parallel-disk-usage](https://docs.rs/parallel-disk-usage).
