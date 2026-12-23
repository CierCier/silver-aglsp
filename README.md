# silver-aglsp (archived)

The [Silver](https://github.com/CierCier/silver) language server written in Silver.
It was split out of the main repository in December 2026 and is no longer developed.
Its replacement is written in Rust on the definitive compiler, in the main repository.

- `bin/aglsp`: the server
- `scripts/check_lsp.py`: protocol suite
- `docs`: behavior and protocol support as they stood at the split. Paths in them
  refer to the main repository's layout.
- `silver`: submodule pinned to the last commit that contained the server. It
  provides the Rust compiler, the standard library and the frontend library
  (`silver/libs/agc`), which is archived separately in
  [silver-stage1](https://github.com/CierCier/silver-stage1).

The Git history covers these paths only. Issue and pull request numbers in commit
messages refer to `CierCier/silver`.

## Build

The Rust compiler needs LLVM 22; `nix develop ./silver` provides it.

```sh
git submodule update --init
cargo build --manifest-path silver/Cargo.toml -p agc
export SILVER_SYSROOT="$PWD/silver"
silver/target/debug/agc build silver.toml --bin aglsp --no-cache -o aglsp-native
(cd silver && python3 scripts/check_lsp.py --server ../aglsp-native)
```
