---
title: "Why we bet on open source: security software should be visible"
meta_title: "Why we bet on open source — MatrixPlus"
description: "MatrixPlus aims to build the best security products in open source. Why we chose open source, why AGPL-3.0, and where the line between Community and Enterprise editions sits."
date: 2026-12-12T08:10:00+08:00
categories: ["Industry"]
category: "industry"
author: "MatrixPlus Team"
tags: ["open source", "agpl", "matrixplus", "security products"]
draft: false
---

MatrixPlus is an internet team with members around the world. Our goal fits in one sentence: **build the best security products in open source.**

People often ask: why open-source a security product? Doesn't publishing the code make it easier for attackers to find bugs? This post answers that.

## 1. Security software is the most privileged software on your machines

A host security agent typically runs as root, loads eBPF programs, sees processes, files, and network connections — and some can kill processes outright. An identity platform holds the whole company's credentials and authorization relationships.

**Software this privileged that you cannot inspect** is a security problem in itself.

Open source makes it verifiable:

- what the agent collects and where it sends it — read the code;
- how rules decide and why an alert fired — trace it to the implementation;
- anything in doubt — audit it yourself or hire a third party.

We believe **trust should come from facts you can verify, not from a vendor's promises.**

## 2. "Doesn't public code help attackers?"

Security has a principle validated again and again: **a system's security should not depend on the secrecy of its design.** Encryption algorithms are public, as is most of the code in mainstream operating systems and browsers, and they are not less secure for it.

Closed source does not stop capable attackers from analyzing binaries; it does keep out many well-meaning eyes that would help you find problems. For security products, **being examined by more people is more reliable than pretending no one can look.**

## 3. Why AGPL-3.0

Our four core products — [mxcwpp](/en/products/mxcwpp/) (cloud workload protection), [mxid](/en/products/mxid/) (identity and access management), [mxcmdb](/en/products/mxcmdb/) (IT assets and configuration), and [ticketdesk](/en/products/ticketdesk/) (ticketing and alert response) — are all open source: mxcwpp, mxid, and mxcmdb under **AGPL-3.0**, ticketdesk under the more permissive MIT.

We chose AGPL over a more permissive license for the first three for a simple reason:

- **You are free to use, modify, and deploy privately**, with no restrictions on running it in your own environment;
- but if someone modifies it and **offers it to others as a network service**, they must open-source those changes too.

That guarantees **improvements stay with the community**, instead of becoming a closed service that locks users in.

## 4. No lock-in is a commitment

Open source is only the first step. We avoid lock-in in product design too:

- **Standard protocols first**: applications connect to mxid over OAuth 2.0, OIDC, and SAML, so replacing it doesn't mean rewriting them;
- **Your data can leave**: mxcmdb provides a REST API, ticketdesk supports webhook delivery, and both code and data structures are public;
- **Fully private deployment**: every product can run in your own environment without depending on our cloud.

## 5. Community and Enterprise: where the line is

We run a Community + Enterprise model:

- **Community Edition open-sources the core capabilities** and is genuinely usable in production — mxcwpp already runs on 3000+ hosts;
- **Enterprise Edition targets production at scale**, adding high availability, governance, compliance audit, and long-term support for organizations that need service guarantees.

We will not hide core security capabilities in the Enterprise Edition and leave the Community Edition as a trial shell. Whether an open-source security product deserves trust starts with whether its community edition actually works.

## 6. What open source means for us

Open source also holds us to account: whether the code is good, whether the design makes sense, whether we keep our promises — everyone can see. We accept that scrutiny because it is what we want the security industry to become: **transparent, verifiable, and not profiting from information asymmetry.**

If that resonates, follow and use our projects on [GitHub](https://github.com/matrixplusio), open an issue, or [talk to us](/en/contact/).
