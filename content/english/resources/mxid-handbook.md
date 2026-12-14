---
title: "mxid Product Handbook"
meta_title: "mxid Product Handbook — MatrixPlus"
description: "Capabilities, integration, deployment, and compliance support of mxid, the self-hosted enterprise identity and access management platform."
date: 2026-12-12T10:00:00+08:00
layout: "document"
doc_type: "Product Handbook"
version: "2026-12"
draft: false
---

<p class="print:hidden"><a href="/resources/mxid-handbook-en.pdf">Download PDF</a> · Version: 2026-12</p>

## 1. Overview

mxid is a self-hosted enterprise identity and access management (IAM) and single sign-on (SSO) platform. It gives an organization one login portal, one admin console, and a set of standard protocol endpoints, so that internal applications share a single identity system. It can also act as the OAuth authorization server for AI agent (MCP) gateways.

mxid runs in your own environment; identity and audit data never leave your boundary.

> Editions: capabilities marked "Enterprise Edition" require an mxid Enterprise Edition license; everything else is in the open-source edition (<https://github.com/matrixplusio/mxid>). The open-source edition supports up to 100 users.

**Components**

| Component | For | Purpose |
|---|---|---|
| User portal | Employees | Sign-in, app launcher, consent, personal security settings (MFA, sign-in history) |
| Admin console | Administrators | Users, organizations, groups, roles, applications, policies, audit, system settings |
| Protocol endpoints | Applications | OIDC / OAuth 2.0, SAML 2.0, CAS 3.0 |
| Browser extension | Employees | Fills in credentials for legacy systems that only have a username/password form (Enterprise Edition) |

## 2. Capabilities

### 2.1 Standard protocols

**OpenID Connect 1.0 / OAuth 2.0**

- Authorization code flow with PKCE; refresh tokens; client credentials.
- Discovery document and JWKS endpoint; OAuth 2.0 Authorization Server Metadata (RFC 8414).
- RP-Initiated Logout and Back-Channel Logout.
- Client authentication: `client_secret_basic`, `client_secret_post`, `private_key_jwt`, and public clients.
- Authorization responses carry the issuer `iss` (RFC 9207) to help clients defend against mix-up attacks.
- Per-application claim mapping; groups and per-application roles can be issued as claims.

**SAML 2.0 (identity provider)**

- IdP-initiated and SP-initiated SSO; Single Logout (SLO).
- Metadata export; XML digital signatures on assertions.
- Per-application attribute mapping and group attributes.

**CAS 3.0**

- Ticket validation endpoints returning user attributes; group attributes.

### 2.2 AI agent (MCP) gateway authorization

- **Resource Indicators (RFC 8707)**: access tokens are bound to a specific upstream resource, which becomes the token audience (`aud`); unregistered resources are always rejected.
- **Short-lived JWT access tokens**: lifetime configurable from 60 to 600 seconds.
- **Resource server registration**: resource servers declare their scopes, and tokens carry only scopes both sides accept.
- **Token Exchange (RFC 8693)**: a gateway can exchange the signed-in user's token for a token to an upstream service and call it on the user's behalf, instead of sharing a high-privilege service account. The exchanged token keeps the original user identity, names the acting application in the `act` claim, and never outlives the original token. Every exchange and refusal is audited.
- **Client ID Metadata Documents (CIMD)**: native clients can use an HTTPS URL as their client ID; the server fetches and validates the metadata. Enabled by administrators as needed.

### 2.3 Authentication

- **Password policy**: length and complexity, password history, expiry, lockout after consecutive failures, and CAPTCHA after failures — all configurable in the console.
- **Multi-factor authentication**: TOTP (with one-time recovery codes), SMS codes, and email codes; can be required for everyone by policy, and accounts without a factor are forced to enroll first.
- **Passwordless sign-in**: email magic links and SMS code sign-in.
- **Step-up verification**: high-risk operations such as deletions and security configuration changes require completing MFA again, in both the portal and the console.
- **External identity providers (Enterprise Edition)**: sign in with Lark / Feishu or Microsoft Teams (Microsoft identity platform) accounts; these sign-ins are recorded in sign-in history too.
- **Sign-in risk signals (Enterprise Edition)**: for local sign-ins without a second factor and for external-IdP sign-ins, detects signals such as unusual location, impossible travel, and unfamiliar devices, writes risk events to the audit log, and can push alerts. Risk signals are for recording and alerting; they do not block sign-in.
- **Sign-in history**: every attempt, successful or failed, is recorded with time, method, source IP, and client; external-IdP sign-ins are recorded per provider.

### 2.4 Identity and authorization

- **Identity objects**: users, hierarchical organizations, groups.
- **Roles and permissions (RBAC)**: roles bind permissions defined down to individual operations (e.g. "reset user password"); roles can be granted to organizations, groups, or users; granting and revoking super-admin is audited separately.
- **Deny by default for admin APIs**: management endpoints reject access unless explicitly authorized.
- **Per-application access policies**: control who can access which application by user, group, organization, or role, with bulk grants.
- **Per-application roles**: define roles inside an application and issue them as claims.
- **Application templates**: preset integration templates for common applications.
- **Just-in-time elevation (Enterprise Edition)**: time-limited role or application grants through request → approval → automatic revocation at expiry; approval enforces separation of duties (no approving your own request) and requires step-up; revocation also terminates downstream OIDC / SAML / CAS sessions.

### 2.5 Sessions and lifecycle

- **Global single logout**: signing out of the portal or console terminates sessions in all downstream applications.
- **Account state takes effect immediately**: disabling, locking, or deleting a user, or an admin password reset, immediately revokes all of that user's sessions in the portal, console, and every protocol — no waiting for timeouts.
- **Offboarding**: one action disables the account, terminates all sessions, and logs out of downstream applications in the background; provides an application-footprint checklist and can notify the organization's IT / HR systems via HMAC-signed webhooks.
- **Downstream account deprovisioning (outbound SCIM 2.0, Enterprise Edition)**: on offboarding, deactivates the user's accounts in downstream applications over SCIM 2.0.

### 2.6 Form-fill single sign-on (Enterprise Edition)

For legacy web systems that support no standard protocol and only have a username/password form:

- Administrators register the application's login URL and form fields, or record one real sign-in with the browser extension to generate the configuration.
- Credentials can be held per user or set as shared credentials by an administrator, stored encrypted in mxid.
- The browser extension (Chrome / Edge, Manifest V3) retrieves credentials and fills and submits the form when the user opens the login page. Retrieval requires a valid portal session, a key bound to this installation, step-up verification, and access to the application; every retrieval is audited.
- On internal networks the extension can be distributed by enterprise policy, without an app store.

### 2.7 Audit

- **Complete trail**: every write operation, successful and failed sign-in, permission change, and administrator view of personal data is recorded as a separate event with time, actor, event type, result, resource, IP, client, and location.
- **Tamper evidence**: audit records enter an HMAC hash chain written in the same transaction as the business change, so a capture failure rolls back the operation; optional Ed25519-signed checkpoints anchor the chain periodically. A command-line tool exports records and verifies integrity offline.
- **Retention**: configurable retention with an enforced minimum.
- **Forwarding and alerts**: forward audit records in real time to an external syslog collector (RFC 5424, UDP / TCP / TLS); push selected security events to an alert webhook.

### 2.8 Administration and operations

- **Live configuration**: mail service, security policies, branding, sign-in methods, protocol defaults, and public URLs take effect immediately when changed in the console, without restarts.
- **Branding (Enterprise Edition)**: custom logo, primary color, and login page.
- **Observability**: Prometheus metrics (including audit write failures, forwarding, and anchoring lag) and readiness checks; per-user rate limiting; sign-in geolocation when an IP geo database is configured.
- **Reliable delivery**: outbound actions such as webhooks and deprovisioning go through a transactional outbox and survive process restarts.
- **Languages and UI**: Chinese and English; dark mode.

## 3. Integration

**Connecting an application**

1. Create an application in the console and choose a protocol (OIDC, SAML, CAS, or — in Enterprise Edition — form-fill), or start from a template.
2. Fill in redirect URIs, SP metadata, or service URLs for the protocol; configure claim / attribute mapping and per-application roles as needed.
3. Grant access in the application's access policy to users, groups, organizations, or roles.
4. Enter mxid's discovery URL or IdP metadata on the application side.

**Connecting an AI agent (MCP) gateway**

1. Register a resource server (the identifier of the upstream MCP service) in the console and declare its scopes.
2. Enable resource binding and JWT access tokens for the client application and list the allowed resource servers.
3. The gateway discovers mxid via RFC 8414 metadata; clients obtain short-lived, resource-bound tokens with authorization code + PKCE.
4. To call upstream services on the user's behalf, enable token exchange for the gateway application and configure scope mapping.

**Deployment**

- The backend is a single Go binary and the frontend is static assets; multi-architecture container images are provided.
- Requires PostgreSQL and Redis.
- Docker Compose and a Helm chart are provided; the backend keeps no local disk state, runs as multiple replicas, elects a leader for background jobs, and shuts down gracefully.
- Sensitive data such as signing keys, third-party secrets, and form-fill credentials is encrypted with AES-256-GCM; the master key is injected only via environment variables.
- The runtime image runs as a non-privileged user.

## 4. Compliance support

As the application system under assessment, mxid provides implementation and evidence for the following controls in the "secure computing environment" section of Level 3 in China's GB/T 22239-2019 *Baseline for Classified Protection of Cybersecurity* (MLPS 2.0). Whether an assessment is passed depends on the overall deployment and management practices; this handbook makes no such claim.

| Control | What mxid provides |
|---|---|
| Identification and authentication | Unique user IDs; password complexity, history, and expiry; lockout and CAPTCHA after failed sign-ins; idle and absolute session timeouts; password plus second factor; sign-in records |
| Access control | Role-based authorization; forced change of the initial admin password at first sign-in; disabling an account cuts sessions immediately; deny-by-default admin APIs; operation-level permissions; row-level scope checks enforced in the data access layer |
| Security audit | Covers important actions and security events of every user; records include time, user, event type, and result; tamper-evident hash chain and optional signed anchors; minimum retention; metrics for audit write failures |
| Intrusion prevention (application layer) | Separate security events for sign-in risk (Enterprise Edition), brute-force lockout, super-admin grants, and refresh-token reuse, with alert push; non-privileged runtime image |
| Data integrity and confidentiality | Signed tokens and assertions; salted one-way password hashing (bcrypt); encrypted sensitive configuration; transport TLS provided by the fronting reverse proxy or ingress gateway |
| Backup and recovery | Database backup script provided |
| Residual information protection | Passwords stored only as hashes; audit events persisted by field allowlist, without credentials; all sessions revoked when account state changes |
| Personal information protection | Administrator views of personal data audited separately; phone numbers, emails, and ID numbers masked in lists |
| Security management center (partial) | Real-time audit forwarding for central collection; security event alerts; centralized security policies that take effect online |

**Note**: mxid uses internationally standard algorithms such as bcrypt, AES-256-GCM, Ed25519, and SHA-256, and **does not include the Chinese SM2 / SM3 / SM4 algorithms**; second factors are TOTP, SMS, and email, not digital certificates or USB keys; security alerts are currently pushed only via webhook; trusted verification required at Level 3 must be provided by the hosting platform (trusted computing / TPM). Scenarios requiring a commercial cryptography application security assessment need separate planning.
