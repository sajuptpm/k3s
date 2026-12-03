# Upstream K3s Runners, Legacy AWS Perf Tests & Proxmox Self-Hosted Sizing Guide

**Repository**: `k3s-io/k3s` / `sajuptpm/k3s`  
**Scope**: Complete inventory of upstream CI/CD runners (GitHub-hosted & CNCF self-hosted), legacy `tests/perf/` status, `tests/docker/scale/` workload analysis, and Proxmox VE + Jenkins self-hosted sizing recommendations.

---

## 1. All Runners Used by Upstream K3s

Upstream K3s uses **7 distinct runner labels** across all 20 GitHub Actions workflows: **4 CNCF custom/self-hosted runners** (whitelisted under `cncf-ubuntu-*` in `.github/actionlint.yaml`) and **3 standard GitHub-hosted runners**.

### A. Self-Hosted / CNCF Runners (4 Runners)

| Runner Label | Specs (vCPU / RAM / Arch) | Workflow & Job | Upstream Condition & Purpose |
| :--- | :--- | :--- | :--- |
| **`cncf-ubuntu-32-128-x86`** | 32 vCPU / 128 GB / x86_64 | `.github/workflows/e2e.yaml` (`docker-large`) | Runs the full **5-server, 50-agent, 1,500-pod** Docker scale test (`tests/docker/scale/scale_test.go`). Gated upstream on `github.repository_owner == 'k3s-io'`. |
| **`cncf-ubuntu-16-64-x86`** | 16 vCPU / 64 GB / x86_64 | `.github/workflows/build-k3s.yaml` (`build`) | Used when `github.repository_owner == 'k3s-io'` for `amd64`, `windows/`, `riscv64`, or multi-arch binary/image builds. Falls back to `ubuntu-24.04` in forks. |
| **`cncf-ubuntu-16-64-arm`** | 16 vCPU / 64 GB / ARM64 | `.github/workflows/build-k3s.yaml` (`build`) | Used when `github.repository_owner == 'k3s-io'` for native ARM builds (`linux/arm64`, `linux/arm/v7`). Falls back to `ubuntu-24.04-arm` in forks. |
| **`cncf-ubuntu-8-32-x86`** | 8 vCPU / 32 GB / x86_64 | `.github/workflows/nightly-install.yaml` (`conformance`) | Used when `github.repository_owner == 'k3s-io'` and `matrix.suite == 'parallel'` for Sonobuoy/Hydrophone parallel DB conformance tests. Falls back to `ubuntu-24.04`. |

### B. GitHub-Hosted Standard Runners (3 Runners)

| Runner Label | OS / Arch | Workflows & Jobs |
| :--- | :--- | :--- |
| **`ubuntu-24.04`** | Ubuntu 24.04 LTS / x86_64 | Used across almost all workflows:<br>• `actionlint.yaml`, `codeql.yml`, `govulncheck.yml`, `scorecard.yml`, `validate.yaml`<br>• `airgap.yaml` (`export-images` for amd64, arm64, arm via Docker `--platform`)<br>• `build-k3s.yaml` (fork fallback for x86 builds)<br>• `e2e.yaml` (`test-e2e` Vagrant/KVM VMs, `test-docker` amd64, and `docker-large-fork`)<br>• `install.yaml`, `nightly-install.yaml` (Vagrant/KVM VM tests & serial conformance)<br>• `integration.yaml` (`test` Linux matrix)<br>• `unitcoverage.yaml` (`test-linux`, `test-mods`)<br>• `release.yml` (`push-release-image`, `upload-release-assets`, `dispatch-k3s-upgrade`)<br>• `trivy-trigger.yml`, `trivy-scan.yml`<br>• `epic.yaml`, `issue-filter.yaml`, `stale.yml`, `updatecli.yaml`, `updatecli_k8s.yaml` |
| **`ubuntu-24.04-arm`** | Ubuntu 24.04 LTS / ARM64 | • `e2e.yaml` (`test-docker` when `matrix.arch == 'arm64'`)<br>• `build-k3s.yaml` (fork fallback for native ARM builds) |
| **`windows-2022`** | Windows Server 2022 / x86_64 | • `integration.yaml` (`test-windows`)<br>• `unitcoverage.yaml` (`test-windows`) |

---

## 2. Status of Legacy AWS Performance Tests (`tests/perf/`)

**K3s does not use `tests/perf/` in any automated GitHub Actions CI/CD or release workflow.**

### Evidence in Repository
* **Not wired into CI:** `tests/perf/` has zero references in `.github/workflows/` or top-level build scripts; it is documented only for manual invocation in `tests/TESTING.md`.
* **Legacy 2019–2022 implementation:** Created in commit `128eff9b0` (Oct 2019), its last functional updates were in 2020–2022 (`b4d81a9e3`, `86be784aa`, `13c633da1`). The only later commit touching it (`ade82387f`, Sep 2025) was a repo-wide branch rename (`master` → `main`).
* **Hardcoded/outdated defaults:**
  * `tests/perf/scripts/config`: Hardcodes `K3S_VERSION="v1.0.0"`, `DOMAIN_NAME="loadtest.eng.rancher.space"`, `DB_INSTANCE_TYPE="db.m4.4xlarge"`, and MySQL `DB_VERSION=5.7`.
  * `tests/perf/server/main.tf` & `versions.tf`: Hardcodes `provider "aws"` (`region = "us-east-2"`, `profile = "rancher-eng"`) with Terraform `>= 0.12`.
  * `tests/perf/scripts/test`: Pulls a personal 2019 Docker image (`husseingalal/clusterloader:dev`).

### Active Scale & AWS Usage Today
* **Automated CI Scale Test:** `tests/docker/scale/scale_test.go` (added May 2026 in commit `9269a8f5c`), executed by `.github/workflows/e2e.yaml` (`Docker Large` / `Docker Large (Fork)`).
* **AWS Usage Elsewhere:**
  * `.github/workflows/release.yml` uses AWS S3 (`aws s3 sync`) for Rancher Prime artifact uploads (gated behind `ENABLE_UPSTREAM_RELEASE` in forks).
  * `tests/e2e/scripts/Jenkinsfile` references `AWS_SSH_PEM_KEY` for Rancher's external QA Jenkins cluster harness.

---

## 3. Scale Test Workload Breakdown (`tests/docker/scale/scale_test.go`)

| Mode | Runners Used | Servers / Agents (Docker Nodes) | Namespaces × Deployments × Replicas (Total Pods) | Duration / Timeouts |
| :--- | :--- | :--- | :--- | :--- |
| **Upstream `Docker Large`** (Go defaults) | `cncf-ubuntu-32-128-x86` (32 vCPU / 128 GB) | **5 servers + 50 agents** (55 K3s containers on 1 host) | `10 × 10 × 15` = **1,500 BusyBox pods** | Job timeout `45m`, Ginkgo timeout `40m`, `Eventually` waits `10m` |
| **Fork `Docker Large (Fork)`** | `ubuntu-24.04` (4 vCPU / 16 GB) | **1 server + 2 agents** (3 K3s containers) | `2 × 2 × 2` = **8 BusyBox pods** | Completes in **~8m 26s** |

### Resource Profile of the Full Upstream Test
* **Steady-state pod CPU is low:** Each pod runs `ghcr.io/k3s-io/mirrored-library-busybox:1.37.0` (`httpd -vvf`) with `cpu: 100m, memory: 16M` requests and no CPU limits. Idle `httpd` processes use almost zero CPU.
* **Burst bottlenecks occur in 3 phases:**
  1. **Bootstrap:** Starting 5 embedded-etcd K3s servers + 50 K3s agents concurrently.
  2. **Pod creation waves:** Scaling 10 namespaces sequentially (`containerd` + `runc` + CNI setup across 55 nodes for 1,500 pods).
  3. **Teardown:** Deleting all 10 namespaces within the `10m` `Eventually` timeout.
* **Disk I/O sensitivity:** 5 embedded-etcd containers doing frequent `fsync` writes require low-latency SSD/NVMe storage.

---

## 4. Proxmox VE + Jenkins Server Sizing Guide

### Evaluation of Target Hardware Specification
* **CPU:** 16 Physical Cores (single-socket)
* **RAM:** 128 GB
* **Storage:** `2× 480 GB` (OS) + `2× 1 TB RAID 1` (VM data)
* **Network:** Dual 1GbE / 10GbE
* **License:** 1× Proxmox VE Premium (single-socket)

#### Verdict
* **All standard K3s CI/CD + Jenkins (builds, unit tests, integration suites, Vagrant/KVM E2E, releases, and medium Docker scale tests up to ~20–30 agents):** **More than enough.**
* **Full upstream `Docker Large` (5 servers + 50 agents + 1,500 pods) alongside Jenkins:** **Workable when run exclusively**, but tight if heavy jobs run concurrently:
  * **CPU (16 Physical Cores):** If SMT/Hyper-Threading is enabled (32 threads), running the 55-node scale test **solo** via a Jenkins lockable resource usually completes within the 40-minute timeout because `busybox` workloads idle once scheduled. Without SMT (16 threads total), or alongside concurrent Go builds/Vagrant VMs, CPU contention risks `10m` convergence timeouts.
  * **RAM (128 GB):** After reserving memory for Proxmox OS/storage cache and Jenkins (~16–32 GB), ~96 GB remains for the scale VM—viable if run solo, tight if Jenkins is busy simultaneously.
  * **Storage (`2× 1 TB RAID 1`):** Must be **Enterprise SSD or NVMe** (avoid spinning HDDs or DRAM-less QLC SSDs due to etcd `fsync` latency). Set scheduled Docker/Vagrant/Jenkins cleanup so caches stay within ~1 TB.

### Recommended Proxmox VM Layout (on 16 Cores / 128 GB)
1. **Proxmox Host:**
   * Install Proxmox on **`2× 480 GB`** RAID 1; store VMs/ISOs/caches on **`2× 1 TB`** RAID 1.
   * **If using ZFS:** Cap `zfs_arc_max` to **8–12 GB** in `/etc/modprobe.d/zfs.conf` so ZFS does not claim up to 50% (64 GB) of host RAM.
2. **VM 1 — Jenkins Controller:** 4–6 vCPUs, 16–24 GB RAM, 150 GB disk.
3. **VM 2 — Heavy K3s Runner VM (Jenkins Agent / GitHub Actions Self-Hosted Runner):**
   * Use a **full KVM VM (Ubuntu 24.04 LTS)** — **do not use Proxmox LXC**, as nested containerd/cgroups v2/iptables across 55 K3s nodes requires a full VM kernel.
   * **CPU:** `24–30 vCPUs` (if 32-thread CPU) or `12–14 vCPUs` (if 16 threads), CPU type **`host`**, with **Nested Virtualization** enabled on the Proxmox host (required for Vagrant/libvirt tests in `install.yaml`, `nightly-install.yaml`, `e2e.yaml`).
   * **RAM:** `64–80 GB` normal (or `~96 GB` if running full 55-node scale exclusively with ballooning disabled).
   * **Disk:** `500–600 GB` on the RAID 1 SSD/NVMe mirror.
   * **Kernel sysctl inside runner VM:** Increase `fs.inotify.max_user_watches` (e.g., `1048576`), `fs.inotify.max_user_instances` (e.g., `8192`), and `fs.file-max` to support 55 K3s nodes + 1,500 pods.

### Optional Hardware Upgrades Before Purchase (Zero Contention)
* **CPU (24 or 32 Physical Cores, single-socket):** Proxmox VE subscriptions are licensed **per physical socket, not per core**—so a 24c or 32c single-socket EPYC/Xeon keeps the exact same **1× single-socket license** while removing CPU contention.
* **RAM (192 GB or 256 GB):** Allows allocating 128 GB cleanly to a full-scale runner VM while Jenkins and other VMs stay busy.
* **Disk (`2× 1.92 TB` or `3.84 TB` Enterprise NVMe/SSD RAID 1):** Ensures ample headroom for Go build caches, multi-OS Vagrant qcow2 boxes, Docker image layers, and fast etcd `fsync`.

### Alternative Medium-Scale Calibration (For Concurrent Jenkins + Scale Runs)
If running `Docker Large` concurrently with other Jenkins jobs on 16 cores / 128 GB RAM, pass calibrated flags to `tests/docker/scale/`:
```bash
ginkgo run -v -timeout=40m ./tests/docker/scale/ -- -ci -k3sImage=$K3S_IMAGE \
  -serverCount=3 -agentCount=20 -namespaceCount=5 -deploymentsPerNamespace=10 -replicasPerDeployment=10
```
*(23 K3s nodes with full 3-node HA etcd quorum + 500 pods, fitting comfortably in ~30–40 GB RAM.)*
