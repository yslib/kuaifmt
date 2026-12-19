# kuaifmt

A source formatter for [Kuai](https://github.com/yslib/kuai). It reads a
complete file, lays it out using the lossless syntax tree, then parses changed
output again. It checks that all non-whitespace tokens (including comments),
their spelling and the syntax tree structure survived. Invalid input produces
diagnostics and is never formatted.

## Install and run

Use a Rust toolchain with the 2024 edition. Cargo fetches the pinned Kuai
syntax library. No separate compiler or runtime installation is required.

```sh
cargo install --locked --git https://github.com/yslib/kuaifmt.git kuaifmt
kuaifmt --stdout example.ku
kuaifmt src/ example.ku
kuaifmt --check src/
kuaifmt --width 80 --indent-width 2 - < example.ku
```

With no paths or a single `-`, the command reads stdin and writes stdout.
File paths are formatted in place by default. Directories are searched
recursively for `.ku` files, skipping hidden subdirectories, `target` and
symbolic links. The CLI validates the whole batch before replacing any
file. Each changed file is written through a temporary file in its directory.

| Option | Behavior |
| --- | --- |
| `--stdout` | Print one formatted input without modifying it. |
| `--check` | Report paths that would change. With stdin, report only the exit status. |
| `--width N` | Target line width, 20–500. Defaults to 100. |
| `--indent-width N` | Spaces per indent, 1–16. Defaults to 4. |

Exit status 0 means success, 1 means `--check` found differences, and 2
means a usage, syntax, formatting or I/O error.

## Editor and library use

[kuai-lsp](https://github.com/yslib/kuai-lsp) embeds
[`kuaifmt-core`](crates/kuaifmt-core) for `textDocument/formatting`.
Editors using the server need only the server executable. Other clients
can call the same library directly.

```rust
use kuaifmt_core::{FormatOptions, format_source};

let result = format_source("let x=1;", FormatOptions::default()).unwrap();
assert_eq!(result, "let x = 1;\n");
```

The core accepts UTF-8 source and returns text or a `FormatError`.
Syntax diagnostics refer to half-open byte ranges in the input. The CLI
owns all argument handling, recursive discovery and file replacement.

## Development

```sh
cargo fmt --all --check
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
```

The initial implementation came from
[kuai/kuaifmt at 13b5c13](https://github.com/yslib/kuai/tree/13b5c130c26daa6c82885c0d8b124eed4261ad06/kuaifmt).
The `syntax` revision in [Cargo.toml](Cargo.toml) is the source of truth
for the matching [test corpus](crates/kuaifmt-core/tests/cases). The
fixture snapshot lets the tests run without a sibling Kuai checkout.
Tests compare ASTs and check idempotence at two widths for valid files,
and require invalid files to fail.

When changing the syntax revision, refresh the entire corpus from
`crates/kuai-syntax/tests/cases` at that revision, including deletions.
Keep local formatter-specific cases in the Rust tests. After committing,
compare the two Git tree IDs below from the formatter checkout with `REV` set to the new commit. They must
match. Update `Cargo.lock` and run the checks above before updating the
server's formatter pin.

```sh
git -C /path/to/kuai rev-parse "$REV":crates/kuai-syntax/tests/cases
git rev-parse HEAD:crates/kuaifmt-core/tests/cases
```
