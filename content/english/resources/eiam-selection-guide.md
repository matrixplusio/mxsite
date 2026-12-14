---
title: "Enterprise EIAM Selection Guide: From SSO and MFA to Zero-Trust Authorization"
meta_title: "Enterprise EIAM Selection Guide — MatrixPlus"
description: "A vendor-neutral framework for choosing an enterprise identity and access management platform: requirement layers, six evaluation dimensions, a PoC checklist, and common pitfalls, with primary sources for every standard cited."
date: 2026-12-12T10:00:00+08:00
layout: "document"
doc_type: "Whitepaper"
version: "2026-12"
draft: false
---

<p class="print:hidden"><a href="/resources/eiam-selection-guide-en.pdf">Download PDF</a> · Version: 2026-12</p>

## Summary

Enterprise identity and access management (EIAM) answers a simple question: **who can access which resources in which system, under what conditions**. As applications multiply, remote work becomes normal, and AI agents start calling internal services on people's behalf, the question has grown from "unified sign-in" into "continuous identity governance".

This guide offers a vendor-neutral selection framework: clarify the layers of your requirements first, then evaluate six dimensions — protocol coverage, authentication strength, authorization model, lifecycle governance, audit and compliance, and deployment and operations — and finish with a proof-of-concept (PoC) checklist. Every standard cited links to its primary source.

## 1. Separate the layers of your requirements

The most common reason selections fail is comparing requirements from different layers as if they were the same. Place your needs into these four layers and confirm, layer by layer, what you need now and in two years:

| Layer | Problem to solve | Typical capabilities |
|---|---|---|
| 1. Unified authentication | One account per employee; sign in once to reach every app | Single sign-on (SSO), unified portal |
| 2. Strong authentication | A leaked password doesn't mean a taken-over account | Multi-factor authentication (MFA), risk awareness, step-up verification |
| 3. Authorization governance | Everyone gets only the least privilege their work needs | Role-based access control (RBAC), per-app authorization, just-in-time elevation with approval |
| 4. Lifecycle and audit | Access granted on joining, adjusted on moving, cut on leaving — and traceable afterwards | Provisioning and deprovisioning, offboarding, tamper-evident audit |

The lower the layer, the more it depends on organizational process. Buying layer-1 capability and expecting it to solve layer-4 problems is the most common gap after a selection.

## 2. Evaluation dimensions

### 2.1 Protocol coverage: how many existing apps you can connect

Enterprise applications span many generations; what you can connect depends on the protocols the identity platform supports:

- **OpenID Connect (OIDC)**: an identity layer on top of OAuth 2.0, the first choice for new web apps, mobile apps, and APIs. [^oidc] [^oauth2]
- **SAML 2.0**: still the mainstay for many commercial SaaS products and traditional enterprise software. [^saml]
- **CAS**: common in Chinese universities and some in-house systems.
- **Form-fill**: for legacy systems with no standard protocol at all, the identity platform has to hold credentials and fill in the login form. It is a fallback whose security depends on how credentials are encrypted and when they may be retrieved.

What to check:

- Look beyond "supported" to the details: does OIDC enforce the authorization code flow with PKCE [^pkce], and support token refresh and RP-initiated logout? Does SAML support both IdP- and SP-initiated flows, Single Logout (SLO), and attribute mapping?
- Run the PoC with your three hardest applications, not the ones the vendor has already demoed.

### 2.2 Authentication strength: from passwords to phishing resistance

- **Password policy**: length, complexity, history, and lockout are the floor. NIST SP 800-63B's password recommendations (such as screening against breached passwords and not forcing periodic changes) are worth considering, weighed against local compliance requirements. [^nist63b]
- **Multi-factor authentication**: common factors include time-based one-time passwords (TOTP), SMS, email, push, and FIDO2/WebAuthn security keys or passkeys. Phishing resistance varies widely: TOTP, SMS, and email codes can all be relayed by a real-time man-in-the-middle phishing site; only origin-bound WebAuthn-type factors resist it by design. [^webauthn]
- **Step-up verification**: verifying once at sign-in is not enough for high-risk operations such as deleting data or changing permissions. Check whether the platform can require re-verification for specific operations, and how long the verification stays valid.
- **Risk awareness**: signals such as unusual location, impossible travel, and unfamiliar devices. Distinguish two levels of maturity: recording and alerting only, versus blocking or challenging in real time.

### 2.3 Authorization model: from "can sign in" to "can do what"

- **Coarse-grained (application level)**: who can see and enter which application. It should support granting by user, group, organization, and role, avoiding per-person configuration.
- **Fine-grained (inside the application)**: the identity platform issues roles or attributes as claims, and the application makes the decision. Confirm the format can be consumed directly by your target applications.
- **Just-in-time elevation**: standing high privilege is a major source of insider risk. The mature pattern is request → approval → time-limited grant → automatic revocation, with enforced separation of duties (requesters can't approve themselves).
- **Toward zero trust**: NIST SP 800-207 summarizes zero trust as granting no implicit trust based on network location and re-evaluating each access by identity, device, and context. [^nist207] For an identity platform this translates into short-lived tokens, resource-bound tokens, and sessions that can be revoked at any time.

**AI agents and API access are a new authorization scenario.** When AI clients call internal services through a gateway, check:

- whether tokens can be bound to a specific resource (OAuth 2.0 Resource Indicators [^rfc8707]);
- whether short-lived access tokens can be issued;
- whether the gateway can exchange for downstream tokens on behalf of the signed-in user (OAuth 2.0 Token Exchange [^rfc8693]) instead of sharing a high-privilege service account.

### 2.4 Lifecycle governance: offboarding matters most

- **Account sources**: where accounts come from (HR system, corporate directory, manual creation) and who maintains them.
- **Provisioning and deprovisioning**: SCIM is the standard protocol for provisioning accounts across systems. [^scim] Distinguish the direction: is the identity platform a SCIM server receiving pushes from upstream, or a client pushing and deprovisioning accounts in downstream applications?
- **Offboarding**: at minimum, disable the account, terminate all sessions immediately (including downstream applications already signed in), deprovision downstream accounts, and notify related systems. Test the word "immediately": in many systems, sessions already issued stay valid until they expire naturally after the account is disabled.

### 2.5 Audit and compliance

- **Coverage**: every write, successful and failed sign-in, permission change, and administrator view of sensitive data should be recorded.
- **Tamper evidence**: if audit records can be quietly rewritten by someone with database access, they lose their value as evidence. Look for hash chains, signed anchors, and the ability to verify independently offline.
- **Retention and forwarding**: can a minimum retention period be enforced? Can records be forwarded in real time to an independent logging platform?
- **Compliance mapping**: in China, Level 3 systems are assessed against GB/T 22239-2019 *Baseline for Classified Protection of Cybersecurity*; an identity platform mainly addresses its "secure computing environment" controls, and where a commercial cryptography assessment applies, confirm support for the Chinese SM algorithms. [^gb22239] Internationally, the common reference is access control under ISO/IEC 27001. [^iso27001] Note that software "supporting certain controls" is not the same as a system "passing an assessment or certification" — that depends on the whole deployment and management practices.

### 2.6 Deployment and operations

- **Deployment model**: SaaS or self-hosted; if self-hosted, does it support containers and Kubernetes, and is the backend stateless and able to run multiple replicas?
- **Data sovereignty**: where identity and audit data are stored, and whether that meets industry regulation.
- **Operability**: can configuration change online without restarts? Are there health checks and metrics? Do upgrades come with clear release notes and a rollback path?
- **Key management**: are signing keys and third-party secrets encrypted at rest, where does the master key live, and how is it rotated?

## 3. PoC checklist

Verify each item in a test environment and score by actual results, not product descriptions:

1. Pick the three hardest existing applications (one per protocol), complete SSO integration, and record the time taken.
2. Enforce MFA for administrator accounts and verify that accounts without a factor cannot bypass it.
3. Disable a test account signed in to several applications and time how long each application's session takes to end.
4. Is step-up verification required before deleting a high-risk permission? How long does the verification stay valid?
5. Submit a just-in-time elevation request: can the requester approve it? Is the permission revoked automatically at expiry?
6. Tamper with one audit record in the database: does the platform detect it?
7. Stop one replica of the identity platform: is sign-in affected?
8. Export the audit log and have a third party verify its integrity offline.

## 4. Common pitfalls

- **Treating SSO as all of IAM**: unified sign-in only solves the front door; permission sprawl and leftover access after offboarding are the main sources of security incidents.
- **Comparing feature lists only**: the same checkmark often hides very different depths of implementation. A PoC is more reliable than a feature comparison.
- **Ignoring how fast offboarding takes effect**: if sessions can't be revoked immediately, disabling an account is just a flag.
- **Treating "supports controls" as "compliant"**: compliance conclusions come from assessing the whole system and its management practices; no single piece of software can provide them.

## References (primary sources)

[^oauth2]: IETF RFC 6749, *The OAuth 2.0 Authorization Framework*. <https://www.rfc-editor.org/rfc/rfc6749>
[^oidc]: OpenID Foundation, *OpenID Connect Core 1.0*. <https://openid.net/specs/openid-connect-core-1_0.html>
[^saml]: OASIS, *Assertions and Protocols for the OASIS Security Assertion Markup Language (SAML) V2.0*. <https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf>
[^pkce]: IETF RFC 7636, *Proof Key for Code Exchange by OAuth Public Clients*. <https://www.rfc-editor.org/rfc/rfc7636>
[^nist63b]: NIST SP 800-63B, *Digital Identity Guidelines: Authentication and Lifecycle Management*. <https://doi.org/10.6028/NIST.SP.800-63b>
[^webauthn]: W3C, *Web Authentication: An API for accessing Public Key Credentials Level 2*. <https://www.w3.org/TR/webauthn-2/>
[^nist207]: NIST SP 800-207, *Zero Trust Architecture*. <https://doi.org/10.6028/NIST.SP.800-207>
[^rfc8707]: IETF RFC 8707, *Resource Indicators for OAuth 2.0*. <https://www.rfc-editor.org/rfc/rfc8707>
[^rfc8693]: IETF RFC 8693, *OAuth 2.0 Token Exchange*. <https://www.rfc-editor.org/rfc/rfc8693>
[^scim]: IETF RFC 7644, *System for Cross-domain Identity Management: Protocol*. <https://www.rfc-editor.org/rfc/rfc7644>
[^gb22239]: GB/T 22239-2019, *Information security technology — Baseline for classified protection of cybersecurity*; full text on China's national standards public system <https://openstd.samr.gov.cn/>
[^iso27001]: ISO/IEC 27001:2022, *Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. <https://www.iso.org/standard/27001>
