# Pre-Deployment Checklist — Rust (extends base)

Stack-specific pre-deploy checks for **Rust** (Cargo, web services and CLIs/binaries). Run [base.md](./base.md) first; these items are *additional*. Severity labels (`[BLOCKER]` / `[SHOULD]` / `[NICE]`) are defined in the base legend.

Items are stated by intent; the command / tool in parentheses is the usual way to satisfy them.

## Dependencies & supply chain
- [ ] `[BLOCKER]` RustSec advisory scan clean (`cargo audit`, or `cargo deny check advisories`) — includes transitive crates and yanked versions
- [ ] `[BLOCKER]` `Cargo.lock` committed for binaries/services and the release build uses it as-is (`cargo build --locked`) — no silent re-resolution in CI
- [ ] `[SHOULD]` Crate policy enforced in CI (`cargo deny check`) — banned/duplicate crates, allowed licenses, and allowed sources (no unexpected git or alternate-registry deps)
- [ ] `[SHOULD]` Every `build.rs` and proc-macro crate in the tree is from a trusted source — they run arbitrary code at build time
- [ ] `[SHOULD]` Toolchain pinned (`rust-toolchain.toml` with an explicit stable version) and matches the CI/release builder; `rust-version` (MSRV) set in `Cargo.toml` if published
- [ ] `[NICE]` Third-party crates reviewed or vouched for (`cargo vet` / `cargo crev`) for security-sensitive services

## Build & release
- [ ] `[BLOCKER]` Shipped artifact built with `--release` — never a debug build in prod (slow, and debug-only checks/logging change behavior)
- [ ] `[BLOCKER]` Release profile reviewed deliberately: `overflow-checks` choice made on purpose (off by default in release, so integer overflow wraps silently); `debug-assertions = false`
- [ ] `[SHOULD]` `panic` strategy chosen on purpose — `panic = "abort"` kills the whole process, `unwind` lets a thread/task die; the supervisor/restart policy matches
- [ ] `[SHOULD]` Debug symbols stripped from the shipped binary (`strip = true` or `strip = "symbols"`), with split debuginfo archived for crash symbolication
- [ ] `[SHOULD]` Feature flags for the release build are explicit (`--no-default-features --features ...`); no dev/test-only features (mock auth, insecure TLS) enabled
- [ ] `[SHOULD]` Target matches the runtime (e.g. `x86_64-unknown-linux-musl` for scratch/distroless, or glibc version on the host ≥ builder's)
- [ ] `[NICE]` Container uses a multi-stage build; final image holds only the binary + CA certs, not the toolchain or `target/`

## Code quality gates
- [ ] `[BLOCKER]` `cargo clippy --all-targets --all-features -- -D warnings` clean in CI
- [ ] `[BLOCKER]` `cargo test --locked` passes with the same feature set as the release build
- [ ] `[SHOULD]` `cargo fmt --check` clean
- [ ] `[SHOULD]` Clippy panic lints considered for request paths (`clippy::unwrap_used`, `clippy::expect_used`, `clippy::panic`, `clippy::indexing_slicing`)

## Runtime & config
- [ ] `[BLOCKER]` No `.unwrap()` / `.expect()` / unchecked indexing on input-driven paths (request bodies, headers, env, files) — a panic is a crash or a dead worker
- [ ] `[BLOCKER]` Async runtime not blocked: no blocking I/O, `std::thread::sleep`, or heavy CPU work inside async tasks — use `spawn_blocking` or a separate pool
- [ ] `[SHOULD]` Graceful shutdown wired (SIGTERM handled, in-flight requests drained, DB pool closed) — e.g. axum/hyper `with_graceful_shutdown`
- [ ] `[SHOULD]` Request body size limits, timeouts, and concurrency limits set on the server (e.g. tower `RequestBodyLimitLayer`, `TimeoutLayer`, `ConcurrencyLimitLayer`)
- [ ] `[SHOULD]` `RUST_LOG` / tracing filter set to `info` or `warn` in prod, not `debug`/`trace`; `RUST_BACKTRACE` set deliberately
- [ ] `[SHOULD]` Panic hook or tracing subscriber records panics to logs/error tracker before the process exits

## Security specifics
- [ ] `[BLOCKER]` Every `unsafe` block has a `// SAFETY:` justification and was reviewed; new `unsafe` in this release flagged (`cargo geiger` to inventory)
- [ ] `[BLOCKER]` SQL built only through bind parameters (sqlx `query!`/`bind`, diesel, sea-orm) — never `format!` with user input
- [ ] `[BLOCKER]` TLS verification not disabled (`danger_accept_invalid_certs`, custom no-op verifiers) outside tests
- [ ] `[SHOULD]` Secrets held in zeroizing / redacting types (`secrecy::SecretString`, `zeroize`) so they don't leak via `Debug` or logs
- [ ] `[SHOULD]` Deserialization of untrusted input bounded — size limits before `serde_json::from_slice`, `#[serde(deny_unknown_fields)]` where strictness matters, no unbounded recursion
- [ ] `[SHOULD]` Crypto from audited crates (`ring`, `rustls`, RustCrypto) with constant-time comparison for tokens/MACs (`subtle`)
- [ ] `[NICE]` Fuzz targets (`cargo fuzz`) exist for parsers and protocol handlers; Miri run on crates with `unsafe`

## References
- RustSec advisory database / cargo-audit: https://rustsec.org/
- cargo-deny: https://embarkstudios.github.io/cargo-deny/
- Cargo profiles (release, overflow-checks, panic, strip): https://doc.rust-lang.org/cargo/reference/profiles.html
- Rust API Guidelines: https://rust-lang.github.io/api-guidelines/
- Clippy lints: https://rust-lang.github.io/rust-clippy/master/
- The Rustonomicon (unsafe): https://doc.rust-lang.org/nomicon/
- ANSSI secure Rust guide: https://anssi-fr.github.io/rust-guide/
- cargo-vet: https://mozilla.github.io/cargo-vet/
