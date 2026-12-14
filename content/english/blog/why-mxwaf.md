---
title: "Why build another WAF: where mxwaf comes from, its trade-offs and its hard problems"
meta_title: "Why build another WAF — MatrixPlus"
description: "Open-source rule engines and commercial WAFs are mature. So why build mxwaf? The problems we kept running into in cloud-native environments, the key trade-offs in mxwaf, how we solved the hardest problems on the way, and the semantic detection engine we are building now."
date: 2026-12-14T11:55:00+08:00
categories: ["Engineering"]
category: "engineering"
author: "MatrixPlus Team"
tags: ["waf", "gateway", "envoy", "gateway api", "semantic detection", "mxwaf"]
draft: false
---

Open-source WAF rule engines have been around for many years, and commercial WAFs are mature. Why build another one?

The answer comes from a few things we kept running into in cloud-native environments. This article covers what those problems were, the trade-offs mxwaf makes, how we solved the hardest problems on the way, and the semantic detection engine we are building next.

## 1. The problems we ran into

**The gateway and the WAF are two layers.** In Kubernetes, the ingress gateway handles routing, certificates and traffic management, while the WAF is usually another layer: a device or service in front of the gateway, or a plugin attached to it. Two layers often mean one more hop for every request and configuration kept in two places. A new route needs its protection configured separately, and the WAF does not know which team a route belongs to.

**False positives get the WAF switched off.** Rules look at spelling: one rule matches one way of writing an attack, and ordinary data that happens to look alike gets blocked. SQL keywords in a search box, HTML from a rich-text editor, a long token a third-party SDK writes into a cookie: any of these can trigger it. Block real users on day one, and the WAF is often switched off entirely, or tuned until it blocks almost nothing.

**You cannot see.** Every WAF meets requests it cannot judge: a body over the inspection limit, content it cannot read, a compressed body, an engine error. Often they are let through quietly, and nobody knows what was missed. Closed products add another blind spot: why something was blocked or allowed cannot be audited.

**One shared gateway, many applications.** When teams share a gateway, one team's configuration mistake or burst of abnormal traffic should not take down everyone else's applications.

## 2. What mxwaf is

[mxwaf](/en/products/mxwaf/) combines the ingress gateway and the web application firewall, and will soon be open source: routing, TLS, traffic management and attack detection happen on the same data path, and configuration follows the routes.

It is built for:

- Kubernetes ingress, with routes described by the Gateway API;
- gateways shared by several teams, each managing the applications and protection policies in its own namespace;
- self-hosting, with traffic and event data kept in your own environment;
- replacing an existing ingress layer while adding web protection at the same time.

Deployment in traditional environments (virtual machines, plain binaries) is planned.

## 3. Key trade-offs

**We do not write our own proxy.** HTTP parsing is one of the most dangerous places on a security boundary: when the gateway and the backend understand the same request differently, attacks such as request smuggling get their opening. So mxwaf's data plane is upstream Envoy, unmodified. The WAF engine is written in Rust and runs inside the proxy process as an Envoy dynamic module, working on the request Envoy has already parsed, with no second proxy in between.

**Configuration follows the routes.** mxwaf supports the Gateway API natively (HTTPRoute, GRPCRoute, TLSRoute, TCPRoute, BackendTLSPolicy). Protection policies are Kubernetes custom resources that attach to a single route, or to a whole gateway or namespace, with lower layers inheriting from higher ones. The team that owns a route manages its protection.

**Compatible with the existing rule ecosystem.** The engine is compatible with the ModSecurity rule language, following the behaviour of libmodsecurity v3 and Coraza, and passes the OWASP Core Rule Set (CRS) regression tests, except for a few cases that a front-end HTTP server handles. Teams already using ModSecurity rules can bring their custom rules and virtual patches along.

**Observe first, then block.** The factory default is observe mode: requests are inspected and recorded, not blocked. A request judged an attack but not blocked is marked "would have been blocked" in its event. Once a false positive is confirmed, it can be allowed from the event's details, with an exception covering only one rule (or one kind of semantic check) × one parameter × this application, on every path of that route. Allowing it takes a reason, which goes into the audit log, and the change is marked as a relaxation.

**Leave evidence even when you cannot judge.** A body that cannot be read is not refused outright: its raw content is scanned, and it is blocked only on a finding. For a body over the inspection limit, the start is inspected. **Every pass leaves an event, a count and a reason**, to look back on, count, and alert on. Routes that need to be stricter can set each of these back to refusing. Clear findings of the rules or the semantic layer in block mode still block; control-plane authentication, token checks and keys always fail closed.

**What a gateway should do.** HTTP/2, gRPC and WebSocket; TLS passthrough and TCP forwarding; client certificates, JWT, OIDC single sign-on and external authorization; rate limiting, waiting rooms and human verification (integration in progress); and a console with account sign-in, an audit log and alert notifications.

## 4. The hardest problems on the way

### Rule compatibility cannot be "close enough"

The biggest risk in rewriting a rule engine is being compatible only in appearance. How a variable expands, where a transformation stops, how anomaly scores add up: any small difference can let a request through that should have been blocked.

We treat the regression tests that ship with CRS as a contract: every case is run and recorded, the list of failures is committed and pinned, and no change to the engine may make a passing case regress. Regular expressions use Rust's `regex` crate, which does not backtrack: its worst-case matching time is bounded, so the catastrophic backtracking of backtracking engines (ReDoS) does not occur. The engine library forbids `unsafe` code.

### The WAF itself must not be knocked over

To inspect a request body, a WAF has to buffer it first. That is an attack surface reachable without authentication: many large bodies, or many bodies sent very slowly, can exhaust a proxy's memory and connections. A WAF that can be knocked over is worse than no WAF, because it takes every application behind it down too.

We limit the main costs one by one:

- the detection work for each request is bounded, in bytes and in time, and whatever goes past the bound is handled as "cannot judge" and recorded;
- the WAF's buffering of request bodies has an overall budget in bytes, which does not grow when tenants raise their inspection limits;
- requests already forwarded whose bodies have not finished arriving are limited per backend and per source network, with a minimum transfer rate;
- under memory pressure, Envoy's overload protection refuses new requests and connections, and service recovers on its own as the pressure falls.

This problem is not fully solved: a fast burst of many concurrent uploads can still exhaust the proxy's memory. With 0.1, limit concurrent connections in front of the gateway; we will keep tightening this in later versions.

### When the WAF cannot judge

As mentioned above, every WAF meets requests it cannot judge. The traditional choice is one of two: refuse them all, which hurts legitimate large uploads and can be turned against you; or let them all through, which is a blind spot that usually nobody notices.

We think the real problem is not which to choose, but silence: a silent pass is a blind spot nobody can see, and a silent refusal is a failure nobody can trace. So mxwaf lets these requests through by default and makes every one of those passes visible. The console's "To review" page lists them, and a sudden rise in one kind of pass often means someone is probing.

This trade-off has a cost: the window is real, and an attacker may try to make requests that cannot be judged on purpose. Our list of known limits says so, and will be published with the code; routes sensitive to it can set these cases back to refusing, together with per-source rate limits.

### Many tenants, one gateway

On a shared gateway, configuration in one namespace must not break the whole gateway. Access is authorized by namespace, so tenants see and change only their own routes and policies. The routes, policies and access-rule entries in effect per namespace are bounded by quotas, and what goes over does not take effect, with the reason in its status, affecting only the namespace over its quota. A misconfigured policy does not take effect and says why in its status; the control plane checks configuration before sending it, so one bad piece cannot block updates to the whole gateway.

## 5. Next: the semantic detection engine

Rules look at spelling, and that is where false positives come from. Take SQL injection: `in stock or backorder` and `' or 1=1` are both conditions in grammar. The difference is that the first changes nothing in the query it lands in, while the second closes a string and makes the condition always true.

The semantic detection engine we are building looks at effect rather than spelling. Every value goes through lexing, parsing and semantic analysis, then is matched against a threat model, to answer one question: what would this value do if it reached an interpreter (a database, a browser, a shell), and is that an attack. Different spellings of the same effect are one finding; text that does nothing is not a finding, however much it looks like an attack.

This is much harder than it sounds. Four problems stand out:

- **Dialects.** The WAF does not know which database, shell or browser the backend uses. So we take dialects at their widest: a spelling has an effect if it has one in any common implementation.
- **Unparseable does not mean harmless.** Attack payloads are often fragments, broken on purpose. When a parse stops partway, the effects already established still count; a value that cannot be parsed falls back to a more conservative judgement, rather than being let through as harmless.
- **Many readings of one value.** A backend may decode a value first, join it with others, or interpret it in another context. We read it every one of those ways and take the strongest conclusion, while keeping the work linear, so that no reading can become a way to slow the gateway down.
- **Location.** The same payload means different things, with different false-positive risks, in a query parameter, a cookie, a request header, JSON or XML; the threat model gives confidence by location.

The move happens one attack category at a time. For a category to move from rule-based to semantic judgement, all of these must hold: on public labelled attack sets, detection is no lower than CRS; on public ordinary traffic, false positives are clearly lower; a reviewer who did not build it has looked for bypasses as an attacker; overall detection does not drop after the switch; and time per request does not rise. Protection does not drop along the way. The rule engine stays, for custom rules and virtual patches.

To be clear: the evaluation uses public data sets, so it measures coverage of publicly known payloads, not a detection rate for real attacks; the semantic engine is still in development and adversarial review, and by default detection is still decided by rules.

## 6. How we keep these claims honest

The worst thing for a security product is to look right. mxwaf has a hard rule: every change touching rule parsing, rule evaluation, body parsing, verdict logic or authentication is reviewed before merging by someone who did not write it. The reviewer takes an attacker's view, works out concrete bypasses for each attack surface, writes what can be reproduced as tests, and each finding is either fixed or accepted with the reason written down; then another round follows, until no high-severity issue remains.

We also write down what we cannot do: known limits have their own document, to be published with the code, and anything not verified is marked "unverified" rather than stated as fact.

## 7. Where it stands, and where it is going

mxwaf is a 0.1 preview, in private testing, and not recommended for protecting production. It will be released as open source under AGPL-3.0.

Our goal is an open-source, auditable WAF gateway that truly fits cloud-native environments: rules you can see, decisions you can explain, and a record of everything let through. Besides the semantic detection engine, the plans include deployment in traditional environments, access control by region, reports, log shipping and MCP integration.

References:

- Gateway API: <https://gateway-api.sigs.k8s.io/docs>
- Envoy dynamic modules: <https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/advanced/dynamic_modules>
- OWASP Core Rule Set: <https://github.com/coreruleset/coreruleset>
- Complexity guarantees and untrusted input in Rust's `regex` crate: <https://docs.rs/regex/latest/regex/#untrusted-input>
