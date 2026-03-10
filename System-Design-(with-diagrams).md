# SESAP Survey Showcase — System Design Document

> **Version:** 2.0
> **Last Updated:** 2026-02-26
> **Branch:** staging
> **Status:** Active Development

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Interview Analysis Flow](#3-interview-analysis-flow)
4. [Component Architecture](#4-component-architecture)
5. [Data Model](#5-data-model)
6. [Storage Architecture](#6-storage-architecture)
7. [Search & Embedding Pipeline](#7-search--embedding-pipeline)
8. [Deployment Architecture](#8-deployment-architecture)
9. [System Dependencies](#9-system-dependencies)
10. [Security & Authentication](#10-security--authentication)
11. [Error Handling & Resilience](#11-error-handling--resilience)

---

## 1. System Overview

The **SESAP Survey Showcase** is a full-stack platform for ingesting, analyzing, and publicly showcasing interview transcripts from the **EECS Student Experience Story Archive**. The system uses LLM-powered analysis to extract themes, quotes, timelines, and summaries from qualitative interview data, then exposes the results through a searchable public interface with both full-text and semantic search capabilities.

### Design Goals

| Goal | Approach |
|------|----------|
| **Serverless-first** | All services run on Cloudflare Workers — no servers to manage |
| **Decoupled pipeline** | Each stage (ingest → process → index → serve) is an independent worker |
| **Dual search** | Full-text search (Lunr.js) + semantic vector search (in-browser transformers) |
| **Human-in-the-loop** | Admin review/approval step before interviews are published |
| **Monorepo** | Shared types and utilities via pnpm workspaces + Turborepo |

---

## 2. Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        AdminUI["Admin Dashboard<br/>(React + Chakra UI)"]
        ShowcaseUI["Public Showcase<br/>(React + Vite + Chakra UI)"]
    end

    subgraph "Cloudflare Workers"
        Admin["Admin Worker<br/>:8787<br/>(Hono + React SSR)"]
        Processing["Processing Worker<br/>:8788<br/>(Queue Consumer)"]
        Indexing["Indexing Worker<br/>:8789<br/>(Index Builder)"]
        Showcase["Showcase Worker<br/>:8790<br/>(Static + SPA)"]
    end

    subgraph "Cloudflare Infrastructure"
        KV["Cloudflare KV<br/>(Metadata Store)"]
        R2["Cloudflare R2<br/>(Object Storage)"]
        Queue["Cloudflare Queues<br/>(Message Queue)"]
        CFAI["Cloudflare Workers AI<br/>(LLM + Embeddings)"]
    end

    subgraph "Shared Packages"
        Types["@sesap/types<br/>(TypeScript Interfaces)"]
        Shared["@sesap/shared<br/>(Validation, Utilities)"]
    end

    AdminUI -->|HTTPS| Admin
    ShowcaseUI -->|HTTPS| Showcase

    Admin -->|Read/Write| KV
    Admin -->|Read/Write| R2
    Admin -->|Enqueue| Queue
    Admin -->|Trigger Build| Indexing

    Queue -->|Consume| Processing
    Processing -->|LLM Inference| CFAI
    Processing -->|Embeddings| CFAI
    Processing -->|Store Artifacts| R2
    Processing -->|Update Status| KV

    Indexing -->|Read Interviews| R2
    Indexing -->|Write Indices| R2
    Indexing -->|Read/Write Manifest| KV

    Showcase -->|Serve Build Artifacts| R2

    Admin -.->|imports| Types
    Admin -.->|imports| Shared
    Processing -.->|imports| Types
    Processing -.->|imports| Shared
    Indexing -.->|imports| Types
    Indexing -.->|imports| Shared
    Showcase -.->|imports| Types
    Showcase -.->|imports| Shared

    style Admin fill:#4A90D9,color:#fff
    style Processing fill:#D94A4A,color:#fff
    style Indexing fill:#D9A54A,color:#fff
    style Showcase fill:#4AD97A,color:#fff
    style KV fill:#6C5CE7,color:#fff
    style R2 fill:#6C5CE7,color:#fff
    style Queue fill:#6C5CE7,color:#fff
    style CFAI fill:#6C5CE7,color:#fff
```

---

## 3. Interview Analysis Flow

This diagram shows the complete lifecycle of a new interview from upload to public display.

```mermaid
sequenceDiagram
    actor Researcher as Researcher
    participant Admin as Admin Worker
    participant R2 as Cloudflare R2
    participant KV as Cloudflare KV
    participant Queue as CF Queue
    participant Proc as Processing Worker
    participant AI as Cloudflare AI
    actor Reviewer as Reviewer
    participant Idx as Indexing Worker
    participant SC as Showcase Worker
    actor Public as Public User

    Note over Researcher,Public: Phase 1 — Upload & Ingest

    Researcher->>Admin: POST /api/interviews<br/>(transcript + metadata)
    Admin->>R2: Store transcript<br/>(transcripts/{id}.txt)
    Admin->>R2: Verify upload exists
    Admin->>KV: Create InterviewRecord<br/>(status: pending)
    Admin->>KV: Add ID to interviews:list
    Admin->>Queue: Enqueue processing job
    Admin->>KV: Update status → queued
    Admin-->>Researcher: 201 Created

    Note over Researcher,Public: Phase 2 — LLM Processing

    Queue->>Proc: Deliver message
    Proc->>KV: Update status → processing
    Proc->>R2: Fetch transcript
    Proc->>AI: LLM analysis request<br/>(@cf/openai/gpt-oss-120b)
    AI-->>Proc: Structured JSON analysis<br/>(themes, quotes, timeline, summaries)
    Proc->>Proc: Validate response (Zod)
    Proc->>R2: Store analysis<br/>(analysis/{id}.json)

    Proc->>Proc: Extract embeddable chunks
    Proc->>AI: Generate embeddings<br/>(per chunk)
    AI-->>Proc: Vector embeddings
    Proc->>R2: Store embeddings<br/>(embeddings/{id}.json)
    Proc->>KV: Update status → completed<br/>(artifacts.analysis = true<br/>artifacts.embeddings = true)

    Note over Researcher,Public: Phase 3 — Review & Approval

    Reviewer->>Admin: GET /api/interviews
    Admin->>KV: Fetch interview list
    Admin-->>Reviewer: Interview list with statuses

    Reviewer->>Admin: GET /api/interviews/{id}/analysis
    Admin->>R2: Fetch analysis JSON
    Admin-->>Reviewer: Analysis for review

    alt Analysis needs corrections
        Reviewer->>Admin: PUT /api/interviews/{id}/analysis
        Admin->>R2: Update analysis
    end

    alt Approved
        Reviewer->>Admin: POST /api/interviews/{id}/approve
        Admin->>R2: Assemble & store full Interview JSON<br/>(interview_repository/{id}.json)
        Admin->>KV: approval.status → approved
        Admin->>KV: Set build:dirty flag
    else Rejected
        Reviewer->>Admin: POST /api/interviews/{id}/reject
        Admin->>KV: approval.status → rejected
    end

    Note over Researcher,Public: Phase 4 — Index Build

    Reviewer->>Admin: POST /api/build
    Admin->>Idx: Proxy build trigger

    Idx->>R2: Load all approved interviews
    Idx->>R2: Load all embeddings

    Idx->>Idx: Generate category embeddings
    Idx->>Idx: Build vector indices
    Idx->>Idx: Cluster interviews (k-means)
    Idx->>Idx: Build Lunr full-text index
    Idx->>Idx: Build unified search index

    Idx->>R2: Store build/vector-indices.json
    Idx->>R2: Store build/clusters.json
    Idx->>R2: Store build/search-index.json
    Idx->>R2: Store build/interviews.json
    Idx->>R2: Store build/metadata.json
    Idx->>KV: Update build:manifest
    Idx->>KV: Clear build:dirty flag

    Note over Researcher,Public: Phase 5 — Public Search

    Public->>SC: Visit showcase site
    SC-->>Public: Serve SPA (React bundle)
    Public->>R2: Fetch build artifacts<br/>(interviews, search index)

    alt Full-text search
        Public->>Public: Lunr.js query (client-side)
    else Semantic search
        Public->>Public: Load Xenova/bge-small-en-v1.5
        Public->>Public: Generate query embedding
        Public->>Public: Cosine similarity vs index
    end

    Public->>Public: Display ranked results
```

---

## 4. Component Architecture

### 4.1 Monorepo Structure

```mermaid
graph LR
    subgraph "Shared Packages"
        Types["@sesap/types"]
        Shared["@sesap/shared<br/>(Zod, Logger, Errors)"]
    end

    subgraph "Workers"
        A["sesap-admin"]
        P["sesap-processing"]
        I["sesap-indexing"]
        S["sesap-showcase"]
    end

    Types --> Shared
    Types --> A
    Types --> P
    Types --> I
    Types --> S
    Shared --> A
    Shared --> P
    Shared --> I
    Shared --> S
```

```
SESAP-survey-showcase/
├── packages/
│   ├── types/                          # @sesap/types — shared TypeScript interfaces
│   │   └── src/
│   │       ├── interview.ts            # InterviewRecord, Demographics
│   │       ├── analysis.ts             # Analysis, Theme, Quote, Timeline
│   │       ├── embeddings.ts           # EmbeddingVector, CategoryEmbeddings
│   │       ├── admin.ts                # Admin API types
│   │       ├── storage.ts              # R2_PATHS, KV_KEYS constants
│   │       └── api.ts                  # Request/Response types
│   └── shared/                         # @sesap/shared — shared utilities
│       └── src/
│           ├── validation.ts           # Zod schemas for all data structures
│           ├── logger.ts               # Structured logging with context
│           ├── errors.ts               # ValidationError, NotFoundError, ProcessingError
│           ├── vector-math.ts          # Cosine similarity, vector operations
│           └── id.ts                   # nanoid-based ID generation
├── workers/
│   ├── admin/                          # Admin dashboard + API
│   │   ├── src/
│   │   │   ├── routes/                 # Hono route handlers
│   │   │   ├── services/               # interview-service, storage-service, auth-service
│   │   │   └── middleware/             # auth, error-handler
│   │   └── ui/                         # React admin dashboard
│   ├── processing/                     # LLM processing pipeline
│   │   └── src/
│   │       ├── services/               # process-interview, llm-service, embedding-service
│   │       └── prompts/                # LLM prompt templates
│   ├── indexing/                       # Search index builder
│   │   └── src/
│   │       ├── routes/                 # Build trigger endpoints
│   │       └── services/               # aggregator, vector-index, clustering, lunr-index
│   └── showcase/                       # Public search UI
│       ├── src/                        # Worker (static asset server)
│       └── ui/                         # React SPA
│           ├── public
│           │   ├── assets
│           │   │   └── build
│           │   ├── favicon_io
│           │   └── favicon_io_transparent
│           ├── src
│           │   ├── app
│           │   │   ├── about
│           │   │   ├── improvements
│           │   │   ├── insights
│           │   │   ├── interviews
│           │   │   │   └── [interviewId]
│           │   │   ├── search
│           │   │   ├── themes
│           │   │   └── timeline
│           │   ├── components
│           │   │   ├── ui
│           │   │   └── visualizations  # BarChart, BubbleChart, CorrelationHeatMap, Timeline, WordCloud
│           │   └── hooks               # useDataLoader, useFulltextSearch, useSemanticSearch
│           └── tests
├── .github/workflows/
│   ├── ci.yml                          # Lint → Test → Build
│   └── deploy.yml                      # Deploy to staging/production
├── turbo.json                          # Task graph
├── pnpm-workspace.yaml                 # Workspace definitions
└── Makefile                            # Deployment orchestration
```
### 4.2 Worker Responsibilities

| Worker | Port | Role | Key Endpoints |
|--------|------|------|---------------|
| **Admin** | 8787 | Interview CRUD, review workflow, build trigger | `POST /api/interviews`, `POST /api/interviews/:id/approve`, `POST /api/build` |
| **Processing** | 8788 | LLM analysis, embedding generation (queue consumer) | Queue handler, `POST /api/process/:id` (manual retry) |
| **Indexing** | 8789 | Full-text + vector index builder | `POST /api/build`, `GET /api/build/status` |
| **Showcase** | 8790 | Public-facing search UI (SPA server) | `GET /*` (SPA fallback), `GET /assets/*` |

---

## 5. Data Model

### 5.1 Entity Relationship Diagram

```mermaid
erDiagram
    InterviewRecord ||--|| Transcript : "stored in R2"
    InterviewRecord ||--o| Analysis : "generated by LLM"
    InterviewRecord ||--o| Embeddings : "generated from analysis"
    InterviewRecord ||--o| ApprovedInterview : "on approval"

    InterviewRecord {
        string id PK
        string title
        Demographics demographics
        InterviewMetadata metadata
        ProcessingStatus processing
        ApprovalStatus approval
        ArtifactFlags artifacts
        datetime createdAt
        datetime updatedAt
    }

    Transcript {
        string interviewId FK
        string content "raw text"
    }

    Analysis {
        string interviewId FK
        ModelConfig modelConfig
        Summary[] summaries
        TimelinePoint[] timeline
        Theme[] themes
        Quote[] quotes
        AreaForImprovement[] areas
        datetime generatedAt
    }

    Embeddings {
        string interviewId FK
        string model
        int dimension
        EmbeddingVector[] vectors
        datetime generatedAt
    }

    ApprovedInterview {
        string id FK
        string title
        Demographics demographics
        Analysis analysis
        CategoryEmbeddings embeddings
    }

    BuildManifest {
        string buildId PK
        datetime timestamp
        int interviewCount
        int embeddingDimension
        string[] categories
        string[] tags
        ArtifactPaths paths
    }
```

### 5.2 Processing State Machine

```mermaid
stateDiagram-v2
    [*] --> pending: Interview created
    pending --> queued: Enqueued for processing
    queued --> processing: Queue delivers message
    processing --> completed: Analysis + embeddings stored
    processing --> failed: LLM error / validation failure

    failed --> queued: Manual retry

    state "Approval" as approval {
        [*] --> pending_review: Processing completed
        pending_review --> approved: Reviewer approves
        pending_review --> rejected: Reviewer rejects
        approved --> [*]: Published to showcase
        rejected --> [*]: Archived
    }

    completed --> approval
```

---

## 6. Storage Architecture

### 6.1 Cloudflare R2 (Object Storage)

All binary data and large JSON artifacts are stored in R2.

| Path Pattern | Content | Written By | Read By |
|---|---|---|---|
| `transcripts/{id}.txt` | Raw interview transcript | Admin | Processing |
| `analysis/{id}.json` | LLM-generated analysis | Processing | Admin, Indexing |
| `embeddings/{id}.json` | Vector embeddings per chunk | Processing | Indexing |
| `interview_repository/{id}.json` | Full approved interview JSON | Admin | Indexing |
| `build/vector-indices.json` | Category vector indices | Indexing | Showcase |
| `build/clusters.json` | Interview clusters | Indexing | Showcase |
| `build/search-index.json` | Lunr + vector search index | Indexing | Showcase |
| `build/interviews.json` | All approved interviews | Indexing | Showcase |
| `build/metadata.json` | Build manifest | Indexing | Showcase |

### 6.2 Cloudflare KV (Key-Value Metadata)

Fast lookups for interview metadata and system state.

| Key Pattern | Value | Purpose |
|---|---|---|
| `interview:{id}` | `InterviewRecord` JSON | Interview metadata + status |
| `interviews:list` | `string[]` JSON | Ordered list of all interview IDs |
| `build:manifest` | `BuildManifest` JSON | Current build state |
| `build:dirty` | `boolean` | Whether a rebuild is needed |

### 6.3 Cloudflare Queues

| Queue | Producer | Consumer | Payload |
|---|---|---|---|
| `PROCESSING_QUEUE` | Admin Worker | Processing Worker | `{ interviewId: string }` |

---

## 7. Search & Embedding Pipeline

```mermaid
graph TB
    subgraph "Index Build (Server-side)"
        A[Approved Interviews] --> B[Aggregator Service]
        B --> C[Category Embedding Service]
        C --> D[Vector Index Service]
        D --> E[Clustering Service<br/>k-means]
        B --> F[Lunr Index Service]
        F --> G[Search Index Service]
        D --> G
        G --> H["R2: build/search-index.json"]
        E --> I["R2: build/clusters.json"]
    end

    subgraph "Client-side Search (Browser)"
        J[User Query] --> K{Search Mode}

        K -->|Full-text| L[Lunr.js]
        L --> M[Tokenize + Stem + Match]
        M --> N[Ranked Results]

        K -->|Semantic| O["Load Transformer<br/>(Xenova/bge-small-en-v1.5)"]
        O --> P[Generate Query Embedding]
        P --> Q[Cosine Similarity<br/>vs Pre-computed Vectors]
        Q --> N
    end

    H -->|Fetched on page load| L
    H -->|Fetched on page load| Q

    style L fill:#4AD97A,color:#000
    style O fill:#D9A54A,color:#000
```

### 7.1 Embedding Models

| Context | Model | Dimension | Location |
|---------|-------|-----------|----------|
| **Server-side** (Processing Worker) | Cloudflare Workers AI embedding model | Varies | Cloudflare edge |
| **Client-side** (Showcase UI) | `Xenova/bge-small-en-v1.5` | 384 | In-browser via CDN |

### 7.2 Search Categories

Embeddings are generated and indexed per category for targeted search:

- **Summary** — High-level interview summaries
- **Themes** — Extracted themes with frequency and impact
- **Quotes** — Notable quotes with sentiment analysis
- **College Experience** — Academic and campus life passages
- **Tags** — Per-tag embeddings for fine-grained filtering

---

## 8. Deployment Architecture

### 8.1 CI/CD Pipeline

```mermaid
graph LR
    subgraph "Triggers"
        Push["Push to main<br/>or sprint-2"]
        PR["Pull Request<br/>to main"]
    end

    subgraph "CI Pipeline (ci.yml)"
        Lint["Lint + Typecheck<br/>(pnpm lint, pnpm typecheck)"]
        Test["Test<br/>(vitest per package)"]
        Build["Build<br/>(turbo build)"]

        Lint --> Test --> Build
    end

    subgraph "CD Pipeline (deploy.yml)"
        Env{Branch?}
        Staging["Deploy to Staging"]
        Prod["Deploy to Production"]

        Env -->|sprint-2| Staging
        Env -->|main| Prod
    end

    Push --> Lint
    PR --> Lint
    Build --> Env

    style Staging fill:#D9A54A,color:#000
    style Prod fill:#4AD97A,color:#000
```

### 8.2 Deployment Order

Workers must be deployed in dependency order (defined in `Makefile`):

```mermaid
graph LR
    P[Processing Worker] --> A[Admin Worker]
    I[Indexing Worker] --> A
    A --> S[Showcase Worker]

    style P fill:#D94A4A,color:#fff
    style I fill:#D9A54A,color:#fff
    style A fill:#4A90D9,color:#fff
    style S fill:#4AD97A,color:#fff
```

### 8.3 Environment Configuration

Secrets are injected at deploy time via GitHub Actions secrets:

| Secret | Purpose |
|--------|---------|
| `CLOUDFLARE_API_TOKEN` | Wrangler deployment auth |
| `CLOUDFLARE_ACCOUNT_ID` | Target Cloudflare account |
| `KV_NAMESPACE_ID` | KV binding for metadata |
| `KV_PREVIEW_ID` | KV binding for staging |
| `R2_BUCKET_NAME` | R2 bucket for artifact storage |

---

## 9. System Dependencies

### 9.1 System Software and Libraries

#### LLM Analysis Service

| Dependency | Version | Purpose |
|------------|---------|---------|
| Cloudflare Workers AI | — | LLM inference + embedding generation |
| `@cf/openai/gpt-oss-120b` | — | Primary LLM model for qualitative analysis |

> **Note:** The system was originally designed around OpenRouter API and Mistral AI. The current implementation uses Cloudflare Workers AI as the inference provider. The architecture supports swapping models by updating `llm-service.ts`.

#### Front-end

| Dependency | Version | Purpose |
|------------|---------|---------|
| React | 19.0.0 | UI component framework |
| Chakra UI | 3.3.0 | Component library and design system |
| Emotion | 11.14.0 | CSS-in-JS styling engine (Chakra dependency) |
| Vite | 6.0.0 | Build tool and dev server |
| React Router DOM | 7.1.0 | Client-side routing (Admin dashboard) |
| next-themes | 0.4.4 | Dark/light mode support |
| D3.js | — | Data visualization (planned for cluster visualization) |

#### Site Generation & Deployment

| Dependency | Version | Purpose |
|------------|---------|---------|
| Cloudflare Workers | — | Serverless compute for all services |
| Cloudflare Pages | — | Static asset hosting for SPAs |
| GitHub Actions | — | CI/CD pipeline |
| Wrangler | 3.99.0 | Cloudflare CLI for deployment |

#### Embedding and Search

| Dependency | Version | Purpose |
|------------|---------|---------|
| Lunr.js | 2.3.9 | Client-side full-text search indexing |
| Xenova/bge-small-en-v1.5 | — | In-browser transformer for semantic search |
| Cloudflare Workers AI | — | Server-side embedding generation |
| `@sesap/shared` vector-math | — | Cosine similarity, vector operations |

> **Note:** The original design referenced `all-MiniLM-L6-v2` and FAISS. The current implementation uses `Xenova/bge-small-en-v1.5` for client-side embeddings and custom vector math utilities instead of FAISS. Lunr.js remains the full-text search engine.

#### Build Tooling

| Dependency | Version | Purpose |
|------------|---------|---------|
| pnpm | 10.14.0 | Package manager (monorepo workspaces) |
| Turborepo | 2.3.0 | Monorepo build orchestration |
| TypeScript | 5.7.0 | Type safety across all packages |
| ESLint | 9.17.0 | Code linting |
| Prettier | 3.4.0 | Code formatting |
| Vitest | 2.1.0 | Unit testing framework |

#### Validation & Utilities

| Dependency | Version | Purpose |
|------------|---------|---------|
| Zod | 3.24.0 | Runtime schema validation |
| nanoid | 5.0.0 | Unique ID generation |
| Hono | 4.6.0 | Lightweight HTTP framework for Workers |

### 9.2 System Hardware

No special hardware is required. The entire system runs on:

- **Cloudflare Workers** — Serverless edge compute (V8 isolates)
- **Cloudflare R2** — S3-compatible object storage
- **Cloudflare KV** — Globally distributed key-value store
- **Cloudflare Queues** — Durable message queue
- **Cloudflare Workers AI** — GPU-accelerated LLM inference at the edge

Developer workstations only need Node.js 18+ and pnpm.

### 9.3 Data

| Source | Description |
|--------|-------------|
| **EECS Student Experience Story Archive** | Primary dataset — qualitative interview transcripts from EECS students about their academic experiences |

Data enters the system as raw text transcripts uploaded through the Admin dashboard, accompanied by demographic metadata (major, year, background, etc.).

---

## 10. Security & Authentication

```mermaid
graph TB
    subgraph "Public (No Auth)"
        SC[Showcase Worker]
        R2Public["R2: build/* artifacts"]
    end

    subgraph "Protected (Auth Required)"
        Admin[Admin Worker]
        AdminUI[Admin Dashboard]
        AdminAPI["/api/* routes"]
    end

    subgraph "Internal (Service-to-Service)"
        Proc[Processing Worker]
        Idx[Indexing Worker]
        Queue[CF Queue]
    end

    User -->|No auth| SC
    SC -->|Read-only| R2Public

    Reviewer -->|GitHub OAuth<br/>or API Token| AdminUI
    AdminUI --> AdminAPI
    AdminAPI -->|Auth Middleware| Admin

    Admin -->|Enqueue| Queue
    Queue -->|Consume| Proc
    Admin -->|Trigger| Idx

    style SC fill:#4AD97A,color:#000
    style Admin fill:#D94A4A,color:#fff
    style Proc fill:#D9A54A,color:#000
    style Idx fill:#D9A54A,color:#000
```

- **Admin routes** are protected by authentication middleware (GitHub OAuth or API token)
- **Showcase** is fully public — no authentication required
- **Worker-to-worker** communication is internal to Cloudflare's network
- Transcripts and analysis data are only accessible through authenticated Admin endpoints until approved and published

---

## 11. Error Handling & Resilience

### 11.1 Processing Pipeline Resilience

```mermaid
graph TD
    A[Queue Message Received] --> B{Fetch Transcript}
    B -->|Success| C{LLM Analysis}
    B -->|Failure| F[Mark Failed<br/>Store Error]

    C -->|Success| D{Validate Response}
    C -->|Failure| E{Retry Count < 3?}

    D -->|Valid| G[Store Analysis]
    D -->|Invalid| E

    E -->|Yes| H[Exponential Backoff]
    H --> C
    E -->|No| F

    G --> I{Generate Embeddings}
    I -->|Success| J[Store Embeddings<br/>Mark Completed]
    I -->|Failure| F

    style F fill:#D94A4A,color:#fff
    style J fill:#4AD97A,color:#000
```

### 11.2 Error Classes

| Error Class | HTTP Status | Use Case |
|-------------|-------------|----------|
| `ValidationError` | 400 | Invalid input data (Zod schema failure) |
| `NotFoundError` | 404 | Interview or artifact not found |
| `ProcessingError` | 500 | LLM failure, embedding failure, storage failure |

### 11.3 Idempotency Guarantees

- **Upload**: R2 verification step prevents phantom KV records
- **Processing**: Atomic status updates prevent double-processing
- **Build**: Dirty flag ensures only necessary rebuilds
- **Approval**: Status checks prevent re-approving already-approved interviews