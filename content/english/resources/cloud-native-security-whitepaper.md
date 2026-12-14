---
title: "Cloud-Native Security in Practice: A Whitepaper"
meta_title: "Cloud-Native Security in Practice: A Whitepaper — MatrixPlus"
description: "A security methodology for container and Kubernetes workloads: threat surface, protection framework, technology choices, and adoption path, grounded in public standards and primary sources."
date: 2026-12-12T10:00:00+08:00
layout: "document"
doc_type: "Whitepaper"
version: "2026-12"
draft: false
---

<p class="print:hidden"><a href="/resources/cloud-native-security-whitepaper-en.pdf">Download PDF</a> · Version: 2026-12</p>

## 1. Introduction

As workloads move from virtual machines to containers and Kubernetes, the thing being protected changes from "a long-lived server" to "a set of containers created and destroyed at any moment". Images decide half the risk at build time, and the orchestrator itself becomes a high-value target. Many problems are invisible to traditional host security tools: processes inside containers, runtimes in images that were not installed as system packages, permission changes inside the cluster.

This whitepaper is organized as threat surface → protection framework → technology choices → adoption path. It cites public standards and primary sources wherever possible, and states the limits of each class of technique.

## 2. Threat surface

### 2.1 By component: five risk areas

NIST SP 800-190, *Application Container Security Guide* (September 2017), groups the major risks of container environments into five areas: images, registries, orchestrators, containers, and host operating systems. Its countermeasures add a hardware layer, recommending a hardware root of trust (such as a TPM) as the basis for trusted computing. [1]

| Area | Major risks listed by NIST |
|---|---|
| Images | Image vulnerabilities, configuration defects, embedded malware, embedded clear-text secrets, use of untrusted images |
| Registries | Insecure connections to registries, stale images in registries, insufficient authentication and authorization restrictions |
| Orchestrators | Unbounded administrative access, unauthorized access, poorly separated inter-container network traffic, mixing of workload sensitivity levels, orchestrator node trust |
| Containers | Vulnerabilities in the runtime software, unbounded network access from containers, insecure container runtime configurations, app vulnerabilities, rogue containers |
| Host OS | Large attack surface, shared kernel, host OS component vulnerabilities, improper user access rights, host OS file system tampering |

### 2.2 By attacker behavior: the ATT&CK Containers matrix

MITRE ATT&CK provides a Containers matrix covering both the orchestration layer (Kubernetes) and the container layer (e.g. Docker). It is organized by tactics: Initial Access, Execution, Persistence, Privilege Escalation, Stealth, Defense Impairment, Credential Access, Discovery, Lateral Movement, and Impact. [2] It is a more direct way to check detection coverage than a component view: every tactic should have at least one way to see the attacker.

### 2.3 The most common entry points in practice

- **Insecure workload configurations, overly permissive authorization, misconfigured and vulnerable cluster components**: K01, K02, and K07 in the OWASP Kubernetes Top 10 (2025). [3] Supply chain vulnerabilities, K02 in the 2022 edition, also deserve attention.
- **Application runtime vulnerabilities**: take OpenJDK "Java4Shell" (CVE-2026-114938), disclosed in November 2026, which only triggers on specific CPU instruction sets. Affected JDKs are often unpacked straight into application images without a package manager, so traditional package scanning cannot see them. See our [Java4Shell](/en/blog/java4shell-cve-2026-114938/) post.
- **Container escape**: privileged containers, mounting the host file system or the container runtime socket, and similar; see ATT&CK T1611 "Escape to Host". [4]
- **Attacks on detection itself**: renaming or copying executables or switching interpreters to defeat rules that depend on program names and command lines; or degrading collection when nobody notices the degradation.

## 3. Protection framework

Four lifecycle stages, plus one requirement across all of them: the security of the platform itself.

| Stage | Goal | Key controls |
|---|---|---|
| Build | Don't ship known risks in images | Centrally managed, version-pinned base images; image vulnerability scanning; SBOM |
| Deploy | Keep dangerous configuration out of the cluster | Pod Security Standards (PSS); admission control; least-privilege RBAC |
| Run | See and judge attack behavior | Process, file, and network event collection; rule and behavior detection; audit-log detection |
| Respond | Act promptly and close the loop | Alert severity and aggregation; on-call and response deadlines; recorded actions; rule retrospectives |
| The platform itself | The security platform must not become a new entry point | Integrity of host identity, delivery channel, and rule content; least privilege |

Reference baselines:

- Kubernetes Pod Security Standards define three levels — Privileged, Baseline, Restricted — enforced per namespace by the Pod Security admission controller in enforce / audit / warn modes. [5]
- NSA and CISA, *Kubernetes Hardening Guidance*. [6]

Four principles matter more than any specific tool:

1. **Not seen is not safe**: "zero findings" only means the scanner found nothing within what it can recognize. Every detection must state its blind spots.
2. **Failures must be visible**: degraded collection, a detection stage with no output for a long time, a notification with no recipient — each should raise an alert. The most dangerous failure is "process healthy, logs clean, capability empty".
3. **Rely on facts attackers can't change**: program names and argument styles are trivially changed. An executable's hash, the real type of stdin/stdout at exec time, and namespaces are not.
4. **Prove detection with samples**: every rule needs at least one true-positive sample and one evasion-variant sample, replayed before and after each change; neither recall nor false-positive rate may get worse.

## 4. Technology choices

### 4.1 Runtime collection

| Method | Strengths | Limits |
|---|---|---|
| eBPF | In-kernel, low overhead, captures context at the moment of exec | Depends on kernel version and configuration; needs a fallback |
| User-space /proc polling | Best compatibility | Time gaps; short-lived processes are missed |
| Kernel audit (auditd) | Built into the OS | High event volume, complex configuration, weak container context |

Recommendation: use eBPF as the primary source, fall back to user-space collection automatically when the kernel doesn't support it, and report the degradation. Container identity should be derived in the kernel from the process's cgroup hierarchy, not trusted solely from the container runtime API.

### 4.2 Detection methods

- **Rules (e.g. CEL expressions, sequence rules)**: explainable and replayable, suited to known techniques. Promote rules in stages — draft → shadow → context → alert — and observe false positives on real traffic before each promotion.
- **Behavior baselines**: learn each host's normal behavior and report deviations. They need a learning period, and triage verdicts must feed back into thresholds.
- **Machine-learning scoring**: good for ranking alerts, not for deciding alerts on its own; training data must be protected against poisoning.

### 4.3 Vulnerability management

- **Intelligence sources**: prefer official distribution vendor advisories (e.g. Red Hat CSAF and each distribution's errata), which give fixed versions with distribution suffixes. Use cross-ecosystem databases such as OSV for language packages.
- **Matching**: compare strictly on distribution + major version + package name + architecture + version. Vendors often backport fixes into older version numbers, so looking only at upstream versions misleads.
- **Blind spots**:
  - unpacked runtimes (JDK, Node.js, etc.) don't appear in package databases and need file probing or in-container checks;
  - after a new vulnerability is ingested, already-scanned images are flagged only after the next rescan.
- **Exchange**: CISA's minimum requirements for VEX note that CSAF, CycloneDX, and OpenVEX can contain or be used to generate VEX documents, stating whether a product is affected by a vulnerability. [7]

### 4.4 Kubernetes auditing

Kubernetes audit logs record events by stage (RequestReceived, ResponseStarted, ResponseComplete, Panic) at one of four levels (None, Metadata, Request, RequestResponse). The audit policy is evaluated in order and the first matching rule sets the level. [8] Log sensitive resources such as Secrets, RBAC, exec / attach, and admission configuration at Metadata level or higher, and feed them into detection.

### 4.5 Security design of the platform itself

A security platform holds high privileges over every host. When choosing one, confirm:

- **Host identity**: one certificate per host, individually revocable; never one client certificate shared across hosts.
- **Delivery channel**: commands sent to hosts are structurally validated and run under an allowlist, never assembled into a shell string.
- **Console authorization**: deny by default; unregistered endpoints are not allowed; unauthorized attempts are audited.
- **Integrity of rules and update packages**: verify signatures or content digests, so that compromising the server does not mean controlling every host.

## 5. Adoption path

| Phase | What to do | Acceptance criteria |
|---|---|---|
| 0 Asset inventory | Inventory all hosts, containers, images, runtimes, and exposed ports | Coverage is measurable; degraded collection is visible |
| 1 Vulnerabilities and baselines | Ingest vendor advisories; periodic CIS / MLPS baseline checks | Affected assets can be found once an advisory is out; non-compliant items have remediation records |
| 2 Runtime detection | Deploy collection; run rules in shadow before promotion | Every rule has true-positive and evasion samples; false-positive rate is acceptable |
| 3 Cluster protection | Ingest audit logs; move Pod Security Standards from warn / audit to enforce | Sensitive operations alert; non-compliant workloads are blocked |
| 4 Operational loop | Notifications, on-call, response deadlines, incident merging, regular retrospectives | Alerts are owned and handled on time; retrospective findings feed back into rules |

Lessons learned:

- **Inventory before detection**: without a complete asset picture, detection coverage is meaningless.
- **Promote rules on data**: launching straight at alert level floods the queue, and the rule soon gets switched off entirely.
- **Verify fixes at runtime**: upgrading a package without restarting the process, or updating a base image without rebuilding application images, fixes nothing.
- **Put the platform in your threat model**: reason layer by layer about attacker privilege — host user, host root, write access to the platform database, control of the platform console. At each layer, how would they evade detection or abuse platform features? Each needs a countermeasure or an explicit acceptance rationale.

## 6. How mxcwpp maps to this framework

The open-source platform mxcwpp (<https://github.com/matrixplusio/mxcwpp>) covers the following parts of the framework; see the [mxcwpp Product Handbook](/en/resources/mxcwpp-handbook/):

- Assets: host assets and package inventory, including runtimes installed by hand in common directories; Kubernetes cluster assets.
- Vulnerabilities: vendor advisories and OSV matching; container image scanning; remediation tasks.
- Baselines: CIS and MLPS 2.0 checks and remediation.
- Runtime: eBPF collection with visible degradation; CEL and sequence rules; per-host behavior baselines; threat-intelligence matching; file integrity monitoring; Kubernetes audit-log detection.
- Operations: alert aggregation and incident merging, notifications, response deadlines, reports.
- The platform itself: per-host certificates; command-delivery allowlist and deny-by-default console API (these two are implemented in code with automated tests but have not yet been specifically exercised in production).

## References

1. NIST SP 800-190, Application Container Security Guide (September 2017). <https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-190.pdf>
2. MITRE ATT&CK, Containers Matrix. <https://attack.mitre.org/matrices/enterprise/containers/>
3. OWASP Kubernetes Top Ten. <https://kubernetes-top10.owasp.org/>
4. MITRE ATT&CK, T1611 Escape to Host. <https://attack.mitre.org/techniques/T1611/>
5. Kubernetes, Pod Security Standards / Pod Security Admission. <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
6. NSA & CISA, Kubernetes Hardening Guidance. <https://media.defense.gov/2022/Aug/29/2003066362/1/1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF>
7. CISA, Minimum Requirements for Vulnerability Exploitability eXchange (VEX) (April 2023). <https://www.cisa.gov/sites/default/files/2023-04/minimum-requirements-for-vex-508c.pdf>
8. Kubernetes, Auditing. <https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/>
