<div align="center">

# 🏬 Enterprise Mall Operations Platform

### Architecture Blueprint — 15-Microservice Production System

*Case study of a real, production-deployed mall management ecosystem*

[![Architecture](https://img.shields.io/badge/Architecture-Microservices-FF6B35?style=for-the-badge)](.)
[![Services](https://img.shields.io/badge/Services-15-58A6FF?style=for-the-badge)](.)
[![Status](https://img.shields.io/badge/Status-Production-3FB950?style=for-the-badge)](.)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge)](./LICENSE)

[Overview](#-overview) • [Architecture](#-system-architecture) • [Services](#-the-15-services) • [Tech Stack](#-tech-stack) • [Hire Me](#-licensing--engagement)

</div>

---

## 💡 Overview

This repository documents the **architecture of a 15-microservice mall operations platform** I designed and built end-to-end for a major UAE shopping mall client. It is in **active production**, serving operations staff, customer-experience teams, tenants, and visitors across multiple touchpoints.

> **Note on privacy:** The code itself lives in private repositories under client confidentiality. This blueprint is the architecture overview — published so engineers, recruiters, and potential clients can see the scale and shape of the work without exposing proprietary code.

---

## 🎯 What It Does

The platform unifies every operational concern of a modern shopping mall into a coherent system:

| Domain | Capabilities |
|---|---|
| 🛡️ **Operations** | Inspections, permits, gate passes, violations, attendance, security command, compliance, cleaning, maintenance |
| 👥 **Customer Experience** | KPI dashboards, payroll / month-hours validation, language context, CX-facing analytics |
| 🏪 **Tenants** | Permit requests, gate passes, shop documents, announcements, operational messaging |
| 📣 **Communication** | Announcements, operational messaging, WhatsApp integration, background notification worker |
| 📊 **Reporting** | Washroom reports, web + PDF templates, configurable report engine |
| 🗺️ **Visitor-Facing** | Digital wayfinding kiosks, complaints & comments form (bilingual AR/EN) |
| ⚙️ **Workflow** | Task engine, role-template engine, RBAC, escalation workers |

---

## 🏛️ System Architecture

```mermaid
graph TB
    subgraph "User Tiers"
        OPS_USER[Operations Staff]
        CX_USER[CX / Management]
        TENANT_USER[Tenants]
        VISITOR[Mall Visitors]
    end

    subgraph "Frontend Portals — React + Vite + PWA"
        OP_PORTAL[Ops Portal]
        CX_PORTAL[CX Portal]
        TENANT_PORTAL[Tenant Portal]
        MAP_KIOSK[Digital Wayfinding Map]
        COMPLAINTS[Complaints Form PWA]
    end

    subgraph "Backend APIs — Node.js"
        CORE[Core API<br/>shared business logic]
        OPS_API[Ops API<br/>operations-specific]
        WORKFLOW[Workflow Engine<br/>tasks + roles + RBAC]
        REPORT[Report System<br/>PDF + templates]
        MC[Mall Connect<br/>integrations]
    end

    subgraph "Background Services"
        NOTIF[Notification Worker]
        WA[WhatsApp Integration]
    end

    subgraph "Build & Style Support"
        TAILWIND[Tailwind Safelist Service]
    end

    subgraph "Infrastructure"
        TRAEFIK[Traefik Reverse Proxy]
        DOCKER[Docker Compose]
        REDIS[(Redis - events + cache)]
        DB[(Database)]
    end

    OPS_USER --> OP_PORTAL --> OPS_API
    CX_USER --> CX_PORTAL --> CORE
    TENANT_USER --> TENANT_PORTAL --> CORE
    VISITOR --> MAP_KIOSK
    VISITOR --> COMPLAINTS --> CORE

    OPS_API --> CORE
    CORE --> WORKFLOW
    CORE --> REPORT
    CORE --> MC
    MC --> WA
    WORKFLOW --> NOTIF
    NOTIF --> REDIS
    CORE --> DB

    TAILWIND -.builds.-> OP_PORTAL & CX_PORTAL & TENANT_PORTAL

    TRAEFIK -.routes.-> OP_PORTAL & CX_PORTAL & TENANT_PORTAL & MAP_KIOSK & COMPLAINTS
    DOCKER -.hosts.-> CORE & OPS_API & NOTIF & REPORT & MC
```

---

## 🧩 The 15 Services

### 🔌 Backend APIs (5)

| Service | Role |
|---|---|
| **core-api** | Shared backend serving CX/OPS data, attendance, permits, gate passes, messaging, announcements, violations, and related operational workflows |
| **ops-api** | OPS-specific API supporting operational messaging, attendance, gate passes, violations, permits, lost & found, announcements |
| **core-api-workflow** | Workflow/task engine — role templates, tenant dashboards, admin workflows, KPI routes, permissions, role inheritance, task escalation workers |
| **report-system** | Operational reporting — washroom report detection, web & PDF templates, report engine, deployment docs |
| **mall-connect** | Cross-system integration layer — operational connection workflows, admin reporting pages, messaging integration points |

### 🖥️ Frontend Portals (5)

| Portal | Audience | Purpose |
|---|---|---|
| **ops-portal** | Operations staff | Cleaning, permits, trading integrity, inspections, compliance, reports, security command, marketing, maintenance, attendance, announcements |
| **cx-portal** | CX / Management | SaaS-style operational views, KPI/manual sync flows, payroll/month-hours validation, language context, CX-facing dashboards |
| **tenant-portal** | Tenants | Permits, requests, gate passes, shop documents, announcements, operational messages, document viewing, tenant-specific runtime |
| **digital-map** | Visitors (kiosk) | Indoor wayfinding for mall kiosks — static frontend, editor, scene/data files, floor images, pathfinding logic |
| **complaints-form** | Visitors | Frontend-only bilingual Arabic/English complaint & feedback PWA form |

### 🔧 Background & Support (3)

| Service | Role |
|---|---|
| **notification-service** | Background worker processing operational notifications via Core API / Redis-backed event flows |
| **whatsapp-integration** | Test harness + integration for WhatsApp location and messaging |
| **portal-tailwind-support** | Tailwind class safelist, package metadata, and styling support artifacts shared by the OPS/Tenant portal build process |

### 🏗️ Infrastructure (2)

| Component | Role |
|---|---|
| **deployment-infra** | Docker Compose files, reverse-proxy routing, deployment topology, non-secret infrastructure descriptors |
| **server-tooling-archive** | One-off scripts, patch snapshots, audit materials, migration SQL, server plans, helper files for recovery & history |

---

## 🛠️ Tech Stack

<div align="center">

#### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

#### Frontend
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

#### Infrastructure
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

#### Integrations
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![REST](https://img.shields.io/badge/REST-API-005571?style=for-the-badge)

</div>

---

## 🎓 Design Principles

The platform was built around these core principles:

### 1. **Clear Service Boundaries**
Frontend portals are kept strictly separate from backend APIs. Each service owns a single, well-defined responsibility.

### 2. **Shared Core, Specialized Edges**
`core-api` holds shared business logic. Service-specific concerns (ops, reporting, workflows) live in dedicated repos to avoid coupling.

### 3. **Workflow Isolation Pattern**
The workflow engine lives in its own snapshot repo (`core-api-workflow`) — designed to be merged into the Core API *intentionally* rather than continuously, preventing accidental scope creep.

### 4. **Production-Grade Hygiene**
- Secrets, production `.env` files, databases, backups, logs, WhatsApp sessions, and dependencies are **never** committed.
- Reverse proxy (Traefik) handles routing & TLS termination at the edge.
- Docker Compose for the entire stack — reproducible on any VPS.

### 5. **Bilingual & Multi-Cultural**
First-class Arabic + English support across visitor-facing surfaces (complaints form, digital map signage).

### 6. **Reference Archive Discipline**
`server-tooling-archive` exists as a deliberate reference repo — not deployable, but containing the one-off scripts, migration SQL, and audit materials that would otherwise be lost.

---

## 📐 Topology

```
                                 ┌─────────────────────┐
                                 │   Traefik Edge      │
                                 │   (TLS + Routing)   │
                                 └──────────┬──────────┘
                                            │
            ┌───────────────────────────────┼──────────────────────────────┐
            │                               │                              │
       ┌────▼─────┐                  ┌──────▼──────┐                ┌─────▼──────┐
       │  Ops     │                  │  CX         │                │  Tenant    │
       │  Portal  │                  │  Portal     │                │  Portal    │
       └────┬─────┘                  └──────┬──────┘                └─────┬──────┘
            │                               │                              │
       ┌────▼─────┐                         │                              │
       │ Ops API  │◄───────────┬────────────┴──────────────────────────────┤
       └────┬─────┘            │                                           │
            │                  ▼                                           │
            │         ┌──────────────┐    ┌──────────────┐    ┌───────────▼───────┐
            └────────►│  Core API    │◄──►│  Workflow    │    │  Mall Connect      │
                      │              │    │  Engine      │    │  (integrations)    │
                      └──────┬───────┘    └──────────────┘    └──────────┬─────────┘
                             │                                            │
                ┌────────────┼────────────┐                  ┌────────────▼─────────┐
                │            │            │                  │  WhatsApp / External  │
           ┌────▼───┐   ┌────▼─────┐  ┌───▼─────┐            └───────────────────────┘
           │ Notif  │   │ Report   │  │ Postgres│
           │ Worker │   │ System   │  │ + Redis │
           └────────┘   └──────────┘  └─────────┘
```

---

## 📦 Repository Strategy

The 15 services live as **separate private repositories** for security, access-control, and clear ownership. This blueprint repo is the **only public surface** describing the architecture.

```
ENTERPRISE PRODUCTION GRID
├── core-api                     (private)
├── ops-api                      (private)
├── core-api-workflow            (private)
├── report-system                (private)
├── mall-connect                 (private)
├── ops-portal                   (private)
├── cx-portal                    (private)
├── tenant-portal                (private)
├── digital-map                  (private)
├── complaints-form              (private)
├── notification-service         (private)
├── whatsapp-integration         (private)
├── portal-tailwind-support      (private)
├── deployment-infra             (private)
└── server-tooling-archive       (private)
```

---

## 💼 Licensing & Engagement

This documentation and the underlying system are **proprietary**. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for terms.

**I'm available for:**

- 🏢 **Architecture & implementation** of similar enterprise systems (malls, real-estate, multi-tenant operations)
- 🔧 **Greenfield builds** — design from data model through to production deployment
- 🎯 **Architecture audits** — review your existing system, identify bottlenecks, design migrations
- 🤝 **Technical advisory** on microservice decomposition and operational tooling

### 📬 Get In Touch

[![Email](https://img.shields.io/badge/Email-moslehmohammad2%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:moslehmohammad2@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mosleh92-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mosleh92)

---

<div align="center">

⭐ *If this blueprint is useful or interesting, give the repo a star — it really helps!*

**Architecture by [Mosleh](https://github.com/Mosleh92)** • Built and shipped to production

</div>
