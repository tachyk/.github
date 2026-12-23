# tachyk

RAM-first, Kubernetes-compatible container orchestrator written in Rust.

- **Repository:** [tachyk/tachyk](https://github.com/tachyk/tachyk)
- **Website:** [tachyk.dev](https://tachyk.dev)
- **License:** Apache-2.0 (core) · Commercial (enterprise modules)

## Architecture

`tachyk` ships as a single static binary containing the API server, in-memory MVCC store, `io_uring` group-commit WAL, 3/5-node Raft replication, scheduler, node runtime (`crun` / `runc` / Linux namespaces), service networking, and a Kubernetes HTTP/JSON shim for `kubectl` and Helm. No etcd or external database is required.

## Hardware Benchmarks (Scaleway `GP1-S`, 8 vCPU, Local NVMe)

Measured on AMD EPYC 7402P (Ubuntu 24.04, Linux 6.8.0, 8 client threads, 256 B values) against `etcd v3.7.5` and `kube-apiserver v1.38.0` on the same machine:

| Workload | `tachyk` | `etcd v3.7.5` | `kube-apiserver v1.38.0` |
| --- | ---: | ---: | ---: |
| Read 8T (p50) | **197,306 ops/s** (38.3 µs, UDS) | 2,031 ops/s (3.63 ms) | 184 ops/s (41.32 ms) |
| Durable Write 8T `fdatasync` (p50 / p99) | **1,125 ops/s** (8.50 / 13.87 ms, TCP) | 574 ops/s (10.38 / 138.34 ms) | 157 ops/s (49.45 / 84.68 ms) |
| 3-Node Quorum-Lease Read 8T | **84,719 ops/s** (86.9 µs) | 2,003 ops/s (3.62 ms) | — |
| Idle RSS (1-node) | **17.8 MiB** | 28.2 MiB | 228.3 MiB |
| OCI Cold-Start (`crun 1.14.1`) | **15.74 ms** p50 (100 pods in 907 ms) | — | — |

## Contact

- Maintainers: `maintainers@tachyk.dev`
- Security disclosures: `security@tachyk.dev`
- Enterprise licensing: `licensing@tachyk.dev`
