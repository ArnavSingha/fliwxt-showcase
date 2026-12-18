<div align="center">

# Fliwxt

**Policy-Governed Omnichannel AI Automation & Conversational Commerce Platform**

[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![NestJS](https://img.shields.io/badge/NestJS-Modular_Monolith-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![Next.js](https://img.shields.io/badge/Next.js-App_Router-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-BullMQ_&_Locks-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![AI](https://img.shields.io/badge/AI-Mastra_+_Gemini_RAG-8E75B2)](https://mastra.ai/)

*Private Production Codebase • Public Architecture & Engineering Showcase*

</div>

---

## Why Fliwxt?

Most AI chatbots and social automation tools fail in production for the same reasons: **LLMs directly trigger side-effecting APIs**, **webhook retries send duplicate messages**, **accidental graph cycles flood upstream rate limits**, and **multi-tenant data leaks through prompt injection or missing ownership checks**.

**Fliwxt** was engineered from first principles around a strict separation of concerns:

> **"AI decides. Fliwxt authorizes. Fliwxt executes."**

Fliwxt combines a **deterministic visual flow engine**, **autonomous AI agents with RAG**, **omnichannel messaging** (WhatsApp Cloud API, Instagram DM/Comments/Story Replies, Facebook Messenger), **e-commerce cart recovery**, and a **real-time team inbox**—governed by a policy engine, transactional outbox, and fail-closed multi-tenant security boundaries.

---

## System Architecture

```mermaid
flowchart LR
  subgraph Channels["External Channels & Clients"]
    WA["WhatsApp Cloud API"]
    IG["Instagram DM & Comments"]
    FB["Facebook Messenger"]
    EC["Commerce & Billing Webhooks"]
    UI["Next.js Dashboard & Visual Builder"]
  end

  subgraph Security["Security & Policy Boundary"]
    HMAC["Constant-Time HMAC & Dedup Guard"]
    TENANT["Multi-Tenant Workspace Context Guard"]
    POLICY["Deterministic Policy Engine (ALLOW / REQUIRE_APPROVAL / DENY)"]
  end

  subgraph Core["Fliwxt Runtime Core"]
    ENGINE["Deterministic Flow Execution Engine"]
    COMPILER["AI DSL Compiler & Symbolic Graph Verifier"]
    AGENT["Mastra AI Agents + Gemini + pgvector RAG"]
    QUEUE["Bounded BullMQ Workers & Rate Limiters"]
    OUTBOX["Transactional Outbox & Real-Time Gateway"]
  end

  subgraph Data["Data & State"]
    PG["PostgreSQL + pgvector"]
    RD["Redis (Distributed Locks, Cache, Queues)"]
    OBJ["Object Storage"]
  end

  WA --> HMAC
  IG --> HMAC
  FB --> HMAC
  EC --> HMAC
  UI --> TENANT

  HMAC --> QUEUE
  TENANT --> ENGINE
  TENANT --> COMPILER
  QUEUE --> ENGINE
  ENGINE --> AGENT
  ENGINE --> POLICY
  AGENT --> POLICY
  POLICY --> OUTBOX

  ENGINE --> PG
  AGENT --> PG
  QUEUE --> RD
  OUTBOX --> PG
  OUTBOX --> OBJ
```

---

## How Fliwxt Works

### 1. End-to-End Message & AI Execution Lifecycle

Every inbound customer event moves through a fault-tolerant, idempotent runtime pipeline:

```mermaid
sequenceDiagram
  autonumber
  actor Customer as Customer (WhatsApp / IG / FB)
  participant Ingress as Webhook Ingress & HMAC Guard
  participant Queue as BullMQ + Redis Locks
  participant Engine as Flow Execution Engine
  participant AI as Mastra AI + pgvector RAG
  participant Policy as Deterministic Policy Engine
  participant Outbox as Transactional Outbox & Live Inbox

  Customer->>Ingress: Sends DM, Comment, Quick Reply, or Postback
  Ingress->>Ingress: Verify raw-body HMAC-SHA256 & deduplicate event ID
  Ingress->>Queue: Enqueue bounded job scoped to workspace
  Queue->>Engine: Acquire distributed per-contact lock & resolve active node
  alt Deterministic Flow Node
    Engine->>Engine: Evaluate conditions, delays, A/B splits, or data capture
  else Autonomous AI Agent Node
    Engine->>AI: Load pinned agent version + workspace-scoped pgvector RAG
    AI-->>Engine: Structured decision (RESPOND / ASK / HANDOFF / TOOL)
  end
  Engine->>Policy: Verify tenant workspaceId & evaluate tool risk tier
  alt ALLOW (LOW / MEDIUM Risk)
    Policy-->>Engine: Authorized with idempotency lock
  else REQUIRE_APPROVAL (HIGH Risk)
    Policy-->>Outbox: Queue atomic Human-in-the-Loop approval request
  else DENY (CRITICAL / Cross-Tenant Mismatch)
    Policy-->>Engine: Block execution & write immutable audit event
  end
  Engine->>Outbox: Persist outbound intent (PENDING -> SENDING -> SENT)
  Outbox-->>Customer: Deliver via upstream channel API
  Outbox-->>Outbox: Push real-time update to Team Inbox (WebSocket / SSE)
```

### 2. AI Flow Builder Compilation & Symbolic Verification

Users can describe multi-step automations in plain English; Fliwxt never executes raw LLM output directly:

```mermaid
flowchart LR
  P["Natural Language Prompt"] --> WF["Multi-Step AI Plan-and-Build Workflow"]
  WF --> DSL["Strict Zod-Validated Flow DSL"]
  DSL --> COMP["Deterministic DSL Compiler"]
  COMP --> VER["Symbolic Graph Verifier (3-Color Cycle & Pointer Checks)"]
  VER --> DB["Versioned Multi-Tenant Flow Graph"]
  DB --> CANVAS["Interactive Visual Canvas & Live Runtime"]
```

- **Structured DSL**: Constrains LLM output to a flat, schema-validated intermediate representation.
- **Deterministic Compilation**: Maps intents into channel-compliant nodes, triggers, buttons, delays, and layout coordinates.
- **Symbolic Verification**: Runs $O(V + E)$ 3-color DFS on non-barrier subgraphs to guarantee **zero unconstrained infinite loops**, validates every target/root pointer, and flags unreachable orphan nodes before publication.

---

## Key Engineering Highlights

### Distributed Systems & Reliability
- **Transactional Outbox State Machine**: Outbound channel messages transition deterministically through `PENDING -> SENDING -> SENT / FAILED / UNKNOWN` with idempotency keys and reconciliation for ambiguous network timeouts.
- **Concurrency & Rate-Limit Control**: Per-contact Redis distributed locks prevent race conditions on concurrent inbound DMs; scoped upstream cooldown windows prevent noisy-neighbor throttling across tenants.
- **Bounded Queue Architecture**: All BullMQ workers enforce finite retry backoff and bounded job retention (`removeOnComplete` / `removeOnFail`) to prevent Redis memory exhaustion.
- **Version-Pinned AI Agents**: In-flight conversations remain pinned to the exact agent version snapshot they started on, preventing mid-conversation prompt drift when teams publish updates.

### Security & Multi-Tenant Defense-in-Depth
- **Zero-Trust Tenant Isolation**: Every API request, Server Action, WebSocket room join, vector search query, and AI tool invocation is bound to an authenticated workspace context; cross-tenant tool arguments are deterministically rejected (`DENY`) at the policy layer.
- **Fail-Closed Auth & Webhooks**: Cryptographically verified sessions with zero unverified JWT decode fallbacks, SSR token-refresh isolation, CSPRNG OAuth CSRF `state` verification, and constant-time (`timingSafeEqual`) raw-body HMAC-SHA256 verification on all external webhooks.
- **Injection & Perimeter Hardening**:
  - Single-pass lookup macro templating (eliminating RegExp injection, ReDoS, and second-order macro expansion).
  - Strict `http(s)` URL and ReDoS-safe regex validation across shared contracts.
  - SSRF, redirect-chain, SVG-XSS, and streaming size-cap defenses on media proxies, plus path-traversal guards on storage layers and strict CSS allowlisting on dynamic chart theming.

### Full-Stack Product Capabilities
- **Omnichannel Messaging**: WhatsApp Cloud API (Templates, Interactive Buttons/Lists, Flows, Catalogs, Broadcasts, 24h/7d compliance windows), Instagram (Comment-to-DM, Story Replies, Ice Breakers), and Facebook Messenger.
- **Unified Real-Time Team Inbox**: WebSocket/SSE live timeline, agent collision/presence detection, human handoff state machine (`AUTOMATION -> ASSIGNED`), internal notes, labels, and canned macros.
- **Conversational Commerce & Growth**: E-commerce catalog sync, abandoned-cart recovery with revenue attribution, short-link click analytics, and multi-currency recurring billing with webhook replay protection.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | NestJS, TypeScript (Strict Mode), Express, Socket.IO, Passport JWT, Zod |
| **Frontend** | Next.js (App Router), React, Tailwind CSS, Radix UI, Motion, Recharts, React Query |
| **AI & RAG** | Mastra Core, Vercel AI SDK, Google Gemini, PostgreSQL `pgvector` |
| **Data & Queues** | PostgreSQL, Prisma ORM, Redis, BullMQ |
| **Architecture** | Turborepo Modular Monorepo, Contracts-First Shared Packages, Jest, Playwright, Docker |

---

## Monorepo Architecture Overview

```text
fliwxt/
├── apps/
│   ├── api/         # Modular NestJS runtime (Flow Engine, Policy Engine, AI Agents, Webhooks, Outbox)
│   ├── web/         # Next.js App Router dashboard, visual flow builder & real-time team inbox
│   └── templates/   # Transactional email & notification templates
└── packages/
    ├── contracts/   # Shared Zod schemas, API DTOs, Flow DSL & symbolic graph validator
    ├── prisma/      # Multi-domain relational + pgvector schema & pooled clients
    ├── ui/          # Shared accessible Radix + Tailwind + Motion component library
    ├── config/      # Fail-fast environment & runtime configuration validators
    ├── utils/       # Cryptographic ID generators, validators & formatters
    └── testing/     # Shared test harnesses, factories & configuration presets
```

---

## Availability & Technical Walkthrough

> The source code for **Fliwxt** lives in a private production repository to protect proprietary business logic and customer integrations.
>
> **For recruiters & interviewers:** I am happy to walk through the live application, system architecture, database schema, security hardening patterns, and code in a live technical screen or interview.
