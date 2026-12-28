# Example plugin for Mesh LLM

A minimal external [Mesh](https://github.com/Mesh-LLM/mesh-llm) plugin: a
Rust binary that connects to the Mesh host over the plugin control protocol,
binds a loopback HTTP health server, and answers host health checks. Use it as
the starting point for your own plugin.

The same guidance is published as a browsable site in [docs-site](docs-site/)
(Nextra, the same docs framework Skippy uses): `npm run dev` from that
directory serves it locally and `npm run build` produces the static output.

## Layout

- `plugin.toml` — plugin manifest: name, version, description and the command
  the host launches.
- `src/lib.rs` — plugin entrypoint: argument parsing, the loopback HTTP
  server, the `plugin!` manifest declaration (capabilities, inference
  provider, health hook) and the host runtime loop.
- `src/server.rs` — the plugin's HTTP surface with its unit tests.
- `.github/workflows/ci.yml` — formatting, Clippy, tests and build on Linux
  (x86-64 and ARM64), macOS and Windows (x86-64 and ARM64).
- `.github/workflows/release.yml` — tagged release builds publishing
  `tar.gz` archives for Linux (x86-64, ARM64) and macOS, and `zip` archives
  for Windows (x86-64, ARM64).

## Build and test

```sh
cargo build
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --all -- --check
```

## Install into Mesh

Build or download the binary, then reference it from your Mesh
configuration:

```toml
[[plugin]]
name = "example"
command = "/absolute/path/to/mesh-example"
```

The plugin's only configuration in this template is the greeting the health
endpoint returns, set with `--greeting` or `EXAMPLE_GREETING`.

## Release

Push a `v*` tag (or dispatch the Release workflow against an existing tag).
The workflow builds and tests on Linux (x86-64 and ARM64), macOS and Windows
(x86-64 and ARM64), packages `plugin.toml` and this README next to the
binary, and publishes both a
stable-named archive (`mesh-example-<target>.tar.gz` or `.zip`) and a
versioned one (`mesh-example-<version>-<target>.…`) to the GitHub release.

### Verify a release

Each release carries a `SHA256SUMS` file covering every archive, and build
provenance attestations for every archive and for `SHA256SUMS`. Download the
archives and `SHA256SUMS` into one directory, then check them:

```sh
sha256sum -c SHA256SUMS --ignore-missing
gh attestation verify mesh-example-<target>.tar.gz --repo <owner>/<repo>
```

When installing via `mesh-llm`, build provenance is verified automatically when
an attestation is present, or strictly enforced with:

```sh
MESH_LLM_REQUIRE_ATTESTATION=required mesh-llm plugins install Mesh-LLM/example-plugin
```

Use the `.zip` archive name on Windows targets. `sha256sum` is GNU coreutils
(Linux, Git for Windows); on macOS use `shasum -a 256 -c SHA256SUMS` with all
archives present, and on Windows without it compare
`Get-FileHash <archive> -Algorithm SHA256` against the matching `SHA256SUMS`
line.
