# SwitchEmu Security, OpenSSF Compliance & Git Mirrors

SwitchEmu is engineered with defense-in-depth supply-chain security, automated static/dynamic analysis, privacy-sanitized telemetry, and **3-provider independent repository & wiki redundancy**.

---

## GitHub, Forgejo, and Cloudflare Mirrors

Every push, release tag, and wiki update is automatically synchronized across **three completely independent infrastructure providers** via `.github/workflows/mirror.yml` and Forgejo's 10-minute pull-mirror:

| Tier | Provider | Code / Live Endpoint | Wiki | Sync Mechanism |
|---|---|---|---|---|
| **Primary** | **GitHub** | https://github.com/RandyNorthrup/ryujinx-rust | https://github.com/RandyNorthrup/ryujinx-rust/wiki | Canonical development forge, CI, Issues, Discussions, Releases |
| **Self-Hosted Mirror** | **Forgejo on Railway (`git.switchemu.dev`)** | https://git.switchemu.dev/RandyNorthrup/ryujinx-rust | https://git.switchemu.dev/RandyNorthrup/ryujinx-rust/wiki | Instant push-triggered + 10-minute independent pull-mirror (Postgres + persistent `/data` volume) |
| **Independent Cold Backup** | **Cloudflare Artifacts** | `switchemu/ryujinx-rust` (Cloudflare edge Git) | `switchemu/ryujinx-rust-wiki` | Automated `git push --prune --force` of all branches, tags, and wiki commits on every push + every 6 hours |
| **Compatibility Portal** | **Cloudflare Workers + D1** | https://compat.switchemu.dev (`web/compat-portal/`) | — | Edge-hosted live Switch 1 & Switch 2 database (`switchemu-compat-db`, 119/119 verified titles, privacy-sanitized reports) |

> **[switchemu.dev](https://switchemu.dev)** is the project site (Cloudflare Worker, `web/main-site/`). `www.switchemu.dev` redirects there. The self-hosted repository is at **[git.switchemu.dev](https://git.switchemu.dev/RandyNorthrup/ryujinx-rust)**.

---

## Automated CI and Security Scanning (CodeQL, Scorecard, Sanitizers)

All GitHub Actions workflows use **SHA-pinned action commits** and **least-privilege `permissions: {}` defaults**:

1. **Continuous Integration (`ci.yml`)**:
   - `cargo fmt --all --check`
   - `cargo clippy --workspace --all-targets` (`#![deny(warnings)]`, `pedantic`, `nursery`)
   - `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps`
   - Full workspace test suite (`cargo test --workspace --locked`, **3,032 / 3,032** local tests + full `armeilleure` suite on Ubuntu CI)
   - DCO 1.1 `Signed-off-by:` verification on all Pull Requests & SSH-signed release tags (`v0.4.0+`)
   - `cargo-audit` (RustSec advisory scan) & `cargo-deny` (licenses, bans, sources, advisories — **0 advisories, 0 unmaintained crates**)
2. **CodeQL Security & Quality (`codeql.yml`)**: Static taint & vulnerability analysis on Rust and Python code on every push, PR, and weekly schedule.
3. **OpenSSF Scorecard (`scorecard.yml`)**: Automated supply-chain health scoring uploaded directly to GitHub Security.
4. **Dynamic Analysis & Coverage (`security-analysis.yml`)**:
   - Nightly/push **AddressSanitizer (ASan)** + extended `proptest` fuzzing (`PROPTEST_CASES=512`) on unsafe/parser-heavy crates (`ryujinx-memory`, `ryujinx-libhac`, `ryujinx-graphics-shader`, `spv-generator`, `armeilleure`).
   - Automated **`cargo-llvm-cov`** statement & branch code coverage reporting.
5. **Deterministic Cross-Platform Releases & Provenance (`release.yml`)**:
   - Reproducible Linux `x86_64` (`.tar.gz`) and Windows `x86_64` (`.zip`) builds (`--locked` + `--remap-path-prefix`), immutable GitHub Releases, **SPDX 2.3 SBOM**, combined `SHA256SUMS.txt`, and cryptographic **Sigstore Build Provenance + SBOM Artifact Attestations**.

---

## Cryptography, Privacy, and Memory Safety

- **Memory Safety**: Rust's ownership/borrow checker enforces spatial and temporal memory safety across the Desktop UI and Switch 2 Big Picture Mode (`#![deny(unsafe_code)]` in `src/gui.rs`, `src/big_picture.rs`, and `crates/ryujinx-common/src/utilities/utc_time.rs`), content parsers (`ryujinx-libhac`), kernel, and HOS services. Minimal `unsafe` blocks are isolated to Vulkan FFI, guest fastmem, and JIT emission with explicit `// SAFETY:` invariants.
- **Privacy-Sanitized Reporting (`src/compat_report.rs`)**: Compatibility reports sent to `https://compat.switchemu.dev` are explicitly user-triggered and strip local file paths, hostnames, usernames, and cryptographic keys before transmission.
- **Cryptography**:
  - Guest TLS (`ssl` service) uses pure-Rust `rustls` (TLS 1.2/1.3, verified certificate chains).
  - Guest CSPRNG (`spl:GenerateRandomBytes` and `csrng:GetRandomBytes`) draws directly from the host OS cryptographic PRNG via `rustls`/`ring` `SystemRandom` (`BCryptGenRandom` on Windows, `getrandom(2)` on Linux, `getentropy(2)` on macOS).
  - Switch 1 & Switch 2 content decryption uses audited pure-Rust `RustCrypto` crates (`aes`, `xts-mode`, `ctr`, `sha2`, `cmac`, `hmac`).
- **OpenSSF Best Practices**: Tracked publicly at **[bestpractices.dev/en/projects/18269](https://www.bestpractices.dev/en/projects/18269)**.
- **Responsible Disclosure**: Report vulnerabilities privately via GitHub Security Advisories or see [SECURITY.md](https://github.com/RandyNorthrup/ryujinx-rust/blob/main/SECURITY.md).
