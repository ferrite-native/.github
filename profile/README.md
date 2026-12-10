# Ferrite Native

**Zero-telemetry, ABI-stable native Rust systems runtimes & open-source diagnostics for Electron, Code-OSS, VS Code extensions, and local-first AI workstations.**

[![3-OS Benchmarks & Zero-Socket Audit](https://github.com/ferrite-native/detox-ipc-eval/actions/workflows/verify-binaries.yml/badge.svg)](https://github.com/ferrite-native/detox-ipc-eval/actions/workflows/verify-binaries.yml)
[![jank-audit CI](https://github.com/ferrite-native/electron-jank-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/ferrite-native/electron-jank-audit/actions/workflows/ci.yml)

---

### Engineering Standards Across Every Ferrite Native Binary

- **Zero Network Imports (CI-Verified):** Every `.node` release binary is audited on GitHub Actions across Windows x64, macOS ARM64, and Linux x64 to guarantee **zero** OS socket, HTTP, TLS, or DNS imports (`ws2_32`, `winhttp`, `libcurl`, `getaddrinfo`). Air-gapped enterprise ready.
- **Zero `electron-rebuild` (ABI-Stable Node-API):** Compiled against stable N-API C-ABI with bundled C dependencies—one prebuilt binary runs across **Node.js 18–24+** and **Electron 28–45+** without C++ build tools or `NODE_MODULE_VERSION` mismatches.
- **Pure Offline Ed25519 Licensing:** Sub-`50 us` in-memory cryptographic verification with zero license servers or phone-home checks.
- **Kernel-Enforced Process Hygiene:** Win32 Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) and Unix `PGID` confinement verified across randomized cancellation torture suites (`0` orphan child PIDs).

---

### Repositories & Tooling

| Repository | License | Purpose | Quickstart |
| :--- | :---: | :--- | :--- |
| **[`@ferrite/detox-ipc`](https://github.com/ferrite-native/detox-ipc-eval)** | Commercial (`15-min` eval) | `<= 30 Hz` IPC stream coalescer, off-thread SQLite WAL CAS queue & bounded Git-worktree symbol scanner (`205.5 ms -> 0.94 ms` event-loop lag `p99`, `205x-214x` less main-thread blocking, `0.00%` idle CPU, `0` orphan PIDs) | `npm i github:ferrite-native/detox-ipc-eval && npx detox-ipc-bench --preset all` |
| **[`electron-jank-audit`](https://github.com/ferrite-native/electron-jank-audit)** | **MIT (Free OSS)** | Zero-dependency static analyzer scanning Electron & VS Code repos in `< 100 ms` for IPC floods, main-thread `better-sqlite3`/`*Sync` calls & orphan spawns | `npx github:ferrite-native/electron-jank-audit ./your-app` |

- **Product & Interactive ROI Calculator:** [ferrite-native.github.io/detox-ipc-eval](https://ferrite-native.github.io/detox-ipc-eval/)
- **Security, `SHA256SUMS.txt` & Escrow Policy:** [`SECURITY.md`](https://github.com/ferrite-native/detox-ipc-eval/blob/main/SECURITY.md)

---

### Direct Engineering & Enterprise Contact
- **Email:** [`alezworks.dev@gmail.com`](mailto:alezworks.dev@gmail.com?subject=%5BDetox-IPC%20Inbound%5D%20Engineering%20Inquiry) • **Q&A:** [GitHub Discussions](https://github.com/ferrite-native/detox-ipc-eval/discussions)
