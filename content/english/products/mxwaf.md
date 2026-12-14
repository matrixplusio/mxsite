---
title: "mxwaf"
meta_title: "mxwaf — WAF and ingress gateway in one (preview) — MatrixPlus"
description: "mxwaf combines a web application firewall and an ingress gateway in one component: it inspects and blocks attacks on the same path that routes your traffic. Preview, in private beta, open source soon."
date: 2026-12-14
draft: false
---

{{< notice type="warning" title="Preview · Private beta · Open source soon" >}}
This version is meant for evaluation, test environments, and trying out beside production traffic in observe mode. It is **not recommended for protecting production**. To join the beta, [contact us](/en/contact/).
{{< /notice >}}

## Overview

**mxwaf** combines an **ingress gateway** and a **web application firewall** in a single component: it routes traffic to backend services, and inspects and blocks attacks on the same data path. There is no separate WAF to chain in front of or behind the gateway.

The current version runs on Kubernetes, is configured through the standard Gateway API, and installs with Helm. Deployment on traditional servers is planned.

## Key facts

- **0.1 preview**: in private beta, to be open-sourced soon under **AGPL-3.0**
- **Unmodified Envoy**: no patches to Envoy; the WAF engine is written in Rust and runs inside the proxy process as a dynamic module
- **ModSecurity rule language compatible**: passes all applicable regression cases of OWASP CRS 4.30 (a few cases handled by a front-end HTTP server do not apply)
- **Observe by default**: out of the box it inspects and records, and does not block

## Core capabilities

### 1. Attack detection

- Rules: the OWASP Core Rule Set, compatible with the ModSecurity rule language
- Semantic analyzers: SQL injection, XSS, command injection, path traversal, and template injection; record-only by default, with rules deciding what to block
- API validation: checks requests against OpenAPI 3.x definitions in JSON (off by default; definitions are supplied by the platform team)

### 2. Observe first, then block

- Watch events in observe mode, confirm nothing legitimate is hit, then switch on blocking per site or per route
- Clear a false positive from the console in one click: only the narrowest exclusion is created, and it is written to the audit log
- Requests that cannot be read or judged pass by default, each leaving an event and a count; sensitive routes can be set to refuse instead

### 3. Access control

- IP allow and deny lists, and IP groups
- Rate limits: record, challenge, or ban (counted separately on each gateway replica)
- Waiting room: queue visitors per route at peak load
- Authentication: OIDC single sign-on, JWT, external authorization, client certificates
- Human verification: a proof of work the browser completes on its own (integration in progress)

### 4. Ingress gateway

- Gateway API: HTTPRoute, GRPCRoute, TLSRoute, TCPRoute, BackendTLSPolicy
- Passes the Gateway API core conformance tests for HTTP (one of them needs an option that is off by default)
- Protocols: HTTP/1.1, HTTP/2, gRPC, WebSocket
- Backend traffic: load balancing, health checks, circuit breaking, outlier detection, consistent hashing
- Proxies created automatically for each Gateway, with hot configuration updates

### 5. Console and observability

- Attack event search and details, statistics dashboards, audit log
- Alert notifications: webhook, email, Feishu, WeCom
- Prometheus metrics, OpenTelemetry, access logs

## Architecture

{{< mermaid >}}
graph TB
  U[Clients] --> GW
  subgraph DP[Data plane]
    GW[Envoy gateway&lt;br/&gt;routing · TLS · rate limits]
    WAF[WAF engine · Rust&lt;br/&gt;rules · semantics · API validation]
    GW <-->|in-process| WAF
  end
  GW --> B[Backend services]
  CP[Control plane · Go&lt;br/&gt;Gateway API · policies] -->|xDS · mutual TLS| GW
  UI[Console] --> CP
  GW -.events.-> EV[(PostgreSQL / Kafka)]
{{< /mermaid >}}

## Current limits

The preview does not handle everything yet. Before you try it:

- Generic rules produce false positives on real traffic; observe and tune first
- Compressed request bodies, and anything past the inspection limit, are recorded but not inspected
- Many concurrent uploads can exhaust the proxy's memory; limit concurrency in front of the gateway
- Deploy the current version on Kubernetes; running it on traditional servers has not been validated yet

## Planned

These are **not available yet**. They are on the roadmap, with no release date set:

- Deployment on traditional servers (binary or virtual machine, without containers)
- Access restrictions by country and region
- More ways to authenticate visitors to your sites, such as Basic authentication
- Daily, weekly, and monthly reports
- DingTalk alert notifications
- Log forwarding to external systems
- MCP integration

## Where it fits

- Evaluating a combined WAF and gateway in a test environment
- Running beside production traffic in observe mode to see what your traffic contains
- Teams already on the Gateway API that want protection in the same configuration

## Join the beta

- Status: 0.1 preview, in private beta, open source soon
- License: AGPL-3.0
- The repository address will be published on this page once it is open

To try it early or talk through your needs, [contact us](/en/contact/).
