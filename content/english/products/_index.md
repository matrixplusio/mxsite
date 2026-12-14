---
title: "All Products"
meta_title: "All Products — MatrixPlus"
description: "MatrixPlus builds an enterprise product portfolio around security and identity — open-source Community Editions, commercial Enterprise Editions, open standards, no lock-in."
layout: "products"
draft: false

label_detail: "Learn more"
label_contact: "Talk to sales"
label_highlights: "Key capabilities"

products:
  - key: "mxcwpp"
    tag: "Cloud Workload Protection · CWPP"
    name: "mxcwpp"
    tagline: "Cloud-native workload protection platform"
    status:
      key: "ga"
      label: "GA"
    description: "A unified security plane across hosts, containers, and Kubernetes. Runtime detection, vulnerability management, configuration baselines, and compliance audit — one platform. Community Edition is fully open source; Enterprise Edition targets production at scale."
    detail_url: "/en/products/mxcwpp/"
    repo_url: "https://github.com/matrixplusio/mxcwpp"
    contact_url: "/en/contact/"
    highlights:
      - "Host · container · Kubernetes unified protection"
      - "eBPF runtime threat detection"
      - "Image and host vulnerability scanning"
      - "CIS / NIST / MLPS configuration baselines"
      - "Code scanning (SAST) and dependency audit"
      - "OpenTelemetry / OCSF open standards"
      - "Plugin-based detection rule architecture"
      - "Attack-chain visualization and remediation"
    editions:
      - name: "Community Edition"
        open: true
        label: "AGPL-3.0"
        description: "Full core capability, free and open. Built for individuals, small teams, and community contributors."
      - name: "Enterprise Edition"
        open: false
        label: "Commercial"
        description: "Production at scale: HA, multi-tenancy, compliance, SLA, long-term support."

  - key: "mxwaf"
    tag: "Web application firewall · WAF"
    name: "mxwaf"
    tagline: "WAF and ingress gateway in one"
    status:
      key: "beta"
      label: "Preview · Private beta"
    description: "Inspects and blocks attacks on the same path that routes your traffic. Built on unmodified Envoy with a Rust detection engine, configured through the Kubernetes Gateway API, and set to observe before it blocks. The preview is not recommended for protecting production."
    detail_url: "/products/mxwaf/"
    contact_url: "/contact/"
    highlights:
      - "ModSecurity rule language and OWASP CRS"
      - "Semantic analysis for SQLi, XSS, and more"
      - "IP lists, rate limits, and waiting room"
      - "OIDC, JWT, and client certificates"
      - "Gateway API routing with gRPC and WebSocket"
      - "Blocking switched on per site or route"
      - "One-click false-positive clearing, audited"
      - "Alerts, Prometheus metrics, access logs"
    editions:
      - name: "Preview"
        open: false
        label: "Open source soon"
        description: "Version 0.1 is in private beta, to be open-sourced under AGPL-3.0. Contact us to try it early."

  - key: "mxcmdb"
    tag: "Configuration · CMDB"
    name: "mxcmdb"
    tagline: "Open-source IT asset management and operations console"
    status:
      key: "ga"
      label: "GA"
    description: "Keep a clear record of who owns every physical server, VM, cloud host, and network device — and handle SSH keys, batch execution, web terminals, and audit from the same console, with no agent on target hosts."
    detail_url: "/en/products/mxcmdb/"
    repo_url: "https://github.com/imkerbos/mxcmdb"
    contact_url: "/en/contact/"
    highlights:
      - "Asset inventory: physical / VM / cloud host / network device / cabinet"
      - "Project, owner, department, environment, and custom tags"
      - "Agentless collection of system and hardware facts over SSH"
      - "SSH key deployment, revocation, and rotation"
      - "Batch commands, playbooks, and file distribution"
      - "Web terminal with session recording and playback"
      - "IP address management (IPAM)"
      - "Approval flow and audit log"
    editions:
      - name: "Community Edition"
        open: true
        label: "AGPL-3.0"
        description: "Every asset management and operations feature, free and open."
      - name: "Enterprise Edition"
        open: false
        label: "Commercial"
        description: "Deployment support, custom development, long-term maintenance."

  - key: "ticketdesk"
    tag: "Ticketing & Service Desk"
    name: "ticketdesk"
    tagline: "Open-source ticketing and service desk"
    status:
      key: "ga"
      label: "GA"
    description: "Open-source ticketing for IT, security, and customer support teams — multi-channel intake, SLA management, automated workflows, and a customer portal. Works with mxcwpp / mxid out of the box for a full operations loop."
    detail_url: "/en/products/ticketdesk/"
    repo_url: "https://github.com/imkerbos/ticketdesk"
    contact_url: "/en/contact/"
    highlights:
      - "Multi-channel intake (web / email / API / IM)"
      - "Assignment rules and escalation policies"
      - "SLA management and timeout alerts"
      - "Visual workflow editor"
      - "Customer self-service portal and knowledge base"
      - "Reports, dashboards, and exports"
      - "Linked to security platform"
      - "Full REST API"
    editions:
      - name: "Community Edition"
        open: true
        label: "MIT"
        description: "Full ticketing and service desk, free and open."
      - name: "Enterprise Edition"
        open: false
        label: "Commercial"
        description: "HA, deep integration, compliance audit, long-term support."

  - key: "mxid"
    tag: "Identity & Access · EIAM"
    name: "mxid"
    tagline: "Enterprise identity and access management"
    status:
      key: "ga"
      label: "GA"
    description: "A unified Enterprise IAM platform — identity, access, and compliance in one source of truth. Community Edition open-sources the core; Enterprise Edition targets enterprise-scale governance with HA and long-term support."
    detail_url: "/en/products/mxid/"
    repo_url: "https://github.com/matrixplusio/mxid"
    contact_url: "/en/contact/"
    highlights:
      - "OAuth 2.0 / OIDC / SAML / SCIM stack"
      - "SSO + adaptive multi-factor auth"
      - "Workforce lifecycle automation"
      - "Policy-as-code (RBAC / ABAC / ReBAC)"
      - "Passkey / WebAuthn passwordless login"
      - "Audit logs and compliance reporting"
      - "OPA / Cedar policy adapters"
      - "Terraform Provider and CLI"
    editions:
      - name: "Community Edition"
        open: true
        label: "AGPL-3.0"
        description: "Full EIAM core, free and open. Built for SMBs, startups, and teams self-hosting their identity foundation."
      - name: "Enterprise Edition"
        open: false
        label: "Commercial"
        description: "Enterprise scale: HA, compliance reporting, workforce + customer governance, SLA."

roadmap_title: "More to come"
roadmap_subtitle: "More capabilities around security, identity, and digital infrastructure are in progress."
roadmap:
  - tag: "Coming"
    name: "Next generation of capabilities"
    description: "We are evaluating the next batch of standalone products across security operations, data governance, and AI safety. Get in touch if you'd like to influence direction."

cta_title: "Not sure which product fits?"
cta_subtitle: "Tell us your scenario — we'll recommend selection and a deployment plan."
cta_label: "Talk to us"
---
