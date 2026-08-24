# Reporters

Measurement is a long operation that produces two kinds of side information: progress counters and
filesystem errors. The `reporter` module delivers both through a single trait so the traversal
never has to stop and print anything itself.

## The traits

```rust
pub trait Reporter<Size: size::Size> {
    fn report(&self, event: Event<Size>);
}

pub trait ParallelReporter<Size: size::Size>: Reporter<Size> {
    type DestructionError;
    fn destroy(self) -> Result<(), Self::DestructionError>;
}
```

`report` takes `&self`, not `&mut self`, because the reporter is shared by every worker thread. Any
state it accumulates must therefore be internally synchronized, typically with atomics.

`ParallelReporter::destroy` shuts down whatever background threads the reporter owns. Call it once
the tree is complete and before rendering, so that a progress line does not interleave with the
chart.

A blanket implementation forwards `Reporter` through shared references, which is why
`FsTreeBuilder` can hold a `&Report`.

## Events

`reporter::Event` is the message type. It is `#[non_exhaustive]`, so match with a catch-all arm.

| Variant | Emitted when |
| --- | --- |
| `ReceiveData(Size)` | An item's size has been measured. Emitted once per file and directory. |
| `EncounterError(ErrorReport)` | A filesystem operation failed. |
| `DetectHardlink(HardlinkDetection)` | A file with more than one link was found. Only emitted when a hardlink-aware recorder is in use. |

`HardlinkDetection` carries the `path`, the `stats`, the `size`, and `links`, the total number of
links to the underlying inode including this one.

## Error reports

`reporter::ErrorReport` describes one failure.

```rust
pub struct ErrorReport<'a> {
    pub operation: Operation,
    pub path: &'a Path,
    pub error: std::io::Error,
}
```

`Operation` names the call that failed and offers `name()` for a human-readable form.

| Variant | `name()` | Cause |
| --- | --- | --- |
| `SymlinkMetadata` | `symlink_metadata` | The entry could not be stated. |
| `ReadDirectory` | `read_dir` | A directory could not be listed. |
| `AccessEntry` | `access entry` | One entry of a listed directory could not be accessed. |

Two ready-made handlers are provided as associated constants of type `fn(ErrorReport)`:

* `ErrorReport::SILENT` ignores the report.
* `ErrorReport::TEXT` prints `[error] {operation} {path:?}: {error}` to stderr via the
  [status board](#the-status-board).

The report borrows its path, so a handler that needs to keep the information must copy it out.

## `ErrorOnlyReporter`

The simplest reporter. It ignores progress entirely and forwards only errors.

```rust
use parallel_disk_usage::reporter::{ErrorOnlyReporter, ErrorReport};

let reporter = ErrorOnlyReporter::new(ErrorReport::TEXT);
```

`ErrorOnlyReporter::new` accepts any `Fn(ErrorReport)`. Its `ParallelReporter::destroy` is a no-op
that cannot fail, since it owns no threads. Use this whenever you do not need live progress, which
includes most library usage.

## `ProgressAndErrorReporter`

Accumulates counters in atomics and spawns a thread that publishes them on a fixed interval.

```rust
use parallel_disk_usage::reporter::{ErrorReport, ProgressAndErrorReporter, ProgressReport};
use parallel_disk_usage::size::Bytes;
use std::time::Duration;

let reporter = ProgressAndErrorReporter::<Bytes, _>::new(
    ProgressReport::TEXT,
    Duration::from_millis(100),
    ErrorReport::TEXT,
);
```

The three arguments are the progress handler, the publication interval, and the error handler. The
progress handler runs on the reporter's own thread rather than on a worker, so a slow handler slows
publication but never the measurement.

`ProgressReport<Size>` holds the counters:

| Field | Meaning |
| --- | --- |
| `items` | Number of items measured so far. |
| `total` | Sum of their sizes. |
| `errors` | Number of errors encountered. |
| `linked` | Total number of links across all detected hardlinks. |
| `shared` | Total size of all detected hardlinks. |

`ProgressReport::TEXT` renders these as the one-line status `pdu` shows, omitting the hardlink and
error counts when they are zero. The struct also derives setters prefixed with `with_`, which is
convenient in tests.

Errors are reported before progress, so an error message never appears to describe a state newer
than the counters printed after it.

### Shutting it down

Call `ParallelReporter::destroy` to stop the thread and join it. It returns
`Result<(), Box<dyn Any + Send>>`, the payload of a panic in the reporting thread if there was one.
`stop_progress_reporter` signals the thread to stop without joining. Dropping the reporter also
stops it, but joining explicitly is what guarantees no further output.

```rust
use parallel_disk_usage::reporter::ParallelReporter;

if reporter.destroy().is_err() {
    eprintln!("[warning] the progress reporting thread panicked");
}
```

## Writing a custom reporter

Implement `Reporter<Size>` for your own type. This one counts items and errors without printing
anything:

```rust
use parallel_disk_usage::reporter::{Event, Reporter};
use parallel_disk_usage::size::Bytes;
use std::sync::atomic::{AtomicU64, Ordering::Relaxed};

#[derive(Default)]
struct Counter {
    items: AtomicU64,
    errors: AtomicU64,
}

impl Reporter<Bytes> for Counter {
    fn report(&self, event: Event<Bytes>) {
        match event {
            Event::ReceiveData(_) => { self.items.fetch_add(1, Relaxed); }
            Event::EncounterError(_) => { self.errors.fetch_add(1, Relaxed); }
            _ => {}
        }
    }
}
```

`report` is called once per measured item from many threads at once, so it sits squarely in the hot
path. Keep it allocation-free and lock-free. Use `Ordering::Relaxed` for counters, as the built-in
reporter does; there is nothing to synchronize beyond the counts themselves.

Implement `ParallelReporter` as well if your reporter owns threads. If it does not, mirror
`ErrorOnlyReporter` and use `type DestructionError = Infallible`.

## The status board

`status_board::GLOBAL_STATUS_BOARD` is the shared handle to stderr that keeps a transient progress
line from being scrambled by permanent messages.

* `temporary_message(text)` overwrites the current line, which is how the progress counter updates
  in place.
* `permanent_message(text)` clears the transient line first, prints, and moves to the next line.
* `clear_line(0)` erases the transient line, which is what you want immediately before printing a
  chart.

Any code that writes to stderr while a `ProgressAndErrorReporter` is running should go through the
status board rather than `eprintln!` directly.
