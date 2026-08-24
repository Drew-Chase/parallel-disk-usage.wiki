# Visualizer

`visualizer::Visualizer` renders a [`DataTree`](Library-DataTree) as the ASCII chart that `pdu`
prints. Like the builders, it is a struct of parameters whose work is performed by a trait
implementation, in this case `Display`.

```rust
use parallel_disk_usage::bytes_format::BytesFormat;
use parallel_disk_usage::visualizer::{BarAlignment, ColumnWidthDistribution, Direction, Visualizer};

let visualizer = Visualizer {
    data_tree: &data_tree,
    bytes_format: BytesFormat::MetricUnits,
    direction: Direction::BottomUp,
    bar_alignment: BarAlignment::Right,
    column_width_distribution: ColumnWidthDistribution::total(100),
};

println!("{visualizer}");
```

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `data_tree` | `&DataTree<Name, Size>` | The tree to render. Borrowed, so the visualizer is cheap to copy. |
| `bytes_format` | `Size::DisplayFormat` | How sizes are rendered. `BytesFormat` for `Bytes`, `()` for `Blocks`. |
| `direction` | `Direction` | Whether the root sits at the bottom or the top. |
| `bar_alignment` | `BarAlignment` | Which side the proportion bars fill from. |
| `column_width_distribution` | `ColumnWidthDistribution` | How horizontal space is allocated. |

`Name` must implement `Display` and `Size` must implement `Into<u64>`, which both built-in units
do. `Visualizer` is `Copy`.

## Two ways to render

* `Display`, that is `to_string()` or `{}` in a format string, produces the whole chart with a
  trailing newline on each line, ordered according to `direction`.
* `rows()` consumes the visualizer and returns `Vec<String>`, one entry per line, always in
  top-down order regardless of `direction`. Use it when you need to post-process, paginate, or
  colourize the output.

```rust
for row in visualizer.rows() {
    println!("{row}");
}
```

Rendering is not free: `rows()` may lay the chart out more than once while it converges on a column
allocation that fits. Render once and reuse the result rather than formatting the same visualizer
repeatedly.

## `Direction`

| Variant | Effect |
| --- | --- |
| `BottomUp` | The root is the last line. This is the default of `pdu`, chosen because the root ends up next to the shell prompt. |
| `TopDown` | The root is the first line, matching `--top-down`. |

## `BarAlignment`

| Variant | Effect |
| --- | --- |
| `Left` | Bars fill from the left. |
| `Right` | Bars fill from the right, matching `--align-right`. |

## `ColumnWidthDistribution`

Controls how many characters the chart may occupy and how they are split between the tree column
and the bar column.

```rust
use parallel_disk_usage::visualizer::ColumnWidthDistribution;

// Total budget. The visualizer decides the split.
let width = ColumnWidthDistribution::total(100);

// Explicit split: at most 60 columns of tree, exactly 30 columns of bar.
let width = ColumnWidthDistribution::components(60, 30);
```

`total(width)` corresponds to `--total-width` and is what you want when the target is a terminal of
known width. The visualizer works out the split itself, and falls back to a minimum layout when the
budget is too small for the names it has to print, so a very small total does not truncate the
chart into unreadability.

`components(tree_column_max_width, bar_column_width)` corresponds to `--column-width` and pins both
sides. The first value is a maximum for the tree column; the second is the exact width of the
proportion bar.

Both constructors are `const fn`.

To match the terminal, read its width with a crate such as
[`terminal_size`](https://docs.rs/terminal_size), which this crate already depends on for the CLI.

## Rendering components

The submodules that build the chart are public, which makes them available for custom renderers.

* `proportion_bar::ProportionBar` holds five counts, `level0` through `level4`, being the number of
  blocks at each shading level. `display(alignment)` turns it into a `Display` value. The block
  characters are exposed as the `ProportionBarBlock` constants `LEVEL0_BLOCK` (`█`) through
  `LEVEL4_BLOCK` (a space).
* `tree::TreeSkeletalComponent` renders one cell of the branch drawing, and
  `tree::TreeHorizontalSlice` is a horizontal span of it.
* `child_position::ChildPosition` distinguishes the last child of a node from the rest, which
  decides whether the branch character is a corner or a tee. Build it with
  `ChildPosition::from_index(index, count)`.
* `parenthood::Parenthood` distinguishes a node with children from a leaf. Build it with
  `Parenthood::from_children_count(count)`.

For most purposes, walking the `DataTree` yourself and formatting sizes with
[`Size::display`](Library-Sizes-And-Formatting) is simpler than reusing these pieces.

## A note on ordering

The visualizer renders children in the order they appear in the tree. It performs no sorting of its
own. Sort the tree before rendering, as described in
[DataTree](Library-DataTree#sorting), or the chart will show entries in filesystem order.
