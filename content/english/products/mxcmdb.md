---
title: "mxcmdb"
meta_title: "mxcmdb — Open-source IT asset management and operations console — MatrixPlus"
description: "mxcmdb records who owns your servers, VMs, and network devices, and brings SSH keys, batch execution, web terminals, and audit into one console — with no agent on target hosts."
date: 2026-06-07
draft: false
---

## Overview

**mxcmdb** is the MatrixPlus open-source **IT asset management and operations console**. It first answers "whose machine is this, which project does it belong to, and which environment is it in", then lets operations teams do their daily work in the same place, with an audit trail.

Target hosts need **no agent**: collection and operations both run over SSH.

## Key facts

- **AGPL-3.0** open-source license
- **Agentless**: collection and operations over SSH
- **Encrypted secrets**: SSH passwords and cloud account keys stored with AES-GCM
- **Role-based access**: admin / operator / viewer, with adjustable permissions per role
- **Two-factor authentication**: MFA for platform users

## Core capabilities

### 1. Asset inventory

- Asset types: physical servers, VMs, cloud hosts, network devices, cabinets
- Ownership: project, owner, department, business group, environment (dev / test / prod)
- Custom tags
- Manual entry and bulk import (JSON / CSV)
- Scheduled liveness checks that mark hosts online or offline

### 2. Agentless collection

- System and hardware: OS, kernel, CPU, memory, disk, network, serial number
- Runtime: processes, listening ports, running services, Docker version
- History of past collections

### 3. SSH keys and Linux users

- Bulk public-key deployment, revocation, and rotation
- Departure cleanup: remove a leaver's keys in one place
- Remote Linux user management

### 4. Batch execution and file distribution

- Run commands across many hosts at once, with dangerous-command blocking
- Playbooks: chain multiple steps, with common ones built in
- Bulk file distribution

### 5. Web terminal

- Log in to hosts from the browser
- Session recording and playback
- See active sessions and disconnect them when needed

### 6. Approvals, audit, and IPAM

- Operation approvals: submit, review, cancel
- Audit log searchable by module, action, user, and time
- IPAM: subnet management, IP allocation and release

## Deployment options

| Form | Best for |
|------|----------|
| **Docker Compose** | Single-node deployment with PostgreSQL, Redis, API, and web |
| **Private deployment** | Every component runs in your own environment |

## Stack

- **Backend** Go + Gin + GORM
- **Frontend** React + TypeScript + Ant Design Pro
- **Storage** PostgreSQL + Redis

## Where it fits

- Taking stock of who owns servers and network devices
- Managing SSH keys centrally, including departure cleanup
- Daily operations that need an audit trail
- IP address planning and allocation

## Get started

→ Repository: [github.com/imkerbos/mxcmdb](https://github.com/imkerbos/mxcmdb)
→ License: AGPL-3.0
→ Deployment steps are in the repository README

For deployment support, custom integration, or long-term maintenance, [contact us](/en/contact/).
