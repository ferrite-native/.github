# Ferrite Native

**Zero-telemetry, ABI-stable native Rust systems runtimes for Electron, Code-OSS, VS Code extensions, and local-first AI workstations.**

[![3-OS Benchmarks & Zero-Socket Audit](https://github.com/ferrite-native/detox-ipc-eval/actions/workflows/verify-binaries.yml/badge.svg)](https://github.com/ferrite-native/detox-ipc-eval/actions/workflows/verify-binaries.yml)
[![Latest Release](https://img.shields.io/github/v/release/ferrite-native/detox-ipc-eval?color=10b981&label=detox-ipc)](https://github.com/ferrite-native/detox-ipc-eval/releases)

---

### Engineering Standards Across Every Ferrite Native Binary

- **Zero Network Imports (CI-Verified):** Every `.node` release binary is audited on GitHub Actions across Windows x64, macOS ARM64, and Linux x64 to guarantee **zero** OS socket, HTTP, TLS, or DNS imports (`ws2_32`, `winhttp`, `libcurl`, `getaddrinfo`). Air-gapped enterprise ready.
- **Zero `electron-rebuild` (ABI-Stable Node-API):** Compiled against stable N-API C-ABI with bundled C dependencies—one prebuilt binary runs across **Node.js 18–24+** and **Electron 28–45+** without C++ build tools or `NODE_MODULE_VERSION` mismatches.
- **Pure Offline Ed25519 Licensing:** Sub-`50 us` in-memory cryptographic verification with zero license servers or phone-home checks.
- **Kernel-Enforced Process Hygiene:** Win32 Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) and Unix `PGID` confinement verified across randomized cancellation torture suites (`0` orphan child PIDs).

---

### Shipped Runtime Modules

| Module | Purpose | Measured Proof | Try in 30 Seconds |
| :--- | :--- | :--- | :--- |
| **[`@ferrite/detox-ipc`](https://github.com/ferrite-native/detox-ipc-eval)** | `<= 30 Hz` IPC stream backpressure coalescer, off-thread SQLite WAL CAS queue & bounded Git-worktree symbol scanner | `2,059 ms -> 7.19 ms p99` (`286x` faster), `-93.8%` IPC traffic, `0` orphan PIDs | `npm i github:ferrite-native/detox-ipc-eval && npx detox-ipc-bench --preset all` |

- **Product & Interactive ROI Calculator:** [ferrite-native.github.io/detox-ipc-eval](https://ferrite-native.github.io/detox-ipc-eval/)
- **Security, `SHA256SUMS.txt` & Escrow Policy:** [`SECURITY.md`](https://github.com/ferrite-native/detox-ipc-eval/blob/main/SECURITY.md)
