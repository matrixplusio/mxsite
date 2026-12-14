---
title: "mxcwpp Product Handbook"
meta_title: "mxcwpp Product Handbook — MatrixPlus"
description: "Capabilities, deployment architecture, platform self-protection, and typical scenarios of mxcwpp, the open-source cloud workload protection platform."
date: 2026-12-12T10:00:00+08:00
layout: "document"
doc_type: "Product Handbook"
version: "2026-12"
draft: false
---

<p class="print:hidden"><a href="/resources/mxcwpp-handbook-en.pdf">Download PDF</a> · Version: 2026-12</p>

## 1. Introduction

mxcwpp is an open-source cloud workload protection platform (CWPP) for Linux hosts and Kubernetes. On the host side it runs an Agent plus plugins; the server side consists of seven services; all capabilities are managed from one console. The full code is open source under AGPL-3.0: <https://github.com/matrixplusio/mxcwpp>

Design principles:

- **Verifiable**: whether a detection capability is actually running is determined by the engine's own capability registry. Rule changes must be validated by replaying attack and benign samples.
- **Failures are visible**: degraded collection, a detection stage that produces nothing for a long time, or a notification with no recipient all raise alerts themselves instead of failing silently.
- **The platform itself is a target**: the delivery channel, host identity, and rule content are each independently verified; see section 4.

## 2. Capabilities

### 2.1 Asset inventory

- The host side periodically collects processes, ports, users, packages, services, cron jobs, containers, kernel modules, and more.
- Package coverage:
  - system packages (rpm / deb);
  - language ecosystems: Java jars, Python, Node.js, Go binary build info;
  - runtimes installed by hand in common directories (Java, Node.js, Go, Docker, etc.), with version detection.
- "Asset fingerprint" search across all hosts by dimension, e.g. which hosts have a given package installed or a given port open.
- Degraded collection is flagged on the package inventory, so that run's results are not interpreted as "package uninstalled".

### 2.2 Vulnerability management

- Direct integration with official OS vendor security advisories:
  - Red Hat CSAF, Rocky Linux, CentOS, Debian, Ubuntu, Alpine;
  - Chinese distributions: Anolis, openEuler, Kylin.
- Language packages are matched against OSV.dev; NVD supplements CVSS and CWE.
- Matching strictly compares distribution + major version + package name + architecture + version:
  - RHEL-compatible distributions are matched under compatibility rules;
  - Oracle Linux versions are converted to RHEL notation before comparison, preferring over-reporting to missing.
- Each vulnerability shows affected hosts, current version, fixed version, and whether a service restart is required.
- Remediation:
  - remediation tasks can be dispatched, including dry-run;
  - remediation commands run under a program-and-argument allowlist, never through a shell.
- Scheduled scans and remediation reports.
- Limits:
  - only packages and runtimes in common directories are identified; software unpacked to arbitrary directories can have its version recorded but is not part of vulnerability matching;
  - after a new vulnerability is ingested, already-scanned container images are flagged only after the next rescan.

### 2.3 Security baselines

- 30 built-in policies with 614 check rules:
  - CIS Benchmarks (generic Linux, RHEL, Docker, Kubernetes);
  - China's MLPS 2.0 (Dengbao);
  - common middleware.
- Single-host and bulk remediation, with remediation history.
- Rules that execute commands are only delivered if they match the released version byte for byte; tampered rules are blocked before delivery and audited.

### 2.4 Intrusion detection (host runtime)

- The Agent has built-in eBPF collection covering process execution, file, and network events. When the kernel does not qualify, it falls back to user-space collection and reports the degradation.
- Decisions rely on facts an attacker cannot change, so renaming programs or rewriting arguments does not bypass them:
  - the real type of stdin/stdout at the moment of exec;
  - the executable's hash;
  - its namespaces and container identity.
- Server-side detection engine:
  - CEL rule engine: every rule maps to a MITRE ATT&CK technique ID; rules are promoted in stages: draft → shadow → context → alert;
  - behavior sequence rules;
  - port scan detection;
  - real-time threat-intelligence IOC matching;
  - dedicated detection for privilege escalation, reverse shells, rootkit backdoors, and more.
- Agent-local rules: directly detect high-risk behavior such as reverse shells and container escapes.
- Per-host behavior baselines:
  - each host first learns its own baseline and starts detecting after 7 days;
  - deviations raise alerts;
  - triage verdicts feed back into that host's thresholds.

### 2.5 File integrity monitoring (FIM)

- Baselines key directories and files by policy; changes produce events and alerts.
- Policies, tasks, and events are managed separately.

### 2.6 Kubernetes security

- Cluster assets: nodes, pods, containers.
- Intrusion detection on Kubernetes audit logs.
- Container CIS baseline checks.
- Image vulnerability scanning: integrates with trivy-operator in the cluster and sends results back to the platform, viewable by cluster and image.

### 2.7 Alert operations

- Alerts can be aggregated and allowlisted; related alerts are merged into incidents with ownership and response deadlines.
- Notifications by severity and channel; failed notifications or missing recipients raise alerts themselves.
- Threat intelligence: import external IOC feeds and match them in real time in the rule engine.
- Reports: inspection reports and remediation reports.

### 2.8 Platform operations

- Component and plugin distribution: versioned rollout to hosts with signature verification.
- Audit log of key operations.
- Platform health metrics in Prometheus, including detection stages with no output, consumer lag, and degraded collection.

## 3. Deployment architecture

### 3.1 Components

- **Agent** (one per host):
  - manages plugin lifecycle and data reporting, supervised by systemd;
  - talks to the server over bidirectional gRPC streams with mTLS;
  - reconnects automatically and batches and compresses uploads.
- **Plugins** (separate child processes): asset collection, baseline, FIM, remediation, and more.
- **Seven server-side services**:

| Service | Responsibility |
|---|---|
| Manager | Console backend, REST API, task dispatch, service discovery |
| AgentCenter | Agent connections, certificate issuance, data forwarding |
| Consumer | Message consumption, writes to MySQL / ClickHouse |
| Engine | Detection and analysis |
| VulnSync | Syncs OS vendor security advisories |
| Scanner | Container image scanning (optional) |
| LLMProxy | LLM gateway (optional) |

- **Infrastructure**:
  - MySQL 8: business data;
  - ClickHouse: event archive and time-series data;
  - Kafka (KRaft mode): message bus; storage and detection consume separately without affecting each other;
  - Redis: cache, service discovery, distributed locks;
  - Prometheus: monitoring.

### 3.2 Data flow

Agents send data through AgentCenter into Kafka. Consumer writes it to storage and Engine runs detection, consuming in parallel. Alerts are written to the alert store, shown in the console, and pushed as notifications. VulnSync pulls vendor advisories, publishes them to Kafka, and matches them against each host's package inventory.

### 3.3 Deployment options

- **Single-node quick start (Docker Compose)**:
  - at least 4 CPU cores, 8 GiB memory (16 GiB recommended), 50 GiB disk;
  - one command generates all keys and certificates and brings up the full stack.
- **Cluster deployment** with the mxctl deployment tool, which renders and deploys multiple nodes:
  - stateless control plane that scales horizontally;
  - 3-node Kafka;
  - VulnSync elects a leader when running multiple replicas, so only one replica fetches;
  - MySQL and Redis high availability is built separately for production (replication, managed services, etc.).
- **Agent installation**: RPM / DEB packages or a one-line install script, with an enrollment token.
- **Supported host OS**: Rocky Linux 9/10, Oracle Linux 7/8/9, CentOS 7/8/9, Debian 10/11/12, Ubuntu 20.04/22.04. Physical machines, VMs, Docker hosts, and Kubernetes nodes are all supported.

## 4. Platform self-protection

- **Host identity**:
  - on first connection, the Agent pins the server identity using the CA fingerprint built into the install package;
  - after enrollment the server issues each host its own certificate, so a compromised host can be revoked individually and a leaked key does not affect other hosts;
  - subsequent connections enforce "certificate identity = reported host identity".
- **Command delivery boundary**: commands delivered to hosts and run as root are split into arguments, validated one by one, and executed under an allowlist, never through a shell.
- **Access control**:
  - the console API denies by default; unregistered endpoints are never allowed;
  - authorization by module × action; unauthorized attempts are audited.
- **Internal communication**: services use mutual TLS with a dedicated CA plus a shared-secret check; services refuse to start if the secret is empty or weak.

## 5. Typical scenarios

### Scenario 1: New vulnerability response

When a new high-severity vulnerability is disclosed and the vendor publishes an advisory, the platform ingests it automatically and lists affected hosts and fixed versions from the package inventory. On the container side, image scanning identifies affected images. For a worked example, see our post on [Java4Shell (CVE-2026-114938)](/en/blog/java4shell-cve-2026-114938/).

### Scenario 2: Host intrusion detection and triage

- Typical detections:
  - reverse shells, suspicious persistence (cron jobs, services, startup scripts);
  - container escapes, privilege escalation;
  - external port scans, connections matching threat intelligence.
- Alerts carry ATT&CK technique IDs and process context (command line, parent process, executable hash, container identity).
- Related alerts are merged into incidents for holistic triage.

### Scenario 3: Compliance baselines

Periodic checks against CIS and MLPS 2.0; non-compliant items can be remediated per host or in bulk, with records kept.

### Scenario 4: Kubernetes workload protection

- Cluster asset inventory, audit-log intrusion detection, container baselines;
- image vulnerability scanning covering running workloads.

### Scenario 5: Tamper protection for critical files

Enable FIM on key paths such as system configuration and web directories; changes alert in real time.
