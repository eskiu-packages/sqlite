# Platforms and the native library

The package links one static library, `libesksqlite.a`: SQLite 3.55.0 as
[sqlite.org](https://sqlite.org/download.html) publishes it, with no changes.
`tools/build_native.sh` downloads that source, checks its SHA-256 and builds it for each
platform. `eskiu.toml` lists the archives under `[native.esksqlite]`; `eskiuc` downloads the one
it builds for, checks its SHA-256 and links it. Its name differs from the system's `sqlite3`,
which it never uses.

## Platforms

| Platform | Built with | Checked |
|---|---|---|
| `macos-arm64` | Xcode clang, macOS 11+ | all tests |
| `macos-x86_64` | Xcode clang, macOS 10.15+ | builds |
| `linux-arm64`, `linux-x86_64` | `zig cc` (glibc 2.17+), or `cc` on Linux | all tests on arm64; x86-64 builds |
| `windows-x86_64`, `windows-arm64` | llvm-mingw, or MinGW-w64 gcc | all tests on x86-64; arm64 builds |
| `ios-arm64`, `ios-arm64-simulator`, `ios-x86_64-simulator` | Xcode clang, iOS 15+ | all tests on the arm64 simulator |
| `android-arm64`, `android-x86_64` | NDK clang, API 24+ | tests link on arm64 |
| `wasm32` | emcc | all tests but the threads one, in Node |

## Options

`SQLITE_THREADSAFE=1`, `SQLITE_DQS=0`, `SQLITE_DEFAULT_WAL_SYNCHRONOUS=1`,
`SQLITE_LIKE_DOESNT_MATCH_BLOBS`, FTS5, R-trees and the math functions. Left out: loadable
extensions, the shared cache and the deprecated functions.

## Building it

```bash
tools/build_native.sh --install macos-arm64   # one platform, for this machine's builds
tools/build_native.sh                         # every platform there is a compiler for
python3 -I tools/update_manifest.py           # the new sums, into eskiu.toml
```
