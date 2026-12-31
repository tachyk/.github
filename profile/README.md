# tachyk

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/tachyk/tachyk/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/tachyk/tachyk)](https://github.com/tachyk/tachyk/releases)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18816/badge)](https://www.bestpractices.dev/projects/18816)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/tachyk/tachyk/badge)](https://scorecard.dev/viewer/?uri=github.com/tachyk/tachyk)

RAM-first, Kubernetes-compatible container orchestrator written in Rust — runs anywhere (any cloud, on-premises, bare metal, edge, or air-gapped).

- **Repository:** [tachyk/tachyk](https://github.com/tachyk/tachyk)
- **Website:** [tachyk.dev](https://tachyk.dev) | **Enterprise:** [tachyk.com](https://tachyk.com) | **Interactive Playground:** [play.tachyk.dev](https://play.tachyk.dev)
- **Terraform / OpenTofu:** [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk), with 18 modules for public clouds, private clouds, and bare metal. The modules on main (for the next release) also provide `maintenance_window` and `auto_upgrade`; automatic upgrades are disabled by default. Details and the multi-node reload limitation are under [Maintenance windows and automatic upgrades](#maintenance-windows-and-automatic-upgrades). See [Tiered backup retention and immutable backups](#tiered-backup-retention-and-immutable-backups) for the six backup retention and Object Lock variables. The modules also provide `io_uring_net` (default `off`) for [io_uring network receive](#io_uring-network-receive-opt-in). They also provide `secret_memory` for [protected key storage](#protected-memory-for-key-storage).
- **Live demo:** [Rolling upgrade of a three-node cluster](https://tachyk.dev/#rolling-upgrade), with no failed in-cluster API or Service requests
- **License:** The tachyk core is and remains open source under [Apache-2.0](https://github.com/tachyk/tachyk/blob/main/LICENSE). tachyk Enterprise Edition is a separate, proprietary commercial product. See [Licensing](https://github.com/tachyk/tachyk/blob/main/LICENSING.md) and the [Trademark Policy](https://github.com/tachyk/tachyk/blob/main/TRADEMARKS.md); licensing questions: [licensing@tachyk.dev](mailto:licensing@tachyk.dev).

## Architecture & Capabilities

`tachyk` ships as a single binary (the published v0.5.1 Linux x86_64 executable is 22,394,608 bytes, 21.36 MiB) containing the API server, in-memory MVCC store, group-commit WAL (`pwrite+fdatasync` by default on main, optional `io_uring`; the published v0.5.1 release uses `io_uring` by default on Linux), 3/5-node Raft replication, scheduler, node runtime (`crun` / `runc` / Linux namespaces), service networking, and a Kubernetes 1.38 HTTP/1.1 + HTTP/2 shim for `kubectl` and Helm. No etcd or external database is required.

- **Day-2 & Recovery:** Named snapshots, live diff, and atomic rollback (`tachyk rollback`), S3-compatible PITR backups and WAL timeline replay (`tachyk replay`), and zero-downtime rolling upgrades (`tachyk upgrade`).
- **Multi-Cluster & Multi-Tenancy:** Pure-Rust Multi-Cluster DR Federation (`tachyk dr`) with monotonic split-brain fencing epochs and encrypted replication, plus multi-tenant virtual sub-clusters (`tachyk cell`) with Auto-Sleep.
- **Networking & Runtime:** Built-in `tachyk-net` (VXLAN/WireGuard auto-mesh, atomic `nf_tables`, eBPF `SOCKMAP`/LB/NetworkPolicy, in-memory DNS) or Bring-Your-Own-CNI, `composefs`/`EROFS` + `fs-verity` image store, and built-in OCI pull-through registry mirror (`tachyk registry serve`).
- **Enterprise Modules ([tachyk.com](https://tachyk.com)):** Offline hybrid post-quantum licensing (`Ed25519 + ML-DSA-65`, zero phone-home), runtime defense (`tachyk-shield`), tamper-evident SHA-256/Ed25519 audit chains (`tachyk-audit`), dedicated-node cells, bare-metal iPXE/PXE provisioning (`tachyk-pxe`), and global fleet federation.

## Pod networking and service fast path

Available in builds from the current `main` branch; not included in the v0.5.1 release.

- **Automatic pod MTU:** With the built-in CNI, `tachyk` detects the uplink MTU and subtracts the VXLAN or WireGuard overhead. It applies the result to pod interfaces, veth pairs, the pod bridge, and the overlay device. Override with `--pod-mtu` and `--overlay-mtu`, or the Terraform variables `pod_mtu` and `overlay_mtu`. `tachyk doctor` warns if the pod MTU is too high. On a live OpenStack cluster with a 1442-byte uplink, `tachyk` selected 1392 for VXLAN and 1382 for WireGuard; all six pod-to-pod paths passed full-size DF pings and 16 MiB transfers without fragmentation. See [OpenStack guide](https://github.com/tachyk/tachyk/blob/main/docs/openstack.md#6-mtu).
- **XDP + TCX service fast path (opt-in):** `tachyk net --xdp-nodeport` translates incoming NodePort and ClusterIP traffic with XDP and restores return traffic with TCX. If the kernel or privileges do not support it, `tachyk` uses the existing service proxy.

End-to-end measurement on two dedicated-CPU `ccx23` servers, Linux 6.8, 0% packet loss:

| Datapath | UDP packets/s | UDP p99 | TCP requests/s |
| --- | ---: | ---: | ---: |
| `iptables` | 16,768 | 342.4 µs | 17,737 |
| `nf_tables` | 18,832 | 306.0 µs | 19,929 |
| XDP + TCX | 17,726 | 298.2 µs | 18,179 |

XDP + TCX forwarded 5.7% more UDP packets per second than `iptables` and had the lowest UDP p99 latency. `nf_tables` had the highest UDP and TCP throughput.

In a separate XDP microbenchmark on a `ccx23` running Linux 6.8.0-163-generic, the median was 572.49 ns/packet for ClusterIP DNAT and 184.30 ns/packet for passing an unmatched packet. These measurements cover only the XDP program, not end-to-end traffic. See [Networking](https://github.com/tachyk/tachyk/blob/main/docs/networking.md).

## Failure domains for Raft HA

Available in builds from the current `main` branch; not included in the v0.5.1 release.

- **Raft HA:** `--failure-domain <domain>` on `tachyk serve`, `tachyk join`, and `tachyk agent` declares a node's zone, site, rack, or power feed without querying a cloud metadata service.
- **Diagnostics:** The `tachyk doctor` check `cluster.failure_domains` warns when all Raft voters share one failure domain or when losing one domain would lose quorum. `tachyk status --format json` reports the conditions `RaftQuorum`, `VotersSpreadAcrossFailureDomains`, `NodesReady`, and `CertificatesValid`.
- **Terraform / OpenTofu:** Set `control_plane_failure_domains` and `worker_failure_domain`, or `failure_domain` in the cloud-init worker join module.

See [Failure Domains and Voter Placement](https://github.com/tachyk/tachyk/blob/main/docs/raft-ha.md#7-failure-domains-and-voter-placement).

## Remediation safety brake

Available in builds from the current `main` branch; not included in the v0.5.1 release.

The safety brake pauses **all** automatic remediation stages (cordon, drain, self-heal, and replacement) while the cluster view is unreliable. The brake engages when too many nodes are unhealthy at once, when Raft has no leader or no quorum, or when the control plane cannot reach the probe target. With the default `--remediation-max-unhealthy` value of `30%`, the brake engages when more than 30 percent of the registered nodes are NotReady or have a stale heartbeat. In percentage mode the brake also engages when three or more nodes are unhealthy at once, and it never engages for a single unhealthy node, so an isolated node failure is still remediated even in small clusters.

The brake releases automatically after every condition has cleared and remained clear for 60 seconds. Recovery handling (uncordoning nodes that became healthy again) is never blocked. The brake state is visible in `tachyk status`, in `GET /tachyk/v1/remediation/status` (`brake` field), and in `tachyk node remediation status`.

Configure it with the Terraform and OpenTofu variables `remediation_max_unhealthy` and `remediation_probe_target` in [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk#remediation-safety-brake). See [Remediation Safety Brake](https://github.com/tachyk/tachyk/blob/main/docs/node-health-remediation.md#remediation-safety-brake).

## Hardening profile for diagnostics

Available in builds from the current `main` branch; not included in the v0.5.1 release.

`tachyk doctor --profile hardening` produces a distribution-aware hardening report for a local control plane. It checks file permissions, process settings, Secrets encryption, authentication, RBAC, and API configuration. The report is available as text, JSON, or SARIF 2.1.0, and each finding lists evidence, remediation, and its mapping to the CIS Kubernetes Benchmark v2.0 where applicable.

A default local `tachyk serve` built from main encrypts Secrets at rest, and `tachyk cert init` writes private keys with mode `0600`. The hardening profile fails the critical rules for anonymous access and RBAC when the server runs without `--rbac` or OIDC. It also fails when the data directory or existing private keys have overly permissive file modes. A hardened configuration passes these rules.

See [Hardening profile](https://github.com/tachyk/tachyk/blob/main/docs/diagnostics.md#hardening-profile).

## Two-phase cluster and Cell CA rotation

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [CA rotation documentation](https://github.com/tachyk/tachyk/blob/main/docs/security-and-compat.md#9-two-phase-cluster-ca-rotation).

`tachyk cert rotate-ca start|status|complete` rotates the cluster Root CA in two phases. Add `--cell <name>` to rotate the Root CA of an individual Cell. `start` distributes a trust bundle containing both the old and new CAs, waits for cluster members to load it, and then reissues certificates from the new CA.

API servers, Raft peers, and Cell servers hot-reload the trust bundle and certificates, so active mTLS connections continue during rotation. Refresh client kubeconfigs with `tachyk kubeconfig --out <file>` during the first phase. `status` shows which nodes and components have adopted the new CA. `complete` removes the old CA and refuses to do so while any reported node or local certificate still depends on it. `tachyk doctor` warns if a rotation remains in its first phase for more than 24 hours.

In a test rotation on a 3-node mTLS cluster under load, 34 requests completed with 0 errors. CI for this change ran 860 tests with 0 failures (7 ignored).

On clusters deployed with [Terraform and OpenTofu](https://github.com/tachyk/terraform-null-tachyk#cluster-ca-rotation), CA rotation is a manual operation and adds no module variables. Run it on a control-plane node that holds the local CA key. If the module supplies its own certificates through `tls_ca_pem`, `tls_server_cert_pem`, and `tls_client_cert_pem`, update those values as well so that new nodes receive the current certificates.

## Maintenance windows and automatic upgrades

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [maintenance windows documentation](https://github.com/tachyk/tachyk/blob/main/docs/upgrades.md#maintenance-windows-and-opt-in-automatic-upgrades).

`tachyk maintenance set|status|run-now|controller` schedules rolling upgrades in a recurring maintenance window. Windows use a named time zone and handle daylight saving time changes and windows that cross midnight. For example: `tachyk maintenance set --window "Sun 02:00-04:00 Europe/Berlin" --auto-upgrade patch`.

Automatic upgrades are off by default. Operators can opt in to patch or minor upgrades; major upgrades are never automatic. Inside the window, the controller verifies the release checksum file's Sigstore signature, checks the downloaded archive against that signed checksum file, runs preflight checks, and performs a rolling upgrade with automatic rollback on failure. Results are recorded as Kubernetes Events, and `tachyk maintenance status` shows the `MaintenanceCompleted` condition.

The root module and all 18 provider modules in [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk#maintenance-windows-and-automatic-upgrades) provide `maintenance_window` and `auto_upgrade` (`none` by default, `patch`, or `minor`). The controller installed by these modules runs on the first control-plane node and restarts only the local control-plane service. Multi-node clusters need a custom reload command that restarts the node named in `TACHYK_UPGRADE_TARGET`.

## Tiered backup retention and immutable backups

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [tiered retention](https://github.com/tachyk/tachyk/blob/main/docs/backup-restore.md#tiered-retention-hourly-daily-weekly) and [immutable backups](https://github.com/tachyk/tachyk/blob/main/docs/backup-restore.md#immutable-backups-with-s3-object-lock).

`tachyk backup prune` keeps the latest backups and the newest backup of each recent hour, day, and week, using `--keep-last`, `--keep-hourly`, `--keep-daily`, and `--keep-weekly`. A backup is kept if any rule retains it. `--dry-run` shows which backups would be kept or deleted without deleting anything. For point-in-time restore archives, pruning also preserves every WAL segment needed to replay the retained snapshots and to reach the latest archived state.

Manual backups can be protected with S3 Object Lock by passing `--object-lock-days` and `--object-lock-mode` to `tachyk backup create`. In `GOVERNANCE` mode, users with special permission can shorten or remove the retention period; in `COMPLIANCE` mode, no one can until it expires. The bucket must have Object Lock enabled. Pruning skips backups with active retention or a legal hold. Object Lock uses the standard S3 API and works with any S3-compatible object store that supports it; both modes were tested against a real MinIO server.

Scheduled backups in `tachyk serve` support the same retention and Object Lock settings. The root module and all 18 provider modules in [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk#scheduled-encrypted-s3-backups) expose six variables for these settings: `s3_backup_keep_last`, `s3_backup_keep_hourly`, `s3_backup_keep_daily`, `s3_backup_keep_weekly`, `s3_backup_object_lock_days`, and `s3_backup_object_lock_mode`.

## S3 backups with a private certificate authority

Available on [main](https://github.com/tachyk/tachyk/tree/main), in the next release. Pass `--s3-ca-file <PEM>` to `tachyk backup`, `tachyk restore`, or `tachyk dr`, or pass `--s3-backup-ca-file <PEM>` to `tachyk serve` for scheduled backups. The S3 client also trusts the operating system certificate store. Certificate and host name verification always remain enabled. Terraform deployments use `s3_backup_ca_file`. See [S3 TLS documentation](https://github.com/tachyk/tachyk/blob/main/docs/backup-restore.md#tls-and-private-certificate-authorities).

## io_uring network receive (opt-in)

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [io_uring network receive documentation](https://github.com/tachyk/tachyk/blob/main/docs/kernel-tuning.md#io_uring-network-receive-with-provided-buffer-rings).

`tachyk serve --io-uring-net auto|on|off` selects an optional receive path for the native API server, the Kubernetes HTTP compatibility shim, and incoming Raft peer connections. It uses io_uring multishot receive and a shared provided buffer ring. The default is `off`.

This receive path requires Linux 6.0 or later. If the kernel does not support it, or if io_uring is disabled by a sysctl or a seccomp filter, tachyk automatically falls back to Tokio/epoll. It is an opt-in option for workloads that prioritize lower watch latency over throughput.

Set `io_uring_net` to `auto`, `on`, or `off` (default `off`) in [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk). The variable is available in the root module, all 18 provider modules, and the kernel-hardening module.

See [io_uring receive measurements](#io_uring-receive-measurements).

## io_uring receive measurements

Available on main, in next release; not included in v0.5.1.

Measured on a Hetzner `ccx33` server (8 dedicated vCPUs) with 1,000 watchers; values are medians of three runs. Compared with Tokio/epoll, io_uring receive reduced watch p95 latency by 21.7% (3,743 µs versus 4,780 µs) and watch p99 latency by 13.4%.

Throughput was lower with io_uring receive: watch delivery decreased by 1.2% and ping throughput decreased by 12.1%. Throughput-oriented deployments should keep the default Tokio/epoll path.

## Protected memory for key storage

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [key storage documentation](https://github.com/tachyk/tachyk/blob/main/docs/kernel-tuning.md#10-memfd_secret-key-storage-roadmap-34).

On Linux, tachyk keeps long-lived private keys for TLS, Secrets storage, and the WAL, along with backup encryption keys, in `memfd_secret` memory. The kernel removes these pages from its direct map, never swaps them, and leaves them out of hibernation images. Reading this memory through `/proc/<pid>/mem` fails with `EIO`, and `process_vm_readv` fails with `EFAULT`, even for root. Keys are wiped from memory when dropped.

Select the storage with the global flag `--secret-memory auto|memfd-secret|mmap`; the default is `auto`. tachyk probes each new `memfd_secret` page before storing a key in it. If `memfd_secret` is unavailable or the locked-memory limit is reached, it automatically falls back to a weaker `mmap` allocation that is excluded from core dumps and locked when possible, but remains readable through `/proc/<pid>/mem` by a process with the required access. The first fallback logs a single warning, and `tachyk doctor` reports the reason.

`memfd_secret` requires Linux 5.14 or later with `CONFIG_SECRETMEM=y` enabled. In [tachyk/terraform-null-tachyk](https://github.com/tachyk/terraform-null-tachyk), set `secret_memory` to `auto` (default), `memfd-secret`, or `mmap` in the root module, any of the 18 provider modules, or the kernel-hardening module.

## Kubernetes conformance history

The latest complete run passed 467 / 467 Kubernetes v1.38.0 conformance specs on 2026-12-30 (3-node Hetzner cluster, main commit 53362dc, binary SHA-256 ad892d8301c417ba80f08df5ab9267827472feb84a9dba4b4c3695278d24606e, not a release; not CNCF-certified).

The conformance workflow on [main](https://github.com/tachyk/tachyk/tree/main) is scheduled to run the full suite of 467 Kubernetes conformance specs weekly. Recorded runs are listed in [conformance.md](https://github.com/tachyk/tachyk/blob/main/docs/conformance.md#recorded-full-cluster-runs) and [conformance-history.json](https://github.com/tachyk/tachyk/blob/main/docs/conformance-history.json). This automation is on main, in next release.

## Cozystack

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [Running tachyk on Cozystack](https://github.com/tachyk/tachyk/blob/main/docs/cozystack.md).

Running tachyk on Cozystack is officially supported and was tested on tenant virtual machines with Cozystack v1.8.1. tachyk runs anywhere: any cloud, on-premises, bare metal, edge, or air-gapped. Cozystack is one of the platforms that can host its Linux virtual machines.

The test covered a control plane and a worker in one tenant, tenant isolation, additional storage, snapshots, and backup and restore to S3-compatible storage. Several platform features have limitations or did not work as intended in the test, including disk resizing, external load balancer addresses, S3 with a private certificate authority, virtual machine restore, and some catalog applications. Live migration could not be tested on the single test host. Running Cozystack itself on tachyk was not tested. See the [tested feature matrix](https://github.com/tachyk/tachyk/blob/main/docs/cozystack.md#feature-matrix) for the full results.

## OpenStack integration (opt-in)

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [OpenStack Nova and Keystone integration](https://github.com/tachyk/tachyk/blob/main/docs/openstack.md#9-native-nova-and-keystone-integration).

tachyk runs anywhere: any cloud, on-premises, bare metal, edge, or air-gapped. It runs on standard Linux virtual machines created in OpenStack without cloud-specific integration. The default is `--cloud-provider none`.

With `--cloud-provider openstack`, nodes read instance metadata from config-drive or the metadata service and set their provider ID, addresses, region, availability zone, and instance type. The control plane authenticates with Keystone v3 and removes nodes whose Nova servers have been deleted.

The node autoscaler can create and remove OpenStack Nova worker servers with `provider: openstack`. It supports flavors, images, networks, security groups, and server groups. Configure these options in the [Terraform and OpenTofu modules](https://github.com/tachyk/terraform-null-tachyk).

## Linux kernel TLS (opt-in)

Available on [main](https://github.com/tachyk/tachyk/tree/main), in next release; not included in v0.5.1. See [Linux kernel TLS documentation](https://github.com/tachyk/tachyk/blob/main/docs/ktls-offload.md).

`--ktls off|auto|on` controls optional Linux kernel TLS for the native API, the Kubernetes HTTPS API and watch connections, and Raft mutual TLS. The default is `off`, which keeps TLS in userspace rustls. With `auto`, rustls completes the TLS handshake and the kernel then encrypts and decrypts records if the kernel and cipher suite are supported; otherwise, the connection falls back to userspace rustls. `on` requires kernel TLS support at startup.

Kernel TLS is disabled in FIPS builds. In those builds, `auto` uses userspace rustls and `on` stops startup with an error. The [Terraform and OpenTofu modules](https://github.com/tachyk/terraform-null-tachyk) provide the `ktls` variable.

Measured on a server with 4 dedicated vCPUs running Debian 13 and Linux 6.12, using software kernel TLS without network card offload. Values are medians of five runs transferring 512 MiB over TLS 1.3 loopback. CPU time combines the server and the client.

| Chunk size | Mode | Throughput (MiB/s) | Userspace CPU (s/GiB) | Total CPU (s/GiB) |
| --- | --- | --- | --- | --- |
| 64 KiB | Userspace rustls | 1324.0 | 0.758 | 1.399 |
| 64 KiB | Software kTLS | 1151.8 | 0.019 | 1.644 |
| 16 KiB | Userspace rustls | 1358.5 | 0.776 | 1.498 |
| 16 KiB | Software kTLS | 987.9 | 0.186 | 2.077 |

In this loopback benchmark, software kernel TLS saved userspace CPU time by moving work into the kernel. Total CPU time increased, and raw throughput was lower than with userspace rustls. Hardware offload on a network card was not measured.

On Linux kernels earlier than 6.13, a TLS 1.3 key update closes a kernel TLS connection so that the client reconnects. Incoming connections handled by kernel TLS bypass the optional io_uring receive path.

## Hardware Benchmarks (Scaleway `GP1-S`, 8 vCPU, Local NVMe)

Measured on AMD EPYC 7402P (Ubuntu 24.04, Linux 6.8.0, 8 client threads, 256 B values) against `etcd v3.7.5` and `kube-apiserver v1.38.0` on the same machine:

| Workload | `tachyk` | `etcd v3.7.5` | `kube-apiserver v1.38.0` |
| --- | ---: | ---: | ---: |
| Read 8T (p50) | **197,306 ops/s** (38.3 µs, UDS) | 2,031 ops/s (3.63 ms) | 184 ops/s (41.32 ms) |
| Durable Write 8T `fdatasync` (p50 / p99) | **1,125 ops/s** (8.50 / 13.87 ms, TCP) | 574 ops/s (10.38 / 138.34 ms) | 157 ops/s (49.45 / 84.68 ms) |
| 3-Node Quorum-Lease Read 8T | **84,719 ops/s** (86.9 µs) | 2,003 ops/s (3.62 ms) | — |
| Idle RSS (1-node) | **17.8 MiB** | 28.2 MiB | 228.3 MiB |
| OCI Cold-Start (`crun 1.14.1`) | **15.74 ms** p50 (100 pods in 907 ms) | — | — |

## Bare-Metal Kubernetes Distribution Benchmarks (Scaleway Elastic Metal)

Single-node clusters on Scaleway Elastic Metal `EM-B212X-SSD` servers (`fr-par-2`), 3 iterations per stack, medians reported. Batch 1 and Batch 2 ran on different physical servers with different CPU models and load generator placement, so compare stacks within one batch only. Full tables are in the [tachyk README](https://github.com/tachyk/tachyk#bare-metal-kubernetes-distribution-benchmarks-scaleway-elastic-metal).

### Batch 2: local load generator

2x Intel Xeon E5-2640 v3 (16 cores / 32 threads), 251 GiB RAM, load generator on the server.

| Stack | Bootstrap to node Ready (s) | 80-pod burst to Ready (s) | Write CRUD c=64 (ops/s) | Read c=64 (ops/s) | Watch fan-out (events/s) | Control plane idle RSS (MB) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **tachyk** | **3.537** | **1.309** | **6,763.58** | 11,250.08 | **61,141.52** | **69.43** |
| k3s v1.37.4 | 15.886 | 9.38 | 474.47 | 962.03 | 8,915.54 | 700.6 |
| Canonical Kubernetes v1.36.8 | 77.898 | 12.301 | 2,663.58 | 10,874.99 | 6,138.53 | 934.48 |
| Kubespray v2.32.0 | 425.067 | 9.501 | 2,886.03 | 10,490.35 | 6,509.59 | 664.97 |
| KubeKey | 166.47 | 9.562 | 3,039.31 | **11,512.15** | 6,103.05 | 907.2 |
| KubeEdge v1.23.1 | 44.662 | 124.664 | 2,954.39 | 8,746.36 | 6,758.66 | 726.14 |
| kind v0.33.0 | 57.796 | 9.414 | 2,613.43 | 10,560.36 | 6,084.32 | 525.87 |
| Minikube v1.39.0 | 106.917 | 9.347 | 2,791.27 | 11,283.74 | 6,209.99 | 525.37 |
| k3d v5.9.0 | 32.178 | 10.703 | 370.25 | 1,000.85 | 3,238.03 | n/a |

tachyk also recorded a kube-burner api-density wall time of 0.31 s (next fastest: Canonical Kubernetes, 10.53 s) and a ClusterLoader2 pod startup P50 of 905.7 ms with 0/3 SLO failures (every other stack: 3/3 SLO failures). The tachyk watch fan-out reached 61,141.52 events/s, but its watch p50 latency was 126.79 ms, higher than the other stacks (5.897 to 16.757 ms). KubeEdge was measured in a dedicated rerun; its edge copies of `kube-flannel` and `edge-eclipse-mosquitto` stayed in `CrashLoopBackOff`, while all 80 benchmark pods reached Ready in all 3 iterations. k3d control plane RSS was not captured by the host sampler.

### Batch 1: WAN load generator

2x Intel Xeon E5-2650 v2 (16 cores / 32 threads), 251 GiB RAM, load generator on a separate machine over the server's public IP.

| Stack | Bootstrap to node Ready (s) | 80-pod burst to Ready (s) | Control plane idle RSS (MB) |
| --- | ---: | ---: | ---: |
| **tachyk** | **3.035** | **1.398** | **69.13** |
| k3s v1.37.4 | 16.953 | 23.202 | 686.6 |
| k0s v1.37.4 | 42.0 | 22.382 | 545.12 |
| MicroK8s v1.37.4 | 17.957 | 29.848 | 434.62 |
| RKE2 v1.37.4 | 140.606 | 25.296 | 926.51 |
| Talos Linux v1.15.0 | 76.403 | 7.175 | 487.33 |
| kubeadm (Kubernetes v1.38.0) | 35.689 | 24.871 | 483.23 |
| KubeOne 1.15.2 | 217.538 | 25.067 | 655.92 |

## Secure defaults and signed upgrades on main

Available in builds from the current `main` branch; not included in the v0.5.1 release.

- **Secure defaults:** `tachyk serve` encrypts Secrets at rest by default, enforces Pod Security `restricted` outside system namespaces, and writes a rotating audit log. See [Secure Product Defaults](https://github.com/tachyk/tachyk/blob/main/docs/security/secure-defaults.md) and [Secrets Encryption](https://github.com/tachyk/tachyk/blob/main/docs/secrets-encryption.md).
- **Signed installation and upgrades:** The installer verifies Cosign signatures by default, `tachyk verify` verifies release artifacts offline, and `tachyk upgrade` refuses unsigned or tampered artifacts. See [Installation](https://github.com/tachyk/tachyk/blob/main/docs/installation.md).
- **Rekor transparency monitor:** Every six hours, a public workflow checks the Sigstore Rekor log for signatures made by tachyk signing identities and publishes its report. See [Rekor Transparency Monitor](https://github.com/tachyk/tachyk/blob/main/docs/security/rekor-monitor.md).
- **Linux kernel security:** Additional Landlock and process hardening, kernel security checks in `tachyk doctor`, and an optional host firewall. See [Linux Kernel Security Hardening](https://github.com/tachyk/tachyk/blob/main/docs/kernel-security.md).
- **Platform packages:** `tachyk platform` generates version-pinned GitOps repositories for Argo CD and Flux. See [Versioned Platform Packages](https://github.com/tachyk/tachyk/blob/main/docs/platform-packages.md). Watch the [live Argo CD and Flux recordings](https://github.com/tachyk/tachyk/blob/main/docs/platform-packages.md#live-argo-cd-and-flux-recordings).

## Contact

- Maintainers: `maintainers@tachyk.dev`
- Security disclosures: `security@tachyk.dev`
- Enterprise licensing: `licensing@tachyk.dev`
