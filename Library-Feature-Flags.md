# Feature Flags

## The flags

| Feature | Default | Enables |
| --- | --- | --- |
| `cli` | yes | The `pdu` binary, the `app`, `args`, `man_page`, `usage_md`, and `runtime_error` modules, the re-exports of `clap`, `clap_complete`, and `clap_utilities`, and the `json` feature. |
| `json` | no | `Serialize` and `Deserialize` implementations, the re-exports of `serde` and `serde_json`, and the [`json_data`](Library-JSON-Data) module's schema derives. |
| `cli-completions` | no | The `pdu-completions` binary. Implies `cli`. |
| `man-page` | no | The `pdu-man-page` binary. Implies `cli`. |
| `usage-md` | no | The `pdu-usage-md` binary. Implies `cli`. |
| `ai-instructions` | no | The `pdu-ai-instructions` binary. |

The four binary-producing features exist to generate the project's own documentation artifacts.
They are not useful to library consumers.

## Recommended configuration for a library consumer

Disabling default features removes `clap` and its dependency tree, which is the bulk of the build
cost.

```toml
[dependencies]
parallel-disk-usage = { version = "0.24", default-features = false }
```

Add `features = ["json"]` when you intend to serialize a tree.

## Items gated behind `cli`

Most of the measurement and visualization API is available with no features at all. These are the
exceptions that a library consumer might otherwise expect to find.

* `DataTree::par_cull_insignificant_data`, the ratio-based filter behind `--min-ratio`. Without
  the `cli` feature, express the same thing with
  [`par_retain`](Library-DataTree#filtering-with-par_retain).
* The `app`, `args`, `man_page`, `usage_md`, and `runtime_error` modules. These implement the
  command-line program rather than the library.

## Items gated behind `json`

* `Serialize` and `Deserialize` for `Reflection`, `Bytes`, `Blocks`, `OsStringDisplay`,
  `InodeNumber`, `DeviceNumber`, `HardlinkListReflection`, `SharedLinkSummary`, and `JsonData`.
* The `parallel_disk_usage::serde` and `parallel_disk_usage::serde_json` re-exports, which let you
  use the exact `serde` version the crate was compiled against.

The `json_data` module itself always exists; only its derives are conditional.

## Platform-conditional items

Independently of any feature flag, some items only exist on Unix, because they rely on
`std::os::unix::fs::MetadataExt`.

* `get_size::GetBlockSize` and `get_size::GetBlockCount`.
* `hardlink::HardlinkAware` and the `hardlink::aware` module, and therefore all real hardlink
  deduplication. `hardlink::HardlinkIgnorant` is available on every platform.
* `InodeNumber::get` and `DeviceNumber::get`.

Code that must build on Windows as well should gate these behind `#[cfg(unix)]`, or use the
`hardlink::record::Do` and `hardlink::record::DoNot` aliases described in
[Hardlinks](Library-Hardlinks#platform-support).
