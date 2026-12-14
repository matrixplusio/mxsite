---
# Rendered by layouts/home.html. E-commerce and training are covered on the About page; the homepage focuses on security and engineering.

hero:
  eyebrow: "Open-source security platform · Engineering services"
  title: "Security and infrastructure<br>you can see, control, and audit"
  content: "MatrixPlus is an internet team with members around the world. Our goal is to build the best security products in open source — spanning workload security, identity, assets, and ticketing — backed by penetration testing, red/blue-team engagements, and engineering services that put security into production."
  primary:
    label: "Talk to us"
    link: "/contact/"
  secondary:
    label: "Explore products"
    link: "/products/"
  badges:
    - "Open-source core"
    - "Private deployment"
    - "China MLPS 2.0 baselines"
  arch:
    label: "MatrixPlus platform"
    nodes:
      - name: "mxcwpp"
        desc: "Detect threats"
        icon: "shield"
      - name: "mxcmdb"
        desc: "Find owners"
        icon: "graph"
      - name: "ticketdesk"
        desc: "Close the loop"
        icon: "ticket"
    identity:
      name: "mxid unified identity"
      desc: "SSO · MFA · SCIM · fine-grained authorization"
    infra: ["Hosts", "Containers", "Kubernetes", "Multi-cloud"]

stats:
  - value: "3000+"
    label: "Hosts running mxcwpp"
  - value: "4"
    label: "Open-source core products"
  - value: "4"
    label: "Business lines"
  - value: "AGPL / MIT"
    label: "Open-source license"

products:
  eyebrow: "Products"
  title: "One open-source suite across the security operations lifecycle"
  subtitle: "Community Edition fully open source, Enterprise Edition for production at scale. Open standards, no lock-in."
  more_label: "Learn more"
  items:
    - name: "mxcwpp"
      tag: "Cloud workload protection · CWPP"
      desc: "Unified protection for hosts, containers, and Kubernetes. eBPF runtime detection with vulnerability, baseline, and compliance scanning in one platform."
      link: "/products/mxcwpp/"
      icon: "shield"
    - name: "mxid"
      tag: "Identity & access management · EIAM"
      desc: "SSO, adaptive MFA, identity lifecycle, and policy-as-code authorization over OAuth / OIDC / SAML / SCIM."
      link: "/products/mxid/"
      icon: "key"
    - name: "mxcmdb"
      tag: "IT assets & operations · CMDB"
      desc: "Ownership records for servers, VMs, and network devices with agentless collection, plus SSH keys, batch execution, web terminals, and audit."
      link: "/products/mxcmdb/"
      icon: "graph"
    - name: "ticketdesk"
      tag: "Ticketing & alert response"
      desc: "Alerts become tickets automatically and flow through visual approvals, so every alert has an owner and an audit trail."
      link: "/products/ticketdesk/"
      icon: "ticket"
    - name: "mxwaf"
      tag: "Web application firewall · WAF"
      badge: "Preview · Open source soon"
      desc: "WAF and ingress gateway in one: inspects and blocks attacks on the same path that routes your traffic. Now in private beta."
      link: "/products/mxwaf/"
      icon: "wall"
  flow:
    title: "How one security alert travels through MatrixPlus"
    steps:
      - title: "Detect"
        desc: "mxcwpp flags anomalous behavior or a critical vulnerability on a workload."
      - title: "Locate"
        desc: "Look up the host's owner, project, and environment in mxcmdb."
      - title: "Respond"
        desc: "ticketdesk opens a ticket, routes it, and tracks approvals."
      - title: "Audit"
        desc: "Every step is authenticated through mxid and fully traceable."

services:
  eyebrow: "Services"
  title: "More than products — an engineering team that can work on-site"
  subtitle: "From one-off penetration tests to long-term security operations and engineering outsourcing."
  more_label: "See services"
  items:
    - title: "Cybersecurity services"
      icon: "radar"
      desc: "From vulnerabilities and offense/defense to long-term security operations for your core business."
      points:
        - "Penetration testing & code audit"
        - "On-site red/blue-team engagements"
        - "MLPS 2.0 compliance consulting"
        - "Security operations & incident response"
      link: "/services/#security"
    - title: "Software engineering & operations"
      icon: "code"
      desc: "Security-grade engineering applied to general business, from custom systems to long-term operations."
      points:
        - "Custom software development"
        - "Data & middle-platform builds"
        - "DevOps / SRE consulting"
        - "Managed cloud operations"
      link: "/services/#engineering"

industries:
  eyebrow: "Industry solutions"
  title: "Built for regulated, high-adversary environments"
  subtitle: "Products and services combined around each industry's compliance needs and threat model."
  items:
    - name: "Financial services"
      title: "A security and compliance foundation"
      desc: "Unified identity, core-system protection, and audit evidence for regulators."
      link: "/solutions/#finance"
      icon: "bank"
    - name: "Government & SOEs"
      title: "Private deployment with compliance built in"
      desc: "Full-stack on-premises delivery, alongside MLPS assessments and national drills."
      link: "/solutions/#gov-soe"
      icon: "landmark"
    - name: "Multinationals"
      title: "Turnkey security for overseas subsidiaries"
      desc: "On-site engineers plus mxcwpp Enterprise fill the local gap, with reports aligned to HQ."
      link: "/solutions/#multinational"
      icon: "globe"
    - name: "Internet / SaaS"
      title: "Cloud-native security plus engineering capacity"
      desc: "Kubernetes-native protection, with flexible engineering and SRE reinforcement."
      link: "/solutions/#internet"
      icon: "cloud"
  more:
    label: "See all industry solutions"
    link: "/solutions/"

why:
  eyebrow: "Why MatrixPlus"
  title: "Verifiable, not just promised"
  items:
    - title: "Open and auditable"
      icon: "open"
      desc: "Core products are open source under AGPL-3.0 or MIT. Code, protocols, and data formats are public — no black boxes."
    - title: "Proven in production"
      icon: "server"
      desc: "mxcwpp runs on 3000+ hosts across multinationals, government, and internet businesses."
    - title: "Private & compliant"
      icon: "lock"
      desc: "Full-stack private deployment with built-in CIS, NIST, and MLPS 2.0 baselines."
    - title: "Talk to the engineers"
      icon: "users"
      desc: "The engineers who build the products also run the pentests and on-site work, with CISP, CISP-PTE, CISSP, and CCSK certifications on the team — nothing lost in translation."

insights:
  title: "Latest updates"
  subtitle: "Security research, engineering practice, and team stories."
  more_label: "Visit Insights"

cta:
  title: "Tell us what you are building"
  content: "Evaluating a CWPP or identity platform, or need a security and engineering team? Share your goals — we typically reply within 1–2 business days."
  primary:
    label: "Contact us"
    link: "/contact/"
  secondary:
    label: "Browse open source"
    link: "/open-source/"
---
