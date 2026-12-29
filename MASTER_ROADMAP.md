# RoadAtlas — Master Project Roadmap

> **RoadAtlas — A Crowdsourced Geospatial Intelligence Platform for Road Condition Monitoring Using Lightweight Computer Vision**

| Field | Details |
| :--- | :--- |
| **Project Name** | RoadAtlas |
| **Repository** | <https://github.com/Ishan-0707/roadatlas> |
| **Team Size** | 6 university engineering students |
| **Timeline** | 8 weeks (indicative, overlapping phases) |
| **Structure** | **Single master roadmap — 8 project-wide phases** |
| **Architecture** | 1 repository · 1 React frontend · 1 shared design system · 1 modular FastAPI backend · 1 PostgreSQL + PostGIS database |
| **MVP Target Window** | **~60–70% of total planned project effort** (Phase 5; planned checkpoint at **66%**) |
| **Document Status** | Draft for team and faculty review (not yet committed or pushed) |
| **Initial Status** | This roadmap defines the planned project scope and milestones. Actual implementation progress must be recorded and verified in Section 18. |

> [!IMPORTANT]
> **How to use this roadmap:** This document is the **single source of truth** for the entire RoadAtlas product across all six team members. The eight phases describe the evolution of the **whole system**, not six separate individual tracks. Individual members may break their assigned module into smaller internal tasks or sub-phases (including when working with AI coding tools), provided every task stays aligned with this roadmap's shared architecture, API contracts, dependencies, milestones, and acceptance criteria.

---

## Table of Contents

1. [Project Vision & Problem Statement](#1-project-vision--problem-statement)
2. [Objectives, Scope & Non-Goals](#2-objectives-scope--non-goals)
3. [Intended Users](#3-intended-users)
4. [Complete End-to-End Workflow](#4-complete-end-to-end-workflow)
5. [System Architecture & Technology Stack](#5-system-architecture--technology-stack)
6. [Suggested Repository, Frontend & Backend Folder Structures](#6-suggested-repository-frontend--backend-folder-structures)
7. [Initial Database Entities & Relationships](#7-initial-database-entities--relationships)
8. [Shared API & Integration Principles](#8-shared-api--integration-principles)
9. [Team Structure & Equal Contribution Model](#9-team-structure--equal-contribution-model)
10. [Eight Project-Wide Development Phases](#10-eight-project-wide-development-phases)
    - [Phase 1 — Project Foundation & Architecture](#phase-1--project-foundation--architecture)
    - [Phase 2 — Shared Infrastructure, Database & Contracts](#phase-2--shared-infrastructure-database--contracts)
    - [Phase 3 — Core Application & Citizen Reporting Workflow](#phase-3--core-application--citizen-reporting-workflow)
    - [Phase 4 — AI Detection & Geospatial Foundation Integration](#phase-4--ai-detection--geospatial-foundation-integration)
    - [Phase 5 — Integrated MVP & Professor Demonstration](#phase-5--integrated-mvp--professor-demonstration)
    - [Phase 6 — Crowd Intelligence, Road Scoring & Advanced Analytics](#phase-6--crowd-intelligence-road-scoring--advanced-analytics)
    - [Phase 7 — System Testing, Security & Optimization](#phase-7--system-testing-security--optimization)
    - [Phase 8 — Deployment, Documentation & Final Delivery](#phase-8--deployment-documentation--final-delivery)
11. [Indicative Eight-Week Schedule](#11-indicative-eight-week-schedule)
12. [GitHub Collaboration & Branching Workflow](#12-github-collaboration--branching-workflow)
13. [Testing Strategy & Quality Assurance](#13-testing-strategy--quality-assurance)
14. [Definition of Done](#14-definition-of-done)
15. [Known Technical Limitations & Honest Boundaries](#15-known-technical-limitations--honest-boundaries)
16. [Risk Register & Mitigation](#16-risk-register--mitigation)
17. [Unresolved Technical Decisions](#17-unresolved-technical-decisions)
18. [Evidence-Based Progress Tracking](#18-evidence-based-progress-tracking)
19. [Integrated MVP Checklist](#19-integrated-mvp-checklist)
20. [Final Project Acceptance Criteria](#20-final-project-acceptance-criteria)
21. [Final Demonstration Workflow](#21-final-demonstration-workflow)

---

## 1. Project Vision & Problem Statement

### Problem Statement

Urban and semi-urban roads degrade continuously due to weather, heavy traffic, poor drainage, and delayed maintenance. Existing reporting channels are often fragmented, text-heavy, difficult to verify, and disconnected from geographic road networks. As a result:

- Citizens struggle to submit clear, accurately located evidence of potholes, cracks, and surface damage.
- Duplicate or low-quality submissions create noise and make manual triage slow.
- Decision-makers lack a centralized, geospatial, and historically tracked view of recurring road-condition patterns.
- Small organizations and municipalities rarely have access to specialized survey vehicles for continuous monitoring.

### Project Vision

**RoadAtlas** aims to provide an accessible, transparent, and technically grounded crowdsourced platform where citizens submit road photographs paired with GPS/location metadata, lightweight computer vision assists in identifying visible surface defects, spatial queries organize reports around map features and road segments, community validation improves report signal quality, and dashboards turn persisted evidence into understandable road-condition summaries.

RoadAtlas is designed as a **decision-support and monitoring aid**—not a replacement for certified civil-engineering road inspections.

---

## 2. Objectives, Scope & Non-Goals

### Core Objectives

1. Enable authenticated citizens to capture or upload road-damage photographs with browser geolocation and/or EXIF metadata (when available) plus manual pin confirmation.
2. Persist all users, reports, media references, predictions, validations, and spatial entities inside one relational and geospatial database (`PostgreSQL + PostGIS`).
3. Evaluate and integrate a **lightweight computer-vision baseline** trained/benchmarked using the RDD2022 dataset (with ONNX Runtime optimization where feasible) to detect visible road damage.
4. Visualize reports, damage clusters, heatmaps, and (subject to dataset availability) associated road segments on an interactive MapLibre GL JS map.
5. Support community validation, potential duplicate candidate detection, and transparent suspicious-report flagging without overclaiming certainty.
6. Document and implement an auditable road-condition scoring methodology and database-backed analytics dashboard (summary stats, severity distribution, historical trends).
7. Enforce strong engineering discipline across six contributors: shared contracts, single Alembic migration chain, automated tests (`Pytest` + `Vitest`), CI pipelines, basic security hardening, and honest documentation of limitations.

### In Scope

- Responsive web application built with React + Vite + TypeScript + Tailwind CSS + shadcn/ui.
- Single modular monolithic FastAPI backend with Pydantic validation and REST APIs under `/api/v1`.
- PostgreSQL + PostGIS persistence with SQLAlchemy ORM and Alembic migrations.
- User registration, login, authorization/roles, user profiles, report lifecycle tracking, and ownership enforcement.
- Image validation, metadata stripping/sanitization (retaining approved location/capture metadata when authorized), and local/object storage abstraction.
- Browser geolocation capture, GPS accuracy display, EXIF GPS extraction when present, and manual map-pin adjustment.
- RDD2022 dataset exploration, lightweight CV model comparison, inference API integration, prediction persistence, and detection overlay UI.
- Interactive MapLibre map, GeoJSON endpoints, spatial radius/bounding-box queries, road-segment association (dependent on selected dataset), markers, and heatmap layer.
- Community confirmation/dispute records, duplicate candidate flagging (multi-signal, not proximity alone), suspicious-report flags, and basic report reliability signals.
- Analytics APIs, KPI summaries, severity distribution charts, historical trends, and road-condition summaries using a documented methodology.
- Docker + Docker Compose local stack, GitHub Actions CI, automated tests, security checks, and deployment/demo documentation.

### Non-Goals (Explicitly Out of Scope)

- **Not** six separate microservices, apps, or per-member backend servers.
- **Not** native iOS/Android mobile apps (responsive web app only).
- **Not** real-time dashcam video streaming or edge-camera fleet integration.
- **Not** calibrated 3D reconstruction or pothole depth estimation from single 2D photographs.
- **Not** automated municipal work-order dispatch, contractor billing, or government ERP integration.
- **Not** guaranteed fraud detection or legal proof of road safety compliance.
- **Not** a replacement for professional structural engineering inspections.
- **Not** heavy GPU-only foundation models incompatible with lightweight inference goals.
- **Not** hardcoded mock dashboards or placeholder AI predictions disguised as live features.

---

## 3. Intended Users

| User Group | Primary Needs | Key RoadAtlas Capabilities |
| :--- | :--- | :--- |
| **Citizens / Commuters** | Quickly report visible road damage from a phone or desktop browser and track progress. | Account management, photo upload/capture, GPS & manual pin confirmation, report history, viewing AI detection output and status updates. |
| **Community Validators** | Verify whether nearby reports are accurate, resolved, duplicates, or questionable. | Browsing nearby reports on the map, confirming/disputing reports, flagging suspicious or potentially duplicate submissions. |
| **Analysts / Municipal or Campus Reviewers** | Understand recurring hotspots, road-segment summaries, and trends over time to prioritize field checks. | Interactive map layers/heatmaps, analytics dashboard, severity distributions, historical trends, reliability-aware review queues. |
| **Moderators / Project Administrators** | Manage flagged content, maintain status integrity, inspect model metadata, and oversee demo data hygiene. | Role-protected status transitions, suspicious-flag review, duplicate-candidate triage, model-version inspection. |
| **Faculty Advisor / Evaluators** | Assess engineering rigor, genuine end-to-end integration, reproducible evaluation, and honest scope limits. | Transparent MVP and final demos, reproducible setup via Docker Compose, automated test reports, ADR documentation, explicit limitations. |

---

## 4. Complete End-to-End Workflow

The diagram below shows how a single citizen report moves through every shared layer and module of RoadAtlas.

```mermaid
flowchart LR
    A["1. Citizen Auth & Reporting UI"] --> B["2. Photo Upload + GPS / EXIF + Pin Confirm"]
    B --> C["3. FastAPI Validation & Storage"]
    C --> D["4. PostGIS Report Persistence"]
    D --> E["5. Lightweight CV Inference (RDD2022)"]
    E --> F["6. Prediction Storage & Status Log"]
    F --> G["7. Road-Segment Spatial Matching"]
    G --> H["8. Crowd Validation & Flag Checks"]
    H --> I["9. MapLibre Visualization & Heatmaps"]
    H --> J["10. Road Scoring & Analytics Dashboard"]
```

### Step-by-Step Narrative

1. **Authenticate:** A citizen signs in (or registers) through the shared React frontend; the FastAPI backend issues and validates credentials and attaches role/ownership context.
2. **Capture & Locate:** The user captures or uploads a road photo. The app validates file type/size, reads browser geolocation (reporting its accuracy in meters), checks for EXIF GPS if present, and asks the user to confirm or adjust the pin on a map before submitting.
3. **Submit & Validate:** A single multipart/structured request hits `/api/v1/reports` (or `/api/v1/reports` + media endpoint—final contract set in Phase 2). FastAPI and Pydantic validate fields, re-check MIME/content signatures, strip unsafe metadata, store the image via the storage adapter, and write the record.
4. **Persist Spatially:** The report is saved in `road_reports` with a PostGIS `Point` (`EPSG:4326`), `gps_accuracy_m`, `location_source`, and initial lifecycle status, plus an audit entry in `report_status_history`.
5. **Run AI Detection:** The backend invokes the `ai_detection` inference module (PyTorch or ONNX Runtime once exported) on the stored image using a versioned model entry from `ai_model_versions`.
6. **Store Predictions & Status Log:** Detected outputs (class, confidence, bounding box, relative area, baseline/experimental flag) are persisted in `ai_predictions`, and processing outcomes are recorded transparently (`pending`, `completed`, or `failed`—never fabricated predictions).
7. **Associate with Road Network:** When a road-network dataset is loaded in `road_segments`, PostGIS spatial queries match the report point to candidate nearby segments within a documented tolerance (storing `NULL` when no valid match exists—never fabricating a match).
8. **Crowd Intelligence Checks:** In Phase 6, the `crowd_intelligence` module compares the new report against nearby/recent reports using multiple signals (location proximity, timestamp window, optional visual similarity) to record *potential* duplicate candidates and rule-based suspicious flags. Other authenticated users can submit confirm/dispute validations.
9. **Visualize on Map:** The `map` feature displays persisted GeoJSON reports, AI summaries, markers, road segments, and heatmaps via MapLibre GL JS.
10. **Score & Summarize Analytics:** Once the scoring methodology is formally documented and approved in Phase 6, `analytics` computes database-backed statistics, severity distributions, historical trends, and road-condition snapshots displayed on the dashboard with clear filters and data-source indicators.

---

## 5. System Architecture & Technology Stack

### Single-System Invariants

Every engineering decision in RoadAtlas must preserve these five invariants:

1. **One central GitHub repository** (`https://github.com/Ishan-0707/roadatlas`).
2. **One shared React frontend** (`frontend/`) deployed as a single web app.
3. **One shared design system** built with Tailwind CSS + shadcn/ui tokens and reusable components.
4. **One central FastAPI application** (`backend/`) organized as a **modular monolith** (internal Python module packages communicating through well-defined service interfaces, not separate HTTP servers).
5. **One PostgreSQL + PostGIS database** with **one linear Alembic migration chain**.

> **Plain-English note on "modular monolith":** All backend features run inside one FastAPI server and share one database, so deployment, authentication, transactions, and testing stay simple for a 6-person, 8-week project. Features are separated into clean folders (`modules/<name>/`) so teammates avoid stepping on each other's code.

### High-Level Architecture Diagram

```mermaid
flowchart TD
    subgraph Client["Single Shared Frontend (React + Vite + TypeScript)"]
        UI["Tailwind CSS + shadcn/ui Design System"]
        FE_MOD["Feature Modules: auth, reports, reporting, detection, map, validation, analytics"]
        MAP["MapLibre GL JS"]
    end

    subgraph API["Single Modular Monolith Backend (Python + FastAPI)"]
        ROUTER["Central /api/v1 Router + Pydantic Schemas + Auth Middleware"]
        M1["auth_users & reports"]
        M2["reporting_media (OpenCV / EXIF)"]
        M3["ai_detection (PyTorch / ONNX Runtime)"]
        M4["geospatial (GeoJSON / Spatial Logic)"]
        M5["crowd_intelligence (Validation / Flags)"]
        M6["analytics (Aggregations / Scoring)"]
        CORE["Shared Core: Config, Logging, Security, Storage Adapter"]
    end

    subgraph Data["Single Data Layer"]
        DB["PostgreSQL + PostGIS (SQLAlchemy + Alembic)"]
        MEDIA["Image Storage (Local Volume or Object Storage — TBD)"]
    end

    subgraph ML["Offline ML Workspace (ml/)"]
        RDD["RDD2022 Dataset Prep & Experiments (NumPy / Pandas / PyTorch)"]
        EXPORT["Model Evaluation & ONNX Export Artifacts"]
    end

    UI --> FE_MOD
    MAP --> FE_MOD
    FE_MOD -- "HTTPS JSON / Multipart + GeoJSON" --> ROUTER
    ROUTER --> M1 & M2 & M3 & M4 & M5 & M6
    M1 & M2 & M3 & M4 & M5 & M6 --> CORE
    M1 & M2 & M3 & M4 & M5 & M6 --> DB
    M2 --> MEDIA
    M3 --> MEDIA
    RDD --> EXPORT
    EXPORT -. "Versioned model weights + metadata" .-> M3
```

### Technology Stack

| Layer | Technology | Plain-English Purpose | Status |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | React + Vite + TypeScript | Fast, type-safe single-page web application shared by all six members. | Approved |
| **UI & Design System** | Tailwind CSS + shadcn/ui | Consistent styling, accessible reusable components, single design language. | Approved |
| **Mapping** | MapLibre GL JS | Open-source WebGL interactive maps, GeoJSON layers, markers, and heatmaps. | Approved |
| **Backend Framework** | Python + FastAPI | High-productivity modular monolithic REST API with auto-generated OpenAPI docs. | Approved |
| **API Validation** | Pydantic | Strict request/response schema validation and consistent error messages. | Approved |
| **Database** | PostgreSQL + PostGIS | Relational database with native geospatial columns (`Point`, `LineString`) and spatial indexes. | Approved |
| **ORM** | SQLAlchemy | Python data-access layer mapping database tables to typed models/queries. | Approved |
| **Migrations** | Alembic | Version-controlled, reviewable database schema changes in one linear chain. | Approved |
| **AI / ML** | PyTorch | Training, experimentation, and baseline inference for road-damage detection. | Approved |
| **Computer Vision** | OpenCV | Image validation, resizing, preprocessing, and basic visual utility operations. | Approved |
| **Model Strategy** | Lightweight CNN, YOLO-family detector, or evaluated alternative | Selected after benchmarking accuracy, latency, size, and CPU feasibility on RDD2022. | **To Evaluate** |
| **Inference Optimization** | ONNX Runtime (where feasible) | Lighter, faster CPU/cross-platform inference compared with full training runtime. | **Conditional / To Evaluate** |
| **Data Processing** | NumPy & Pandas | Dataset inspection, cleaning, metrics summarization, and experiment analysis. | Approved |
| **Testing** | Pytest + Vitest | Automated backend/API/DB/AI tests (`Pytest`) and frontend unit/component tests (`Vitest`). | Approved |
| **Containerization** | Docker + Docker Compose | Reproducible local development stack (PostgreSQL/PostGIS, backend, frontend). | Approved |
| **Version Control & CI** | Git + GitHub + GitHub Actions | Collaboration, PR review, automated lint/test/build checks on pull requests. | Approved |
| **Image Storage** | Local volume (dev) vs object storage (demo/prod) | Store uploaded road photos safely outside DB rows. | **To Evaluate** |
| **Hosting Provider** | TBD (see [Section 17](#17-unresolved-technical-decisions)) | Live demo/deployment target for final presentation. | **To Evaluate** |

### Modular Monolith Boundary Rules

- Modules live inside `backend/app/modules/<module_name>/` with clean internal files (`router.py`, `schemas.py`, `service.py`, `repository.py`, `models.py`).
- Cross-module reads/writes go through the owning module's `service.py` (or agreed shared query interfaces), avoiding hidden coupling across internal tables.
- All FastAPI route handlers are registered inside **one** central router (`backend/app/api/v1/router.py`).
- All SQLAlchemy table models are imported into **one** central metadata registry (`backend/app/db/base.py`) so Alembic sees the complete schema.
- Offline ML training scripts and large RDD2022 data files live under `ml/` (with raw datasets excluded via `.gitignore`) so the production backend stays lightweight and fast to build.

---

## 6. Suggested Repository, Frontend & Backend Folder Structures

The layout below is a **recommended baseline** to be finalized and committed during Phase 1.

```text
roadatlas/
├── MASTER_ROADMAP.md                # Single master roadmap (this file)
├── README.md                        # Project overview & setup guide (created/updated in Phase 1 & 8)
├── .gitignore                       # Exclude .env, datasets, weights, uploads, node_modules, venv
├── .env.example                     # Safe template of required environment variables (no secrets)
├── docker-compose.yml               # Orchestrates postgis, backend, frontend
├── .github/
│   └── workflows/                   # GitHub Actions CI (lint, test, build, migration checks)
├── docs/
│   ├── architecture/                # System diagrams & module notes
│   ├── adr/                         # Architecture Decision Records (model, score, dataset, hosting)
│   ├── api/                         # Contract notes / exported OpenAPI snapshot
│   └── methodology/                 # Severity & road-condition scoring documentation
├── ml/                              # Offline CV workspace (excluded from backend runtime image)
│   ├── data/                        # Gitignored raw/processed RDD2022 data + README for download
│   ├── experiments/                 # Experiment configs, logs, benchmark tables
│   ├── training/                    # Preprocessing, training, evaluation scripts
│   ├── export/                      # ONNX export & parity verification scripts
│   └── artifacts/                   # Versioned model metadata (weights gitignored or LFS/release)
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── routes/                  # Central route definitions & auth guards
│       ├── pages/                   # Route-level pages composing feature modules
│       ├── components/
│       │   ├── ui/                  # Shared shadcn/ui primitives
│       │   └── layout/              # Shared AppShell, navbar, sidebar, alerts, footer
│       ├── features/
│       │   ├── auth/                # Ishan: identity, auth, profile
│       │   ├── reports/             # Ishan: report lifecycle, detail, status history
│       │   ├── reporting/           # Abhijeet: upload/capture, GPS hook, accuracy, pin confirm
│       │   ├── detection/           # Ayushi: prediction cards, bbox overlay, model badge
│       │   ├── map/                 # Ansh: MapLibre map, layers, GeoJSON, heatmap, segments
│       │   ├── validation/          # Astha: confirm/dispute UI, duplicate/flag cues
│       │   └── analytics/           # Vinayak: dashboard KPIs, charts, trends, filters
│       ├── lib/                     # API client, error parser, geo utils, formatters
│       ├── types/                   # Shared TS types aligned with FastAPI OpenAPI schema
│       └── test/                    # Vitest setup and shared test utilities
└── backend/
    ├── pyproject.toml               # Dependencies, pytest/ruff/mypy configuration
    ├── Dockerfile
    ├── alembic.ini
    ├── alembic/
    │   └── versions/                # Single linear migration chain
    ├── tests/
    │   ├── conftest.py              # Shared DB/PostGIS & API test fixtures
    │   ├── unit/                    # Pure service & utility tests
    │   ├── integration/             # API + DB + PostGIS + AI baseline tests
    │   └── security/                # AuthZ, ownership, upload validation tests
    └── app/
        ├── main.py                  # Single FastAPI entrypoint
        ├── core/                    # Config, security, logging, exception handlers, storage adapter
        ├── db/                      # Engine, session, base metadata, spatial helpers
        ├── shared/                  # Common Pydantic schemas, pagination, status enums
        ├── api/
        │   └── v1/
        │       └── router.py        # Central router aggregating module routers
        └── modules/
            ├── auth_users/          # Ishan: identity, auth, RBAC, profiles
            ├── reports/             # Ishan: report lifecycle, history, ownership, persistence
            ├── reporting_media/     # Abhijeet: upload validation, OpenCV, EXIF/GPS parsing
            ├── ai_detection/        # Ayushi: model loader, inference service, prediction storage
            ├── geospatial/          # Ansh: PostGIS queries, GeoJSON, road matching, heatmaps
            ├── crowd_intelligence/  # Astha: validations, duplicates, suspicious flags, reliability
            └── analytics/           # Vinayak: aggregations, severity stats, trends, road scoring
```

---

## 7. Initial Database Entities & Relationships

All entities reside in **one PostgreSQL + PostGIS database**. Exact column types, constraints, and enum values will be finalized in Phase 2 via reviewed SQLAlchemy models and Alembic migrations.

```mermaid
erDiagram
    USERS ||--o{ ROAD_REPORTS : "submits"
    USERS ||--o{ REPORT_STATUS_HISTORY : "changes"
    USERS ||--o{ REPORT_VALIDATIONS : "casts"
    USERS ||--o{ SUSPICIOUS_FLAGS : "reports or resolves"
    ROAD_SEGMENTS ||--o{ ROAD_REPORTS : "associates"
    ROAD_SEGMENTS ||--o{ ROAD_CONDITION_SNAPSHOTS : "summarizes"
    ROAD_REPORTS ||--o{ REPORT_IMAGES : "contains"
    ROAD_REPORTS ||--o{ REPORT_STATUS_HISTORY : "tracks"
    ROAD_REPORTS ||--o{ AI_PREDICTIONS : "receives"
    REPORT_IMAGES ||--o{ AI_PREDICTIONS : "analyzed by"
    AI_MODEL_VERSIONS ||--o{ AI_PREDICTIONS : "produces"
    ROAD_REPORTS ||--o{ REPORT_VALIDATIONS : "validated by"
    ROAD_REPORTS ||--o{ DUPLICATE_CANDIDATES : "candidate A or B"
    ROAD_REPORTS ||--o{ SUSPICIOUS_FLAGS : "flagged by"
```

### Initial Entity Summary

| Entity | Primary Owner | Key Purpose & Planned Fields | Spatial / Special Notes |
| :--- | :--- | :--- | :--- |
| `users` | Ishan | Account identity, email, password hash, display name, role (e.g., citizen/admin), active flag, timestamps. | Unique indexed email; never return password hashes in API schemas. |
| `road_reports` | Ishan (spatial fields co-owned with Abhijeet & Ansh) | Core citizen submission: `reporter_id`, `road_segment_id` (nullable FK), title/description, `location`, `gps_accuracy_m`, `location_source` (browser GPS / EXIF / manual pin), `exif_present`, `status`, timestamps. | `location geometry(Point, 4326)` with **GiST index**; `location` nullable only if policy allows pending location, otherwise required via confirmed pin. |
| `report_images` | Abhijeet | Uploaded media metadata: `report_id`, storage key/path, original sanitized filename, MIME type, byte size, width/height, `sha256_hash`, optional perceptual hash (for Phase 6), capture timestamp, EXIF GPS summary flag. | Actual binary bytes stored outside PostgreSQL via storage adapter. |
| `report_status_history` | Ishan | Append-only audit log of report lifecycle changes (`report_id`, `from_status`, `to_status`, `changed_by`, `reason`, `created_at`). | Supports report history timeline and accountability. |
| `ai_model_versions` | Ayushi | Registry of evaluated models: `model_key`, architecture family, dataset tag (e.g., RDD2022 variant), runtime (`pytorch` / `onnx`), metric summary JSON, `is_baseline`, `is_active`, `created_at`. | Makes predictions reproducible and distinguishes baseline vs experimental models. |
| `ai_predictions` | Ayushi | Persisted detection outputs: `report_id`, `image_id`, `model_version_id`, `damage_class`, `confidence` (`0..1`), bounding box coords, relative image area, inference latency ms, `is_experimental`, `created_at`. | Stores model output *separately* from human-verified reliability/severity. |
| `road_segments` | Ansh | Reference road-network geometry: `external_ref_id`, `name`, `road_class`, `geom`, `source_dataset`, `ingested_at`. | `geom geometry(LineString, 4326)` (or `MultiLineString`) with **GiST index**; dataset source TBD. |
| `road_condition_snapshots` | Vinayak (geometry co-owned with Ansh) | Aggregated historical summary per segment or area: `road_segment_id` (nullable for grid/area rollups), `formula_version`, `score`, `report_count`, `severity_breakdown` JSON, `window_start`, `window_end`, `computed_at`. | Requires documented methodology ADR before Phase 6 population. |
| `report_validations` | Astha | Community votes/checks: `report_id`, `validator_id`, `verdict` (e.g., confirm / dispute / appears_resolved), optional note, `created_at`. | Unique constraint `(report_id, validator_id)` to prevent duplicate votes from one user. |
| `duplicate_candidates` | Astha (spatial helper with Ansh) | Links two potentially duplicate reports: `report_a_id`, `report_b_id`, `distance_m`, `time_diff_s`, `visual_similarity` (nullable), `status` (pending / confirmed_duplicate / not_duplicate), `reviewed_by`, `created_at`. | Enforce canonical ordering (`report_a_id < report_b_id`) and prevent self-pairs. |
| `suspicious_flags` | Astha | Rule-based or user-reported integrity flags: `report_id`, `reason_code`, `details`, `source` (system / user), `created_by` (nullable), `status`, `resolved_by` (nullable), `created_at`. | Audit trail; flagging does **not** silently delete citizen reports. |

### Migration Governance

- **One** Alembic environment in `backend/alembic/`.
- Only reviewed PRs may add migrations; migrations must include working `upgrade()` (and `downgrade()` where safe).
- If two PRs branch from the same migration revision, the second PR **must** rebase and regenerate its revision ID or merge carefully under central migration review to prevent multiple Alembic heads.
- CI checks `alembic upgrade head` against a clean PostgreSQL + PostGIS instance and verifies no conflicting heads.

---

## 8. Shared API & Integration Principles

1. **Base Path & Versioning:** All endpoints live under `/api/v1/...` (plus lightweight `/health/live` and `/health/ready` health checks).
2. **Contract-First Collaboration:** Before coding a cross-module feature, involved members agree on request/response Pydantic schemas and update `docs/api/` (and regenerate TypeScript types from FastAPI's OpenAPI `/openapi.json` whenever possible).
3. **Standard Error Envelope:** Return consistent JSON errors (e.g., `{ "error": { "code", "message", "details", "request_id" } }`) using accurate HTTP status codes (`400`, `401`, `403`, `404`, `409`, `413`, `415`, `422`, `429`, `500`). Never expose raw stack traces or database internals.
4. **Pagination & Filtering:** List endpoints support bounded pagination (`limit`, `offset` or cursor) with safe defaults and explicit total/meta fields where needed.
5. **Geospatial Format:** Coordinate pairs follow **GeoJSON standard `[longitude, latitude]`** in WGS 84 (`EPSG:4326`). Map endpoints return valid GeoJSON `FeatureCollection` objects. *(Explicit convention note to prevent classic lat/lon swap bugs!)*
6. **Authentication & Ownership:** Protected routes enforce authenticated identity and server-side authorization/ownership checks (UI hiding buttons is never sufficient).
7. **Transparent Metadata Fields:** Prediction responses include `model_version`, `is_baseline` / `is_experimental`, and `confidence`. Location responses include `location_source` and `gps_accuracy_m`. Analytics responses include `formula_version` (when scored), `data_scope` (e.g., `persisted` vs `seeded_demo` if demo records exist), and time range.
8. **Upload & Inference Boundary:** Validate image MIME type, magic bytes, file size, and decodability with OpenCV/image libraries before saving or running inference. Handle inference failures gracefully so a failed model pass leaves the report persisted with an explicit `pending`/`failed` detection status rather than silently dropping the citizen's report or returning fake predictions.
9. **Backward Compatibility Within Active Phases:** Changes that break existing frontend callers or another member's module require advance notice in the team channel and coordinated PR updates.
10. **Honest Empty States:** When data is absent (e.g., no road segments loaded, no predictions yet, insufficient reports for a trend), APIs return empty arrays / explicit `null` or `insufficient_data` statuses—never fabricated filler values.

### Indicative Endpoint Groups (Finalized in Phase 2)

| Prefix | Owning Module | Typical Responsibilities |
| :--- | :--- | :--- |
| `/api/v1/auth/*`, `/api/v1/users/*` | `auth_users` (Ishan) | Registration, login, session/auth flows, access control, profile, user roles |
| `/api/v1/reports/*` | `reports` (Ishan) + `reporting_media` (Abhijeet) | Create report + media upload, list/filter/detail, lifecycle status updates (authorized), deletion policy, status history |
| `/api/v1/detections/*` (or `/reports/{id}/detections`) | `ai_detection` (Ayushi) | Trigger/retrieve predictions, model-version metadata, evaluation summary |
| `/api/v1/geo/*` | `geospatial` (Ansh) | GeoJSON reports within bbox/radius, heatmap point data, road-segment lookup/matching |
| `/api/v1/reports/{id}/validations`, `/api/v1/intelligence/*` | `crowd_intelligence` (Astha) | Cast/update validation vote, list duplicate candidates, flag suspicious reports, review queue |
| `/api/v1/analytics/*` | `analytics` (Vinayak) | Overview KPIs, severity distribution, time-series trends, road-segment condition summaries |

---

## 9. Team Structure & Equal Contribution Model

### Primary Module Assignments

| Member | Primary Module | Core Scope | Planned Share |
| :--- | :--- | :--- | :---: |
| **Vinayak** | Road Intelligence Dashboard & Analytics | Dashboard, statistics, charts, severity distribution, historical trends, analytics APIs, and database aggregation. | ~16.7% |
| **Ishan** | Core Platform Engineering & Report Lifecycle | Identity and authentication, access control, core application APIs, report lifecycle, data persistence, and user-facing report interfaces. | ~16.7% |
| **Ayushi** | AI Damage Detection & Analysis | RDD2022 dataset preparation, computer-vision experiments, lightweight model evaluation, inference APIs, prediction storage, and detection-result UI. | ~16.7% |
| **Ansh** | Geospatial Mapping & Road Networks | MapLibre integration, interactive maps, PostGIS spatial queries, road-segment association, GeoJSON, markers, and heatmaps. | ~16.7% |
| **Astha** | Crowd Intelligence & Validation | Community validation, potential duplicate detection, suspicious-report flags, validation records, and report reliability. | ~16.7% |
| **Abhijeet** | Citizen Reporting & GPS | Image capture/upload, browser geolocation, location confirmation, GPS accuracy, media processing, and citizen reporting interface. | ~16.7% |

### Equal Contribution Expectations

Every member's primary assignment is a **full-stack vertical ownership**, not a frontend-only or backend-only silo. All six members must contribute across:

- **Frontend:** Components, views, forms, loading/empty/error states inside the shared React + Tailwind + shadcn/ui app.
- **Backend:** FastAPI routers, Pydantic schemas, service/business logic, input validation, and error handling inside their module package.
- **Database:** Queries, aggregations, spatial/relational logic, and participating in Alembic migration review.
- **Testing:** `Pytest` and `Vitest` tests covering happy paths, invalid inputs, and key edge cases in their module.
- **Integration & Code Review:** Reviewing peers' PRs, testing cross-module flows, and resolving integration bugs.
- **Documentation:** Module README/API notes, methodology records, screenshots, and final demo preparation.

**Progress & fairness measurement:** Contributions are evaluated through **completed, tested, and integrated capabilities** (working UI + API + DB + tests + reviewed PR), **not** lines of code, file count, or raw commit counts. Shared foundation duties (CI, Docker Compose, design-system upkeep, migration reviews, demo scripts) are distributed across the team so no single member carries all integration work.

### Working with AI Coding Tools

Members may use AI coding tools to break their assigned module into smaller internal tasks or sub-phases. When doing so:

1. Never generate a separate app, backend server, database, or duplicate component library.
2. Feed AI tools the shared API contract, folder layout, and existing module conventions before generating code.
3. Verify, understand, and test every AI-assisted change—unverified code cannot be merged.
4. Keep changes scoped to the PR's stated capability; do not let AI tools refactor shared core files uncoordinated.

---

## 10. Eight Project-Wide Development Phases

All eight phases track the progression of the **entire RoadAtlas product**. Phases intentionally overlap across the eight-week schedule (see [Section 11](#11-indicative-eight-week-schedule)).

| Phase | Name | Planned Effort | Cumulative Effort | Primary Focus |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Project Foundation & Architecture | 8% | 8% | Alignment, repo setup, architecture, design system & initial contracts |
| **2** | Shared Infrastructure, Database & Contracts | 12% | 20% | Docker/PostGIS, SQLAlchemy/Alembic, auth base, schemas, testing & CI |
| **3** | Core Application & Citizen Reporting Workflow | 16% | 36% | Auth, report lifecycle, upload, GPS/EXIF, confirmation & persistence |
| **4** | AI Detection & Geospatial Foundation Integration | 18% | 54% | RDD2022 baseline, inference API, prediction DB, MapLibre & PostGIS queries |
| **5** | **Integrated MVP & Professor Demonstration** | **12%** | **66%** | **End-to-end working prototype (MVP target window: 60–70% effort)** |
| **6** | Crowd Intelligence, Road Scoring & Advanced Analytics | 14% | 80% | Validation, duplicates, flags, scoring methodology, heatmaps & trends |
| **7** | System Testing, Security & Optimization | 11% | 91% | E2E/security/perf testing, edge cases, AI/ONNX tuning & bug fixing |
| **8** | Deployment, Documentation & Final Delivery | 9% | 100% | Hosting/demo config, docs, screenshots, final presentation & handoff |
| | **Total** | **100%** | **100%** | |

---

### Phase 1 — Project Foundation & Architecture

**Planned Effort:** 8% (Cumulative: 8%)

- **Objective:** Establish a single unified repository, agreed technical architecture, shared design-system foundation, module boundaries, and draft API/data contracts so all six members can develop cleanly without creating divergent stacks.
- **Project-Wide Tasks:**
  - Initialize Git branching strategy (`main`, `develop`, six feature branches), `.gitignore`, `.env.example`, and PR template / review rules.
  - Scaffold the single React + Vite + TypeScript + Tailwind CSS + shadcn/ui frontend shell and shared layout primitives (navigation, cards, alerts, empty/error states).
  - Scaffold the single modular FastAPI backend skeleton (`app/main.py`, `core/`, `db/`, `api/v1/router.py`, and empty module packages).
  - Draft Architecture Decision Record (ADR) stubs for open choices (CV model family, severity methodology, road-condition score, road-network dataset, hosting provider, image storage).
  - Draft initial OpenAPI contract outline and ER diagram reviewed by all six members.
  - Agree on design tokens, typography, color/severity palette conventions (accessible contrast), and naming rules (`[lon, lat]` GeoJSON order, snake_case backend / camelCase or consistent JSON contract).
- **Relevant Member Involvement:**
  - **Ishan:** Lead repo setup, `main`/`develop` protection rules, central application architecture and shared backend foundation, and initial identity/report API contracts.
  - **Vinayak:** Draft analytics KPI/chart requirements, dashboard wireframe, shared frontend layout/theme tokens with the team.
  - **Ayushi:** Set up `ml/` folder structure, document RDD2022 download/licensing instructions, draft detection schema and evaluation metrics plan.
  - **Ansh:** Draft geospatial GeoJSON contract (`[lon, lat]`), investigate candidate road-network datasets, outline MapLibre base layout and PostGIS needs.
  - **Astha:** Draft validation/duplicate/flag domain rules, status enums, and ethical/honesty guardrails (flagging vs deletion).
  - **Abhijeet:** Draft citizen reporting flow wireframe, GPS/EXIF capture & fallback UX rules, upload constraints (allowed formats, max size).
- **Dependencies:** Team alignment on this `MASTER_ROADMAP.md` and repository access for all six members on GitHub.
- **Deliverables:**
  - Working skeleton repo with `frontend/`, `backend/`, `ml/`, and `docs/` folders.
  - Running "hello world" React shell and FastAPI `/health/live` endpoint.
  - Draft API contract outline, initial ER diagram, ADR templates, and PR checklist.
  - `.gitignore` verified to exclude datasets, model weights, uploads, and `.env` files.
- **Acceptance / Exit Criteria:**
  - Every member has cloned the repo, run the frontend and backend skeletons locally, and created their assigned feature branch from `develop`.
  - All six members sign off on module boundaries, folder layout, and GeoJSON/API naming conventions.
  - Zero duplicate apps, servers, or unapproved dependencies exist.
- **Testing Expectations:** Smoke-verify frontend dev server builds (`vite build`) and backend imports/starts cleanly with `/health/live` returning `200 OK`.
- **Risks / Considerations:**
  - Skipping contract alignment causes incompatible payloads and merge conflicts in Phases 3–4.
  - Prematurely locking the CV model or road-condition formula before inspecting RDD2022/data limits creates rework.

---

### Phase 2 — Shared Infrastructure, Database & Contracts

**Planned Effort:** 12% (Cumulative: 20%)

- **Objective:** Build the shared technical backbone—containerized PostgreSQL + PostGIS, SQLAlchemy models, Alembic migrations, authentication foundation, Pydantic schemas, common utilities, testing harnesses, and CI—so feature work in Phases 3–4 runs on real persistence from day one.
- **Project-Wide Tasks:**
  - Configure `docker-compose.yml` running `postgis/postgis` (pinned version), `backend`, and `frontend` with health checks and local volumes.
  - Set up SQLAlchemy engine/session management, `base.py` metadata registry, spatial helpers (`GeoAlchemy2` or verified PostGIS wrapper), and Alembic environment.
  - Create initial reviewed Alembic migrations for core entities (`users`, `road_reports`, `report_images`, `report_status_history`, `ai_model_versions`, `ai_predictions`, `road_segments`, `report_validations`, `duplicate_candidates`, `suspicious_flags`; `road_condition_snapshots` schema stub if ready or added cleanly in Phase 6).
  - Implement shared auth/security primitives (password hashing, token/session issuing & verification—transport choice finalized in ADR), role guard dependencies, error envelope, structured logging, and storage adapter interface.
  - Finalize core `/api/v1` Pydantic request/response schemas and TypeScript shared types (`frontend/src/types/`).
  - Set up `Pytest` (with transactional/isolated PostGIS test DB fixtures), `Vitest` (with React Testing Library setup), linting/formatting tools, and GitHub Actions CI workflow running lint, tests, frontend build, and Alembic single-head check.
  - Prepare a **clearly labeled** optional dev seed script (flagged as `seeded_demo`, never mixed silently with real user data).
- **Relevant Member Involvement:**
  - **Ishan:** Lead identity/access-control foundations, core `users`/`road_reports`/`report_status_history` data models, report persistence, base exception handling, and migration integrity.
  - **Abhijeet:** Define `report_images` model, storage adapter interface, file-type/size config, and upload-validation helper utilities.
  - **Ayushi:** Define `ai_model_versions`/`ai_predictions` models and schemas, verify `ml/` Python environment for PyTorch/OpenCV/NumPy/Pandas.
  - **Ansh:** Verify PostGIS extension enablement, spatial column types (`EPSG:4326`), GiST indexes, `road_segments` model, and GeoJSON Pydantic schemas.
  - **Astha:** Define `report_validations`, `duplicate_candidates`, `suspicious_flags` models, unique/check constraints, and domain validation helpers.
  - **Vinayak:** Define shared analytics query/response schemas, CI workflow setup or dashboard route shell + API client error-handling utilities.
- **Dependencies:** Phase 1 repo skeleton, approved folder layout, and draft contracts.
- **Deliverables:**
  - `docker-compose.yml` bringing up PostGIS + backend + frontend cleanly from scratch.
  - Clean linear Alembic migration chain verified via `alembic upgrade head` on an empty DB.
  - Working `/health/live` and `/health/ready` (checking DB connectivity + PostGIS).
  - Shared `Pytest` + `Vitest` harnesses and initial passing GitHub Actions CI pipeline.
  - Shared API client and TypeScript types in `frontend/src/lib/` and `frontend/src/types/`.
- **Acceptance / Exit Criteria:**
  - A fresh clone with `.env` copied from `.env.example` boots all services and runs migrations with zero manual DB patching.
  - CI passes on PRs into `develop` (lint + backend tests + frontend tests + build + single Alembic head).
  - Shared auth dependencies, error envelope, and storage adapter have documented interfaces.
- **Testing Expectations:**
  - `Pytest`: DB connection & PostGIS version test, migration upgrade smoke test, schema validation unit tests, auth hashing/token unit tests.
  - `Vitest`: Shared layout rendering test, API client error-parsing unit test.
- **Risks / Considerations:**
  - Docker/PostGIS setup differences across Windows/macOS/Linux laptops—mitigate by pinning image tags, documenting WSL2/Docker Desktop setup, and committing `.gitattributes` LF line endings.
  - Divergent Alembic migration heads if members generate migrations independently—enforce central migration review.

---

### Phase 3 — Core Application & Citizen Reporting Workflow

**Planned Effort:** 16% (Cumulative: 36%)

- **Objective:** Deliver the complete citizen-facing core workflow backed by real PostgreSQL + PostGIS persistence: authentication, user profiles, image upload with media validation, GPS/EXIF capture with manual pin confirmation, report creation, retrieval, lifecycle history, and ownership enforcement.
- **Project-Wide Tasks:**
  - Build register/login/logout/profile endpoints and shared frontend auth screens, protected routes, and session persistence.
  - Implement image capture/upload UI (camera input on mobile browsers + file picker on desktop), client-side preview/validation, and backend validation (MIME check, magic-byte check, max size, OpenCV decode sanity check, safe filename generation, metadata sanitization).
  - Implement browser geolocation capture displaying reported accuracy (meters), graceful handling of denied/unavailable/timeout states, EXIF GPS extraction when present, and mandatory **user location confirmation / manual map-pin adjustment** step before submission (no silent unverified coordinates).
  - Persist reports + image records + initial `report_status_history` atomically in PostgreSQL + PostGIS.
  - Implement report list, filter, detail, lifecycle transition, history timeline, and owner-scoped edit/delete rules with strict server-side authorization checks.
  - Render clear UI states across all flows (loading, empty, permission denied, upload rejected, offline/API error).
- **Relevant Member Involvement:**
  - **Ishan:** Complete secure application workflows (auth/profile APIs & UI), report lifecycle management, ownership enforcement, status history, and report list/detail interfaces.
  - **Abhijeet:** Complete reporting wizard UI, image capture/upload, browser geolocation hook, GPS accuracy indicator, EXIF GPS extraction & fallback handling, media preprocessing/storage integration.
  - **Ansh:** Provide a lightweight reusable pin-picker map component (initial MapLibre setup) so Abhijeet's location-confirmation step uses the shared mapping stack—not a throwaway picker!
  - **Ayushi:** Begin offline RDD2022 dataset inspection, preprocessing scripts, class-distribution EDA, and baseline model selection benchmarks (in `ml/`, overlapping into Phase 4).
  - **Astha:** Build shared report-status/validation contract hooks and review privacy/abuse-prevention rules (basic upload rate considerations, report deletion/audit policy).
  - **Vinayak:** Connect basic report-count/status summary shell endpoints to real `road_reports` rows (no hardcoded stats!) and verify query indexing for later aggregations.
- **Dependencies:** Phase 2 Docker/PostGIS, Alembic schema, auth primitives, storage adapter, and API client.
- **Deliverables:**
  - Working end-to-end citizen submission flow saving real photos and PostGIS `Point` locations into PostgreSQL.
  - Auth + profile + report history + detail views with real server-side ownership enforcement.
  - Reusable MapLibre pin-confirmation widget handling manual coordinates when GPS/EXIF is absent or coarse.
  - Early RDD2022 EDA summary note inside `ml/experiments/` (documented data splits & class counts).
- **Acceptance / Exit Criteria:**
  - A newly registered user can log in, upload a valid road photo, confirm/adjust a pin (with or without GPS/EXIF), submit, reload the browser, and retrieve the persisted report and image.
  - Non-owners receive `403 Forbidden` when attempting unauthorized edits/deletions or protected actions.
  - Invalid/corrupted/oversized files are rejected cleanly with accurate `4xx` errors and do not leave orphan database rows or files.
  - Zero mock/hardcoded report records are displayed in production/default views.
- **Testing Expectations:**
  - `Pytest`: Auth flow, ownership `403` tests, multipart upload happy/rejection tests (fake extension, oversized, corrupt image), EXIF-present and EXIF-absent parsing tests, atomic rollback on failure, report pagination/history tests.
  - `Vitest`: Login/register form validation, reporting form states (GPS denied, low accuracy warning, missing photo), report detail rendering.
- **Risks / Considerations:**
  - Browser geolocation requires HTTPS or `localhost`—test over `localhost` locally and verify HTTPS for deployed demos.
  - Photos from messaging apps or screenshots routinely strip EXIF GPS; manual pin confirmation must always work smoothly.

---

### Phase 4 — AI Detection & Geospatial Foundation Integration

**Planned Effort:** 18% (Cumulative: 54%)

- **Objective:** Integrate the first evaluated lightweight computer-vision baseline into the live FastAPI backend with persisted predictions, and deliver the interactive MapLibre + PostGIS geospatial foundation displaying real persisted reports and initial road-network matching (where data is available).
- **Project-Wide Tasks:**
  - **AI Pipeline:** Complete RDD2022 preprocessing and train/evaluate at least one reproducible lightweight baseline (comparing candidate architectures such as lightweight CNN vs YOLO-family detector or alternative on validation metrics, model size, and CPU inference latency). Record honest metrics (precision, recall, mAP/F1 as applicable, failure modes, dataset caveats). Export ONNX artifact if feasible and benchmark parity.
  - **Inference Integration:** Wrap model loading and inference inside `backend/app/modules/ai_detection/` with version metadata stored in `ai_model_versions`, clean failure handling (no crash or fake prediction if weights missing or image fails), and prediction persistence in `ai_predictions`.
  - **Detection UI:** Render bounding boxes/labels (when detector outputs boxes), confidence score, model version, and explicit **baseline/experimental** indicator inside the report detail page—never presenting AI confidence as ground-truth reliability.
  - **Geospatial Foundation:** Complete `/api/v1/geo/*` endpoints using PostGIS (`ST_MakeEnvelope` / bbox, `ST_DWithin` radius, GeoJSON `FeatureCollection`), load chosen candidate road-network dataset extract if ready (or document pending dataset decision cleanly), and implement nearest-segment matching with configurable tolerance (leaving `road_segment_id = NULL` when unmatchable).
  - **Interactive Map:** Build shared MapLibre GL JS explorer page with persisted report markers, interactive popups linking to report details, filters (status/date/damage class), clustering if needed, and clear basemap attribution.
  - **Analytics Baseline:** Wire basic persisted DB aggregation endpoints (total reports, status counts, class counts from real `ai_predictions`, reports-over-time baseline) into the dashboard page.
- **Relevant Member Involvement:**
  - **Ayushi:** Lead RDD2022 baseline experiments, metrics table, inference service wrapper, `ai_model_versions`/`ai_predictions` persistence, and detection-result UI overlay.
  - **Ansh:** Lead MapLibre explorer UI, PostGIS spatial queries, GeoJSON APIs, markers/popups, spatial indexes verification, and road-segment dataset ingestion/matching prototype.
  - **Vinayak:** Wire basic live dashboard KPIs and charts strictly from persisted DB rows (`road_reports`, `ai_predictions`)—clearly displaying `0` or empty states when no data exists.
  - **Abhijeet:** Ensure uploaded image preprocessing matches model input expectations cleanly (dimensions, RGB conversion, orientation fix for EXIF rotation) and connect submission confirmation flow to detection status.
  - **Ishan:** Integrate detection status & geospatial summary fields into report detail/list endpoints without breaking existing Phase 3 contracts.
  - **Astha:** Consume spatial proximity queries and AI prediction metadata interfaces to prototype read-only validation/duplicate query logic (full crowd-intelligence workflows land in Phase 6).
- **Dependencies:** Phase 3 persisted reports, valid image storage, and Pin-picker MapLibre foundation.
- **Deliverables:**
  - Documented baseline CV evaluation report (`ml/experiments/`) with reproducible commands, dataset split info, and known failure cases.
  - Working `ai_detection` inference endpoint/hook storing real predictions linked to `ai_model_versions`.
  - Working interactive MapLibre explorer displaying real PostgreSQL/PostGIS reports via GeoJSON.
  - Live basic analytics dashboard view backed by SQL aggregations.
- **Acceptance / Exit Criteria:**
  - Submitting a new road image triggers (or allows triggering) real model inference and persists an `ai_predictions` row (with honest `failed`/`pending` fallback if inference fails—zero fabricated boxes).
  - Newly submitted reports appear on the MapLibre map at the confirmed `[lon, lat]` after query refresh, passing bbox/radius PostGIS queries.
  - Basic dashboard numbers match live SQL counts from the database exactly.
  - Model evaluation report honestly states whether the model is a baseline, its known false positives/negatives, and whether ONNX conversion passed or remains pending.
- **Testing Expectations:**
  - `Pytest`: Inference wrapper smoke test (valid image, corrupt image, missing-weights graceful failure), PostGIS bbox/radius spatial query tests with known coordinates (including anti-swap lon/lat assertions), GeoJSON schema test, road-segment matching tolerance test, SQL aggregation accuracy test.
  - `Vitest`: Detection overlay rendering (with prediction, empty, baseline badge, failed state), map filter controls, basic analytics chart empty/populated states.
- **Risks / Considerations:**
  - **Model training time / hardware limits:** Start with a smaller well-documented RDD2022 subset for the baseline pipeline, then scale carefully; never block integration waiting for an idealized model.
  - **Dataset coverage mismatch:** RDD2022 road scenes come from specific countries/lighting/camera angles—document generalization limits for local roads.
  - **Note:** Completing Phase 4 puts the team at **~54% planned effort**—it provides the building blocks for the MVP, **not** an automatically finished MVP.

---

### Phase 5 — Integrated MVP & Professor Demonstration

**Planned Effort:** 12% (Cumulative: **66%**) — **🎯 Primary MVP Milestone**

> [!IMPORTANT]
> **MVP Positioning Rule:** The first integrated MVP is targeted at **~60–70% of total planned project effort** (planned Phase 5 completion at **66%**, spanning Week 5 into mid-Week 6). Phase 5 does **not** add major new subsystems; its sole purpose is integrating, stabilizing, verifying, and demonstrating **one coherent end-to-end working product** from Phases 1–4.

- **Objective:** Deliver one stable, cohesive, database-backed working prototype demonstrating the complete citizen-to-map-to-AI-to-analytics loop and present it honestly to the faculty advisor / professor for midpoint validation and feedback.
- **Project-Wide Tasks:**
  - Stabilize cross-module integration inside one unified navigation shell (Auth → Submit Report → AI Detection → Report Detail → Interactive Map → Basic Dashboard).
  - Run end-to-end dry runs using real newly submitted photos (plus a clearly separated, labeled optional `seeded_demo` batch *only* if needed to show map density, clearly tagged in both DB/UI and verbally disclosed during demo).
  - Polish UX seams: consistent loading skeletons, error messages, empty states, clear distinction between **working**, **baseline/experimental**, and **planned (Phase 6)** features.
  - Fix high-severity integration bugs (auth expiry, upload failures, `[lon, lat]` mismatches, image orientation bugs, slow cold-start model loading, aggregation discrepancies).
  - Record an MVP freeze tag (e.g., `mvp-v0.1`) on `develop` (or release candidate) and document known issues, professor feedback, and Phase 6 adjustments.
- **Relevant Member Involvement (Integration Swarm — All 6 Equal):**
  - **Ishan:** Lead demo flow stability across auth, session handling, report lifecycle, and ownership enforcement; verify clean fresh-DB boot.
  - **Abhijeet:** Verify live camera/upload capture, GPS/EXIF handling, manual pin confirmation, and mobile-responsive viewport testing for demo.
  - **Ayushi:** Ensure reliable live baseline inference during demo, verify predictions match displayed UI & `ai_model_versions`, prepare concise honest baseline metrics slide/note.
  - **Ansh:** Verify live MapLibre rendering, report pin refresh after submission, popup accuracy, bbox queries, and basemap loading fallback (e.g., offline tile risk).
  - **Vinayak:** Verify every KPI/chart on the basic dashboard reconciles 1:1 with database rows after submitting a fresh report live during the demo.
  - **Astha:** Lead end-to-end QA rehearsal, verify data-honesty audit (no mock data masquerading as real!), document Phase 6 readiness checklist, and capture professor feedback.
- **Dependencies:** Working deliverables from Phases 1–4 merged into `develop` with passing CI.
- **Deliverables:**
  - Tagged, runnable integrated MVP build via `docker compose up --build`.
  - MVP Demo Script & Data Transparency Sheet (listing working features, baseline/experimental items, any seeded demo records, and pending Phase 6 features).
  - Recorded professor feedback log & prioritized Phase 6 action items.
- **Explicit MVP Scope (Must Demonstrate):**
  1. Working shared React frontend with unified navigation and design system.
  2. Basic user authentication (register/login/logout + protected routes).
  3. Citizen road-photo submission (real image file).
  4. GPS/location metadata capture when available (plus manual pin confirmation fallback).
  5. Actual PostgreSQL + PostGIS database persistence (survives page reload & server restart).
  6. Report retrieval (list + detail views with real stored image & metadata).
  7. Integrated AI inference or a clearly identified evaluated baseline (persisted in `ai_predictions` with model version and honest label).
  8. Reports displayed on an interactive MapLibre map using live GeoJSON queries.
  9. Basic analytics derived directly from persisted database records.
  10. One coherent frontend → backend → database → frontend workflow with zero hidden mocks.
- **Data Integrity & Transparency Policy:**
  - **Forbidden:** Mock JSON arrays, hardcoded dashboard numbers, or hardcoded/random bounding boxes presented as real system output.
  - **Required Labeling:** Clearly distinguish in both the UI and demo commentary:
    - **Working feature:** Persisted, live, tested end-to-end.
    - **Evaluated baseline / experimental feature:** Real model execution with documented accuracy/generalization caveats.
    - **Seeded demo data (optional):** Only if used to illustrate map density; tagged explicitly (`is_seeded = true` or dedicated badge/note) and separated from live test submissions during KPI walkthroughs.
    - **Planned feature:** Shown on roadmap only—not simulated as complete.
- **Professor Demonstration Sequence (Indicative 10–12 Minutes):**
  1. **Context (1 min):** Present project problem, modular monolith architecture, and honest scope (monitoring aid, not certified inspection).
  2. **Clean Start & Auth (1 min):** Open the live shared frontend; register or sign in as a citizen user.
  3. **Live Submission (2–3 min):** Upload a fresh road photograph; show GPS accuracy / EXIF status (or explicitly demonstrate manual pin confirmation if indoors/absent); submit the report.
  4. **Persistence & Retrieval (1 min):** Reload the page and open the report detail view; confirm the image, confirmed coordinates, `location_source`, and initial status persisted from PostgreSQL + PostGIS.
  5. **AI Detection Walkthrough (2 min):** Show the live prediction stored in `ai_predictions`, bounding box/label, confidence score, model version, and explain baseline status + why confidence ≠ reliability.
  6. **Interactive Map Check (1–2 min):** Navigate to the MapLibre map; locate the newly created report via live GeoJSON query and open its popup linking back to detail.
  7. **Basic Analytics Reconciliation (1 min):** Open the dashboard; confirm live persisted counts incremented cleanly from the just-submitted report (separating seeded demo rows if any).
  8. **Limitations, Roadmap & Q&A (2 min):** Summarize honest limitations, RDD2022 metrics, and Phase 6–8 plan (crowd validation, duplicates, documented scoring, security, deployment); capture feedback.
- **Acceptance / Exit Criteria:**
  - Every item in the 10-point MVP Scope above works live end-to-end without manual DB edits or hardcoded fallbacks.
  - Submitting one new report live updates report list, detail view, AI prediction record, interactive map, and basic analytics counts accurately.
  - Full-stack rehearsal completed by the team before the professor session.
  - All Phase 5 checklist items in [Section 19](#19-integrated-mvp-checklist) are verified with evidence.
- **Testing Expectations:**
  - Full manual scripted E2E rehearsal across fresh browser session + clean DB boot.
  - Automated `Pytest` + `Vitest` suite green in CI covering Phases 2–4 capabilities; regression tests added for every integration bug fixed in Phase 5.
- **Risks / Considerations:**
  - Unstable campus Wi-Fi or external map-tile throttling during live demo—rehearse backup hotspot/connectivity and verify graceful tile-error handling.
  - Indoors browser GPS is often inaccurate or unavailable—rehearse the manual pin confirmation flow honestly instead of faking coordinates.
  - Cold-start AI inference latency—warm up/cache model loader cleanly in FastAPI startup or measure and disclose expected processing latency.

---

### Phase 6 — Crowd Intelligence, Road Scoring & Advanced Analytics

**Planned Effort:** 14% (Cumulative: 80%)

- **Objective:** Build RoadAtlas's intelligence differentiators on top of the validated MVP: community validation, multi-signal potential duplicate detection, suspicious-report handling, a **documented** road-condition scoring methodology, advanced heatmaps, road-segment summaries, and historical analytics trends.
- **Project-Wide Tasks:**
  - Incorporate priority feedback gathered during the Phase 5 professor demonstration.
  - Implement community validation APIs & UI (`confirm`, `dispute`, `appears_resolved` or approved final enum), enforcing one active vote per user per report and preventing self-validation abuse if policy specifies.
  - Implement **multi-signal potential duplicate detection** (combining geographic proximity `ST_DWithin`, time window, and optional visual hash/embedding similarity if validated). Output is stored as *candidate* pairs (`duplicate_candidates`) requiring human/admin review—never auto-deleted purely on proximity.
  - Implement rule-based **suspicious-report flags** (e.g., extreme upload rate, repeated exact file hash, implausible coordinate jumps, or community dispute spikes) and a moderator review queue UI. Clearly distinguish *AI confidence* from *report reliability*.
  - Author and approve a **Methodology ADR** (`docs/methodology/`) documenting severity representation, reliability factors, and road-condition score formula (inputs, weights, time decay, minimum sample threshold, `insufficient_data` rule, version tag). Only *after* documenting it, implement computation in `analytics` and persist `road_condition_snapshots`.
  - Complete MapLibre **heatmap layer**, severity/class/status/time-range filters, and road-segment overlay/detail popups (showing matched report count and condition status when `road_segments` are loaded).
  - Expand the dashboard with severity distribution charts, historical trends, top recurring segments/hotspots, filter synchronization, and data-methodology explainer tooltip/drawer.
  - Improve AI detection workflow where justified by Phase 5 feedback (e.g., model comparison round 2, ONNX Runtime benchmarking/export, threshold tuning documented in `ml/experiments/`).
- **Relevant Member Involvement:**
  - **Astha:** Lead `report_validations`, `duplicate_candidates`, `suspicious_flags` APIs, multi-signal heuristics, reliability indicator, and validation/moderation UI.
  - **Vinayak:** Lead documented road-condition scoring implementation, `road_condition_snapshots`, severity distribution charts, historical trends, CSV/summary export (optional), and methodology transparency UI.
  - **Ansh:** Lead MapLibre heatmap layer, road-segment choropleth/styling (when dataset loaded), spatial clustering/hotspot queries, and segment-summary popup integration.
  - **Ayushi:** Evaluate ONNX Runtime optimization or second lightweight model iteration, expose optional image-similarity helper (e.g., perceptual hash/feature check) for duplicate detection with Astha, refine severity-input metrics honestly (no depth claims!).
  - **Ishan:** Add moderator/admin review authorization rules, report resolution lifecycle transitions triggered by verified workflow, and audit-history display of validations/flags.
  - **Abhijeet:** Add optional perceptual/SHA-256 duplicate warning hint at upload time (without silently blocking legitimate nearby reports), refine EXIF/accuracy quality cues feeding Astha's reliability view.
- **Dependencies:** Accepted Phase 5 MVP, professor feedback, and team-approved Severity & Road-Condition Scoring Methodology ADR.
- **Deliverables:**
  - Working community validation, duplicate-candidate review, and suspicious-flag APIs + UI.
  - Published methodology document (`docs/methodology/`) defining scoring formula version, inputs, and caveats.
  - Working heatmap layer, road-segment summaries (if dataset loaded), historical trend charts, and severity distributions computed purely from PostgreSQL + PostGIS.
  - Updated CV evaluation report comparing baseline vs improved/ONNX candidate (if evaluated).
- **Acceptance / Exit Criteria:**
  - Duplicate detection creates reviewable *candidates* rather than blindly merging/deleting reports solely by distance.
  - Every displayed road-condition score exposes its `formula_version`, sample count, and returns `insufficient_data` below the documented minimum threshold.
  - AI confidence and report reliability appear as separate, clearly labeled metrics.
  - Community validations respect unique user-report constraints and authorization rules.
  - All charts and heatmap layers update accurately when filters (date, status, class, bounds) change.
- **Testing Expectations:**
  - `Pytest`: Duplicate-vote prevention (`409`/upsert rule), multi-signal duplicate candidate ordering (`a < b`, no self-pair), suspicious flag creation & moderator resolution RBAC, scoring formula unit tests (edge cases: 0 reports, stale reports, disputed reports, `insufficient_data`), heatmap/segment SQL query tests.
  - `Vitest`: Validation buttons & state updates, duplicate/flag review queue states, dashboard filter interactions, methodology disclaimer rendering.
- **Risks / Considerations:**
  - **Subjective scoring formula:** Unexplained numbers undermine academic credibility—document weights/assumptions transparently and label them as configurable heuristic weights, not civil-engineering standards.
  - **False duplicate matches:** Nearby potholes on opposite lanes or repeated failures on one road must remain distinguishable.
  - **Scope creep:** Prioritize core validation, honest scoring, heatmaps, and trends before optional bells and whistles (e.g., fancy exports or complex ML ensembles).

---

### Phase 7 — System Testing, Security & Optimization

**Planned Effort:** 11% (Cumulative: 91%)

- **Objective:** Harden, verify, and optimize the integrated system across functionality, security, authorization, upload safety, AI/GIS edge cases, accessibility, and performance—resolving defects systematically before final delivery.
- **Project-Wide Tasks:**
  - **End-to-End Testing:** Execute full multi-role test scenarios (citizen, validator, admin/moderator) from registration through submission, AI inference, map viewing, validation, duplicate flagging, scoring, and analytics.
  - **Security & Hardening Audit:**
    - Verify password hashing, token expiration/revocation rules, CORS allow-lists, secure cookie/header configuration, and zero committed secrets (secret scan in CI/repo history check).
    - Verify server-side authorization & ownership checks on every state-changing and private endpoint (IDOR checks, role escalation checks).
    - Stress-test upload validation (spoofed MIME/extensions, oversized payloads, decompression bombs, corrupted headers, path traversal filenames, EXIF stripping verification).
    - Add basic rate limiting / request-size limits on auth and upload endpoints where appropriate.
  - **AI & GIS Edge Cases:** Test blurry/dark/non-road images, zero-detection images, portrait/EXIF-rotated photos, missing model artifact fallback, `[lon, lat]` boundary values, invalid coordinates (`lat > 90`), null GPS / missing road-segment matches, overlapping road segments, and high-report-count map bbox queries.
  - **Performance Checks:** Measure API latency (p50/p95 locally), database query plans (`EXPLAIN ANALYZE` for GiST spatial and analytics indexes), AI inference time (PyTorch vs ONNX if exported), and frontend bundle size/map pan smoothness with realistic test loads (clearly kept in test scripts, never presented as live citizen traffic).
  - **Bug Fixing & UX Polish:** Triage defects by severity (P0/P1 blockers resolved before Phase 8 freeze), verify responsive layouts (mobile + laptop), keyboard navigation, color contrast, and clear error feedback.
- **Relevant Member Involvement (All 6 Execute Cross-Module QA):**
  - **Ishan:** Lead auth/RBAC/IDOR security tests, API error-handling audit, migration clean-build check, and P0/P1 triage coordination.
  - **Abhijeet:** Lead malicious/corrupt image upload tests, EXIF sanitization tests, GPS boundary/timeout tests, and mobile viewport polish.
  - **Ayushi:** Lead AI edge-case tests (blank/blurry/non-road/zero-detection images), model-load resilience, latency benchmarking (PyTorch vs ONNX Runtime if used), and final evaluation table verification.
  - **Ansh:** Lead PostGIS query-plan review, coordinate-validation tests, overlapping/unmatched road-segment tests, and MapLibre rendering performance checks.
  - **Astha:** Lead abuse/validation edge cases (spam votes, self-disputes, false-positive duplicate checks, moderator workflow tests) and cross-module manual QA test-case sign-off.
  - **Vinayak:** Lead analytics reconciliation tests against SQL ground truth, query-plan optimization for aggregations/snapshots, frontend bundle/render performance checks, and chart accessibility audit.
- **Dependencies:** Feature completion of Phase 6 capabilities (feature freeze recommended upon entering late Phase 7).
- **Deliverables:**
  - Passing `Pytest` + `Vitest` suites with documented coverage summary (focused on critical paths and edge cases, not vanity percentages).
  - Security & edge-case verification checklist report (`docs/`).
  - Measured benchmark notes (API latency, inference latency/size, spatial query timings) with exact hardware/environment context recorded.
  - Zero open P0/P1 defects; known P2/P3 limitations transparently logged.
- **Acceptance / Exit Criteria:**
  - Automated CI suite passes cleanly on `develop` and release candidate.
  - Every security check (authZ, ownership, upload validation, no secrets, safe error messages, CORS) passes verification.
  - AI and GIS edge cases fail gracefully with explicit messages/statuses and never corrupt database state.
  - Performance measurements are reproducible on documented hardware—no unverified claims.
- **Testing Expectations:** Full automated regression suite (`unit`, `integration`, `security` in `Pytest`; component/hook tests in `Vitest`) + executed cross-role manual E2E checklist.
- **Risks / Considerations:**
  - Late feature additions during Phase 7 introduce regressions—enforce a strict feature freeze and bug-fix-only PR discipline.
  - Over-optimizing premature bottlenecks wastes time—profile first, fix measurable issues (missing indexes, N+1 queries, unresized images, redundant re-renders).

---

### Phase 8 — Deployment, Documentation & Final Delivery

**Planned Effort:** 9% (Cumulative: 100%)

- **Objective:** Deliver a reproducible, documented, deployed (or demo-ready) final RoadAtlas release complete with accurate technical documentation, real screenshots, evaluation evidence, final presentation deck, and rehearsed multi-member demonstration.
- **Project-Wide Tasks:**
  - Finalize hosting provider decision (see [Section 17](#17-unresolved-technical-decisions)) and configure environment-specific settings (HTTPS for geolocation, production secrets via platform env vars, persistent DB/media configuration, safe CORS origins, backup/reset procedure for demo data).
  - Maintain full local reproducibility via `docker compose up --build` as both an academic artifact and live-demo backup.
  - Update `README.md` with accurate setup instructions, environment variables, architecture overview, tech stack, links to `MASTER_ROADMAP.md`, test commands, and known limitations.
  - Finalize `docs/`: Architecture summary, API guide/OpenAPI snapshot, ER diagram, ADRs (final decisions), CV evaluation report, severity & road-condition scoring methodology, security checklist, and test summary.
  - Capture **real** screenshots of the working deployed/local application (no mockups disguised as screenshots), labeling any seeded demo dataset explicitly.
  - Assemble final presentation slides and project report; run a timed full-team dress rehearsal of the [Final Demonstration Workflow](#21-final-demonstration-workflow).
  - Tag the final release (e.g., `v1.0.0`) on `main` via reviewed PR from `develop`.
- **Relevant Member Involvement:**
  - **Ishan:** Lead release PR (`develop` → `main`), deployment env/secrets hygiene, `README.md` setup verification, and auth/report demo segment.
  - **Abhijeet:** Verify live HTTPS geolocation/upload on deployed demo URL, document media-handling pipeline, capture reporting screenshots, and present reporting segment.
  - **Ayushi:** Finalize reproducible CV evaluation report, model card (RDD2022 scope, metrics, failure modes, ONNX status), and present AI detection segment.
  - **Ansh:** Verify production map tiles/attribution, PostGIS spatial seeding/dataset documentation, map/heatmap screenshots, and present geospatial segment.
  - **Astha:** Finalize limitations/ethics/reliability documentation, test-case & QA summary, validation screenshots, and present crowd-intelligence segment.
  - **Vinayak:** Finalize scoring methodology summary, dashboard/trend screenshots, deployment smoke verification, slide-deck visual consistency, and present analytics segment.
- **Dependencies:** Phase 7 exit criteria met (passing CI, security sign-off, P0/P1 bugs closed).
- **Deliverables:**
  - Deployed demo environment (or verified offline-capable local Docker Compose demo backup if hosting constraints arise—documented honestly) and tagged `v1.0.0` release on GitHub.
  - Complete, accurate `README.md` and `docs/` package (architecture, ADRs, API docs, CV model card, scoring methodology, test/security summary).
  - Real annotated screenshots, final report, presentation deck, and rehearsed demo script.
- **Acceptance / Exit Criteria:**
  - Fresh-clone setup instructions work end-to-end without undocumented manual steps.
  - All criteria in [Section 20](#20-final-project-acceptance-criteria) are satisfied with verifiable evidence.
  - Every team member can explain the full system flow and demonstrate their module clearly during Q&A.
  - Documentation contains zero invented claims, unverified benchmarks, or outdated placeholders.
- **Testing Expectations:** Live deployment smoke test (auth, upload, GPS/manual pin, DB persistence across reload, AI inference, map render, validation, analytics reconciliation, health endpoints) + final CI green on `main`.
- **Risks / Considerations:**
  - Free-tier cloud hosting cold starts, ephemeral disks (losing uploaded images!), or tight RAM limits for PyTorch/ONNX—verify persistence and memory limits early in Week 7/early Week 8, and keep a local Docker Compose fallback ready.
  - Academic demo day connectivity loss—keep offline-verified rehearsal screenshots/recording only as clearly labeled backup if live network fails.

---

## 11. Indicative Eight-Week Schedule

Phases intentionally **overlap** so dataset preparation, geospatial setup, and infrastructure never idle the team. Weekly percentages sum to **100%** across the whole timeline, and phase percentages sum to **100%** across the eight phases.

> **MVP Timing Note:** Notice that **Week 4 reaches only 47% planned effort**—it is **not** treated as an automatic MVP deadline. The integrated MVP milestone (Phase 5) lands inside the **60–70% planned effort window**: Phase 5 enters at **~54%**, reaches the readiness gate at **60% (end of Week 5)**, and targets **MVP completion & professor demonstration at 66% (mid-Week 6)**.

### Phase-to-Week Effort Allocation Matrix

> **Estimation Note:** All phase and weekly percentages below are **planning estimates**, not measured individual contributions or guaranteed actual effort. They may be recalibrated through team agreement as the project progresses, without changing the eight-phase structure or the MVP target window (~60–70% of total planned project effort).

| Phase | Total | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phase 1** — Foundation & Architecture | **8%** | 7% | 1% | — | — | — | — | — | — |
| **Phase 2** — Shared Infra, DB & Contracts | **12%** | 3% | 8% | 1% | — | — | — | — | — |
| **Phase 3** — Core App & Citizen Reporting | **16%** | — | 3% | 10% | 3% | — | — | — | — |
| **Phase 4** — AI & Geospatial Foundation | **18%** | — | — | 2% | 9% | 7% | — | — | — |
| **Phase 5** — **Integrated MVP & Demo** | **12%** | — | — | — | — | **6%** | **6%*** | — | — |
| **Phase 6** — Crowd Intel, Scoring & Analytics | **14%** | — | — | — | — | — | 6%* | 8% | — |
| **Phase 7** — Testing, Security & Optimization | **11%** | — | — | — | — | — | — | 5% | 6% |
| **Phase 8** — Deployment, Docs & Delivery | **9%** | — | — | — | — | — | — | 1% | 8% |
| **Weekly Planned Effort** | **100%** | **10%** | **12%** | **13%** | **12%** | **13%** | **12%** | **14%** | **14%** |
| **Cumulative Planned Effort** | — | **10%** | **22%** | **35%** | **47%** | **60%** | **72%** | **86%** | **100%** |

*\*In Week 6, the **first half** completes Phase 5 (+6% → **66% cumulative**, 🎯 **MVP Professor Demo**); Phase 6 begins (+6% → 72% cumulative) in the **second half** after the MVP freeze tag is cut.*

### Key Checkpoints

| Checkpoint | Indicative Timing | Cumulative Planned Effort | Gate Condition |
| :--- | :--- | :---: | :--- |
| Foundation Sign-Off | End of Week 1 / early Week 2 | ~10–12% | Repo, module boundaries, design tokens & draft contracts approved |
| Shared Platform Ready | End of Week 2 | ~22% | Docker Compose + PostGIS + Alembic + CI green |
| Core Citizen Flow Live | End of Week 3 / early Week 4 | ~35–38% | Auth, image upload, GPS/pin confirm & real DB persistence passing |
| Foundation Integration Complete | Early–mid Week 5 | ~54% | AI baseline persisted + MapLibre live + basic SQL dashboard |
| **MVP Readiness / Freeze** | **End of Week 5** | **60%** | End-to-end rehearsal passes; critical bugs triaged |
| **🎯 Integrated MVP Demo** | **Mid-Week 6** | **66%** | **Professor demo delivered; feedback logged (60–70% target met)** |
| Feature Freeze | Early–mid Week 7 | ~80% | Phase 6 complete; enter testing, security & optimization |
| Final Release & Delivery | End of Week 8 | 100% | `v1.0.0` tagged, deployed/rehearsed, docs & presentation complete |

### Schedule Visual Overview

```mermaid
flowchart LR
    W1["W1 (10%): P1 + P2 start"] --> W2["W2 (22%): P2 + P3 start"]
    W2 --> W3["W3 (35%): P3 + P4 start"]
    W3 --> W4["W4 (47%): P4 core (not MVP)"]
    W4 --> W5["W5 (60%): P4 finish + P5 freeze"]
    W5 --> W6["W6 (66% MVP, 72% end): P5 Demo + P6 start"]
    W6 --> W7["W7 (86%): P6 + P7 + P8 prep"]
    W7 --> W8["W8 (100%): P7 finish + P8 delivery"]
```

---

## 12. GitHub Collaboration & Branching Workflow

**Repository:** <https://github.com/Ishan-0707/roadatlas>

### Branch Structure

| Branch | Purpose | Protection / Rules |
| :--- | :--- | :--- |
| `main` | Stable, reviewed release snapshots (e.g., `v1.0.0` at Phase 8, optional release tags). | **No direct pushes.** No direct feature development. Merge only via PR from `develop` (or approved hotfix) with green CI and team sign-off. |
| `develop` | Shared active integration branch representing the current combined product. | **No direct pushes** for feature work. All feature branches PR into `develop` with passing CI and peer review. |
| `feature/vinayak-analytics` | Vinayak's active module work (may use short-lived sub-branches merged via PR if preferred). | Sync regularly with `develop`; PR back into `develop` per completed capability. |
| `feature/ishan-user-reports` | Ishan's active Core Platform Engineering & Report Lifecycle module work. | Sync regularly with `develop`; PR back into `develop` per completed capability. |
| `feature/ayushi-ai-detection` | Ayushi's active module work. | Sync regularly with `develop`; large raw datasets/weights never committed. |
| `feature/ansh-geospatial` | Ansh's active module work. | Sync regularly with `develop`; coordinate PostGIS/road-segment changes. |
| `feature/astha-crowd-intelligence` | Astha's active module work. | Sync regularly with `develop`; coordinate schema/status changes. |
| `feature/abhijeet-reporting` | Abhijeet's active module work. | Sync regularly with `develop`; coordinate upload/EXIF/storage changes. |

```mermaid
flowchart LR
    M["main (Releases only)"]
    D["develop (Integration)"]
    F1["feature/vinayak-analytics"]
    F2["feature/ishan-user-reports"]
    F3["feature/ayushi-ai-detection"]
    F4["feature/ansh-geospatial"]
    F5["feature/astha-crowd-intelligence"]
    F6["feature/abhijeet-reporting"]

    F1 & F2 & F3 & F4 & F5 & F6 -- "Small reviewed PRs + green CI" --> D
    D -- "Phase 5 MVP tag / Phase 8 release PR" --> M
```

### Mandatory Collaboration Rules

1. **No direct feature development on `main`:** Protect `main` on GitHub so all changes enter via pull request.
2. **Small, capability-focused PRs:** Avoid multi-week giant branches. Pull `develop` into your feature branch frequently (at least every 2–3 days) to surface conflicts early.
3. **Code review & test requirements:** Every PR requires:
   - At least **1 peer review** from another member (outside the PR author).
   - Passing GitHub Actions CI (`lint`, `Pytest`, `Vitest`, frontend build, Alembic head check).
   - Brief PR description noting *what changed*, *how tested*, *screenshots for UI changes*, and *any API/DB/env impact*.
4. **Shared API contract coordination:** Changes affecting `/api/v1` request/response shapes, auth headers, status enums, or GeoJSON structures must be discussed before coding and flagged explicitly in the PR for affected consumers.
5. **Central migration review:** Any PR adding/modifying `backend/alembic/versions/` requires explicit review by the designated migration steward (e.g., Ishan + one peer reviewer, rotating if agreed) to maintain **one linear migration head** and safe `upgrade`/`downgrade` scripts.
6. **No uncoordinated changes to shared infrastructure:** Do not modify `docker-compose.yml`, `.github/workflows/`, `backend/app/core/`, `backend/app/db/`, `frontend/src/components/ui/`, `frontend/src/lib/`, or root dependency files without flagging the team and getting review from an additional teammate.
7. **No secrets or credentials committed:** Never commit `.env`, API keys, DB passwords, JWT secrets, cloud credentials, raw personal photos, or large datasets/weights. Use `.env.example` with safe placeholder names only.
8. **Meaningful commit messages:** Use concise imperative messages following Conventional Commits style where practical:
   - `feat(reporting): add manual map pin confirmation fallback`
   - `fix(geospatial): swap lat/lon order in bbox GeoJSON filter`
   - `test(analytics): verify severity count matches persisted rows`
   - `docs(methodology): draft road-condition scoring inputs`
9. **Universal participation:** Every member must author **and** review pull requests across the project so knowledge of the whole system stays shared.

---

## 13. Testing Strategy & Quality Assurance

Testing is continuous across Phases 2–8, not postponed to Week 8.

| Test Layer | Primary Tooling | What It Verifies | When It Runs |
| :--- | :--- | :--- | :--- |
| **Backend Unit Tests** | `Pytest` | Pure business logic: scoring formula, duplicate heuristics, EXIF parsing, MIME/file validators, password/token helpers, Pydantic schemas. | Local + every PR (CI) |
| **Backend Integration & DB/GIS Tests** | `Pytest` + PostgreSQL/PostGIS test DB | Real SQLAlchemy queries, Alembic `upgrade head` on empty DB, PostGIS bbox/radius queries, lon/lat ordering, road-segment matching tolerance, analytics SQL aggregations, atomic rollback on failure. | Local + every PR (CI) |
| **AI Pipeline & Inference Tests** | `Pytest` (+ small synthetic/fixture images) | Model loader resilience, missing-weight graceful error, preprocessing shape/rotation, prediction persistence schema, zero-detection handling, optional PyTorch vs ONNX parity check. | Local + CI (fast smoke) / scheduled or manual (full benchmark) |
| **Security & AuthZ Tests** | `Pytest` | Unauthenticated `401`, cross-user ownership `403`, privilege escalation denial, corrupt/spoofed/oversized uploads (`413`/`415`/`422`), path traversal sanitization, safe error responses. | Local + PR (Phase 3+) + full audit in Phase 7 |
| **Frontend Unit & Component Tests** | `Vitest` + React Testing Library | Forms, GPS-denied/accuracy warning UI, detection overlay & baseline badge, validation controls, dashboard KPI/chart empty/loading/error/populated states, API client parsing. | Local + every PR (CI) |
| **End-to-End Flow Verification** | Scripted manual E2E checklist (optional Playwright evaluated only if time permits) | Full multi-role citizen → AI → map → validation → analytics user journeys in a clean containerized environment. | Phase 5 MVP rehearsal + Phase 7 + Phase 8 smoke test |

### Test Data Rules

- Unit/integration tests create isolated temporary fixtures inside test transactions or test-only directories and clean up afterward.
- Fast CI tests must **not** depend on downloading the full RDD2022 dataset or hitting external tile/cloud APIs.
- Never copy seeded test fixtures into live analytics demos without explicit `seeded_demo` labeling.

---

## 14. Definition of Done

A capability, feature, or PR is **Done** only when **every applicable item** below is satisfied:

- [ ] Works end-to-end across its relevant layers (UI, FastAPI endpoint, service logic, PostgreSQL/PostGIS persistence) inside the **single** RoadAtlas stack.
- [ ] Aligns with shared API contracts, Pydantic schemas, TypeScript types, and `[lon, lat]` GeoJSON conventions.
- [ ] Server-side validation, error handling, loading/empty/error UI states, and authorization/ownership checks are implemented.
- [ ] Database changes (if any) use a single reviewed Alembic migration tested via `upgrade head` on a clean database.
- [ ] Automated tests (`Pytest` and/or `Vitest`) cover happy path and key failure/edge cases, and pass locally + in CI.
- [ ] No secrets, raw datasets, unapproved large binaries, debug leftovers, or dead placeholder mocks are committed.
- [ ] AI predictions, scores, and seeded data are labeled honestly (no fabricated outputs disguised as real).
- [ ] Relevant docs (`README.md`, API notes, ADR, or methodology notes) are updated if behavior or setup changed.
- [ ] Pull request is peer-reviewed by at least one teammate, all review comments resolved, and merged cleanly into `develop`.

---

## 15. Known Technical Limitations & Honest Boundaries

All documentation, dashboards, presentations, and evaluator discussions **must** accurately reflect these eight fundamental limitations:

1. **GPS may be inaccurate or unavailable.** Indoor locations, tall buildings (urban canyons), tree cover, denied browser permissions, or coarse network/IP fallbacks can shift coordinates significantly or prevent capture entirely. RoadAtlas mitigates this by displaying reported accuracy and offering manual map-pin confirmation—not assuming GPS is exact.
2. **EXIF GPS metadata may be absent.** Many phones (depending on privacy settings), browsers, screenshots, and messaging apps strip EXIF metadata before upload. RoadAtlas treats EXIF GPS as an optional convenience, never a requirement.
3. **AI confidence is not the same as report reliability.** A high model confidence score means an image resembles labeled patterns in the training data (e.g., RDD2022); it does **not** prove the report is authentic, recent, properly located, non-duplicate, or genuinely severe in real-world traffic conditions.
4. **Geographic proximity alone does not prove two reports are duplicates.** Two nearby points may represent separate potholes, opposite lanes, different defects on the same stretch, or distinct events weeks apart—and GPS drift can push one defect across arbitrary distance thresholds. Duplicate checks only produce *potential candidates* using multiple signals for review.
5. **A normal photograph cannot reliably measure pothole depth.** Standard 2D monocular RGB images lack calibrated scale, stereo geometry, or LiDAR/depth sensors. Bounding boxes and relative pixel area cannot be truthfully converted into physical depth (centimeters/inches).
6. **Road-condition scoring requires a documented methodology.** Raw report counts or ad-hoc weighted sums are misleading without explicit, versioned rules covering inputs, severity definitions, time decay, validation influence, minimum sample counts, and `insufficient_data` behavior.
7. **Road-segment matching depends on available road-network data.** Snapping a point to a road segment can fail or mismatch near intersections, flyovers, parallel service roads, newly built streets, or regions with incomplete/outdated road-network datasets.
8. **Decision-support only — not a substitute for professional road inspections.** RoadAtlas assists crowdsourced monitoring, visualization, and prioritization. Structural integrity assessment, safety liability, maintenance engineering, and official repair decisions require qualified professionals and on-site inspection.

---

## 16. Risk Register & Mitigation

| ID | Risk | Likelihood | Impact | Affected Phases | Primary Mitigation |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **R1** | **Unaligned API contracts or divergent schemas** between modules cause late integration failures. | High | High | P1–P5 | Agree on contracts first in P1–P2; regenerate TS types from OpenAPI; keep PRs small and merge into `develop` frequently. |
| **R2** | **Alembic migration head conflicts** from parallel database edits. | Medium | High | P2–P6 | Single migration chain, central migration review, CI check for single head, rebase before merge. |
| **R3** | **RDD2022 training slowness, compute shortage, or poor local generalization.** | High | Medium | P4–P6 | Start with a reproducible lightweight baseline on a documented subset; benchmark early; label baseline/generalization limits honestly; never block MVP waiting for an ideal model. |
| **R4** | **ONNX export incompatibility** for chosen detector ops or post-processing. | Medium | Low–Med | P4–P7 | Keep PyTorch inference path working cleanly; treat ONNX Runtime as "where feasible" with parity checks before switching default. |
| **R5** | **Road-network dataset gaps or delayed selection** hamper segment association. | Medium | Medium | P4–P6 | Support `road_segment_id = NULL` gracefully; evaluate candidate public extracts early; allow area/heatmap views to function independently of segment matching. |
| **R6** | **Scope creep before MVP** delays Phase 5 professor demo past 60–70% effort. | High | High | P3–P5 | Protect Phase 5 MVP scope strictly; defer crowd validation, duplicate detection, road scoring, and heatmaps to Phase 6. |
| **R7** | **External basemap tile throttling or campus Wi-Fi failure** during live demos. | Medium | Medium | P5, P8 | Verify tile-source usage terms, prepare backup hotspot, handle tile-load errors cleanly, keep local Docker Compose fallback ready. |
| **R8** | **False-positive duplicate/suspicious flags** hide legitimate citizen reports. | Medium | Medium | P6–P7 | Never auto-delete on automated heuristics; store candidates/flags for review; combine spatial + time + optional visual cues. |
| **R9** | **Malicious or malformed file uploads** crash backend or leak local paths/EXIF data. | Medium | High | P3, P7 | Enforce extension + MIME + magic-byte + size + OpenCV decode checks, randomized storage filenames, safe metadata stripping, and upload tests. |
| **R10** | **Uneven workload or siloed knowledge** across six teammates. | Medium | Medium | P1–P8 | Weekly capability-based sync, mandatory cross-module PR reviews, full-stack slice per member, rotate shared QA/demo prep tasks. |
| **R11** | **Ephemeral cloud hosting storage** wipes uploaded images on redeploy/restart. | Medium | High | P8 | Evaluate persistent volumes or object storage before choosing hosting provider; document persistence/backup setup before final demo. |

---

## 17. Unresolved Technical Decisions

No approved decision records existed in the local workspace when this roadmap was drafted. The items below remain **open to evaluate** and must be finalized through short **Architecture Decision Records (ADRs)** in `docs/adr/` before the corresponding implementation commits are frozen.

| Decision | Candidate Options to Evaluate | Target Decision Window | Owner(s) | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Final AI Model Architecture** | Lightweight CNN classifier vs YOLO-family object detector (e.g., compact variant) vs other evaluated lightweight alternative on RDD2022. | Phase 4 (baseline) → Phase 6 (final) | Ayushi (+ team review) | **Open — To Evaluate** |
| **ONNX Runtime Adoption** | Deploy default via ONNX Runtime vs keep PyTorch CPU inference (based on export success, parity, size, latency). | Phase 4–6 | Ayushi + Ishan | **Open — To Evaluate** |
| **Severity Methodology** | Inputs to evaluate: damage class, relative bounding-box/image area, multi-defect count, community confirmation. *(Cannot include physical depth from 2D photo.)* | Phase 5 feedback → Phase 6 ADR | Ayushi + Vinayak + Astha | **Open — To Evaluate** |
| **Road-Condition Score Formula** | Explicit formula version covering input weights, time decay, validation/reliability factor, minimum sample count (`insufficient_data`). | Phase 6 (before coding score) | Vinayak + Astha + Ansh | **Open — To Evaluate** |
| **Road-Network Dataset** | Candidate regional extract (e.g., OpenStreetMap road extract for target campus/city vs municipal/open shapefile if available); verify license, freshness & coverage. | Phase 2–4 | Ansh | **Open — To Evaluate** |
| **Map Basemap / Tile Provider** | Open-source/free-tier vector or raster tile provider compatible with MapLibre GL JS and attribution/rate limits. | Phase 2–4 | Ansh | **Open — To Evaluate** |
| **Hosting Provider (Final Demo)** | Cloud container platform, university server, VPS, or verified local Docker Compose demo setup (evaluate RAM for CV model, HTTPS for GPS, persistent storage, cost). | Phase 6–7 (deploy Phase 8) | Team (Ishan coordinating) | **Open — To Evaluate** |
| **Image Storage Backend** | Local mounted Docker volume (dev/small demo) vs S3-compatible object storage (deployed demo). | Phase 2 (dev) / Phase 7 (prod) | Abhijeet + Ishan | **Open — To Evaluate** |
| **Auth Token / Session Transport** | `HttpOnly` secure cookies vs bearer JWT (+ refresh strategy), CSRF handling, expiry policy. | Phase 2 | Ishan | **Open — To Evaluate** |
| **Inference Execution Mode** | Synchronous inside request (if fast enough for CPU MVP) vs lightweight background task with `pending`/`completed`/`failed` polling. | Phase 4 | Ayushi + Ishan + Abhijeet | **Open — To Evaluate** |
| **Duplicate-Detection Signals & Thresholds** | Distance radius, time window, SHA-256 exact match vs perceptual hash / visual similarity threshold. | Phase 6 | Astha + Ansh + Ayushi | **Open — To Evaluate** |
| **PostGIS ORM Library** | `GeoAlchemy2` vs raw parameterized PostGIS SQL helpers via SQLAlchemy `text()`/`func`. | Phase 2 | Ansh + Ishan | **Open — To Evaluate** |

---

## 18. Evidence-Based Progress Tracking

Progress is tracked strictly through **completed, tested, and integrated capabilities**—never lines of code, commit count, or unverified claims. Allowed statuses: `Not Started` · `In Progress` · `In Review` · `Integrated (Pending QA)` · `Done (Verified)` · `Blocked`.

*(All items start as `Not Started` because no application code exists in the workspace at roadmap creation time.)*

| Phase | Trackable Capability | Primary Module / Lead | Required Verification Evidence | Status |
| :---: | :--- | :--- | :--- | :---: |
| **P1** | Unified repo, branches, `.gitignore`, `.env.example` & PR template | Shared (Ishan coord.) | GitHub repo view + team branch list | `Not Started` |
| **P1** | Shared frontend & backend skeletons + design tokens | Shared (all 6) | `vite build` + `/health/live` screenshot/log | `Not Started` |
| **P1** | Draft API contract, ER diagram & ADR stubs | Shared (all 6) | Reviewed PR in `docs/` | `Not Started` |
| **P2** | Docker Compose stack (PostGIS + backend + frontend) | Shared (Ishan/Ansh/Abhijeet) | Clean `docker compose up` + `/health/ready` | `Not Started` |
| **P2** | Initial SQLAlchemy models & linear Alembic migration | Shared (Ishan migration lead) | Clean `alembic upgrade head` log + single-head check | `Not Started` |
| **P2** | Identity/access-control foundation, error envelope, storage adapter & shared TS types | Ishan / Abhijeet / Vinayak | Passing `Pytest` + `Vitest` CI run | `Not Started` |
| **P2** | GitHub Actions CI (`lint`, `Pytest`, `Vitest`, build, migrations) | Shared (Vinayak/Ishan coord.) | Green CI link on PR to `develop` | `Not Started` |
| **P3** | Identity, profile, ownership & report lifecycle/history | Ishan | API `403`/lifecycle tests + UI flow | `Not Started` |
| **P3** | Image upload, OpenCV/MIME validation, EXIF & GPS capture + pin confirm | Abhijeet (+ Ansh pin widget) | Upload rejection/EXIF tests + mobile/desktop demo | `Not Started` |
| **P3** | End-to-end report persistence & retrieval | Ishan + Abhijeet | Reload persists image & PostGIS `Point` | `Not Started` |
| **P4** | RDD2022 preprocessing & evaluated lightweight CV baseline | Ayushi | Reproducible script + metrics table in `ml/experiments/` | `Not Started` |
| **P4** | Inference API integration, `ai_predictions` DB & detection UI | Ayushi (+ Abhijeet/Ishan) | Live prediction row + UI overlay + failure test | `Not Started` |
| **P4** | MapLibre explorer, PostGIS bbox/radius GeoJSON & segment match | Ansh | Spatial tests + live pins from DB | `Not Started` |
| **P4** | Basic persisted analytics KPIs & counts | Vinayak | SQL-reconciled dashboard numbers | `Not Started` |
| **P5** | **Integrated MVP freeze & live professor demonstration (60–70% effort)** | **All 6** | Tag `mvp-v0.1` + completed MVP checklist + feedback log | `Not Started` |
| **P6** | Community validations (confirm/dispute) & RBAC review | Astha (+ Ishan) | Unique-vote/RBAC tests + UI flow | `Not Started` |
| **P6** | Multi-signal potential duplicate candidates & suspicious flags | Astha (+ Ansh/Abhijeet/Ayushi) | Heuristic tests + review queue UI | `Not Started` |
| **P6** | Documented severity & road-condition scoring ADR + snapshots | Vinayak (+ Astha/Ansh/Ayushi) | Approved `docs/methodology/` ADR + unit tests | `Not Started` |
| **P6** | Heatmaps, road-segment overlays & historical analytics trends | Ansh + Vinayak | Filter-reactive UI + SQL reconciliation | `Not Started` |
| **P7** | Full cross-role E2E, security, upload & AI/GIS edge-case testing | All 6 | QA/security report + green CI suite | `Not Started` |
| **P7** | Latency/query/ONNX benchmarks & P0/P1 bug closure | All 6 | Reproducible benchmark doc + issue tracker | `Not Started` |
| **P8** | Deployed/demo environment, HTTPS & verified local Docker fallback | Team (Ishan coord.) | Live smoke test log + `v1.0.0` tag | `Not Started` |
| **P8** | Final `README.md`, `docs/`, real screenshots, slides & rehearsal | All 6 | Reviewed docs PR + completed dress rehearsal | `Not Started` |

---

## 19. Integrated MVP Checklist

Use this sign-off list to gate the **Phase 5 MVP milestone (~60–70% planned effort)**. Every checkbox must be verified on the integrated `develop` build (not individual laptops or disconnected branches).

### Functional MVP Scope
- [ ] Single shared React frontend builds and runs with unified navigation and Tailwind + shadcn/ui design system.
- [ ] User can register, log in, log out, and access protected views via real backend authentication.
- [ ] Citizen can capture/upload a valid road photograph and submit a report.
- [ ] Browser geolocation (with accuracy display) and/or EXIF GPS are captured when available, with working manual map-pin confirmation fallback.
- [ ] Reports, image references, spatial coordinates, and timestamps persist in PostgreSQL + PostGIS and survive reloads and container restarts.
- [ ] Report list and detail views retrieve live persisted data and enforce server-side ownership checks.
- [ ] Real AI inference runs through the FastAPI `ai_detection` module (or clearly identified evaluated baseline) and persists results linked to `ai_model_versions`—with graceful failure handling if inference fails.
- [ ] Submitted reports render accurately on the interactive MapLibre map from live PostGIS GeoJSON queries.
- [ ] Basic analytics dashboard metrics reconcile 1:1 with live persisted database counts.
- [ ] End-to-end flow (Auth → Submit → Persist → AI Predict → Retrieve → Map → Basic Dashboard) runs coherently without manual DB edits.

### Integrity & Academic Readiness
- [ ] Zero hardcoded mock arrays, fabricated KPI numbers, or fake AI bounding boxes are presented as real functionality.
- [ ] Any optional seeded demo records are explicitly labeled (`seeded_demo`) and distinguished from live submission counts.
- [ ] Baseline CV metrics and limitations (RDD2022 scope, confidence ≠ reliability, no pothole depth) are written down and ready to share.
- [ ] Phase 6 features (crowd validation, duplicate review, road-condition scoring, heatmaps) are honestly identified as upcoming—not simulated.
- [ ] Team completed a timed dress rehearsal of the professor demonstration sequence.
- [ ] Relevant `Pytest` and `Vitest` CI checks are green, and the MVP snapshot is tagged (e.g., `mvp-v0.1`).

---

## 20. Final Project Acceptance Criteria

RoadAtlas is ready for final university submission (`v1.0.0`) when **all** of the following are verified:

1. **Architecture Integrity:** One GitHub repository, one shared React frontend, one shared design system, one modular monolithic FastAPI backend, one PostgreSQL + PostGIS database, and one linear Alembic migration chain.
2. **Core Citizen & Auth Workflow:** Complete registration, authentication, profile, ownership-enforced report lifecycle, status history, validated image upload, EXIF/GPS extraction, accuracy indicator, and manual pin confirmation.
3. **Evaluated AI Integration:** Reproducible RDD2022 preparation and model evaluation report (including honest metrics, model size, latency, ONNX status, and failure modes), integrated inference API, `ai_model_versions` + `ai_predictions` persistence, and detection overlay UI.
4. **Geospatial Intelligence:** Interactive MapLibre map with live PostGIS bbox/radius GeoJSON queries, markers/popups, heatmap layer, and road-segment matching (honestly documenting dataset coverage and `NULL` unmatched cases).
5. **Crowd Intelligence:** Working community validations (unique user-report constraint), multi-signal potential duplicate candidates (not proximity-only auto-deletion), rule-based suspicious-report flags, moderator review workflow, and separation between AI confidence and report reliability.
6. **Documented Road Scoring & Analytics:** Published methodology ADR (`docs/methodology/`), versioned `road_condition_snapshots`, severity distributions, historical trends, and dashboard KPIs matching live database state with explicit `insufficient_data` handling.
7. **Verification & Security:** Green GitHub Actions CI (`Pytest` + `Vitest` + build + migration checks), verified upload safety/EXIF sanitization/authZ/CORS/no-secrets audit, graceful AI & GIS edge-case handling, and zero open P0/P1 defects.
8. **Reproducibility & Deployment:** Fresh-clone `docker compose up --build` works from `README.md`, live demo environment (or honestly documented verified backup) is operational, and `.env.example` contains no secrets.
9. **Honest Documentation & Limitations:** All eight limitations in [Section 15](#15-known-technical-limitations--honest-boundaries) are clearly communicated across docs and presentation materials, with zero invented claims or misleading screenshots.
10. **Team Readiness:** All six members participated equitably across frontend, backend, DB, testing, code review, and docs, and each can explain the system end-to-end.

---

## 21. Final Demonstration Workflow

An indicative **15–18 minute** final evaluation walkthrough involving all six team members:

1. **Introduction & Architecture (2 min — Team / Ishan):** Problem statement, RoadAtlas vision, modular monolith diagram, single-DB PostGIS architecture, and explicit decision-support disclaimer.
2. **Core Platform & Citizen Reporting (3 min — Ishan & Abhijeet):** Register/login as a citizen; capture/upload a fresh road photograph; demonstrate validation (briefly show an invalid file rejection if helpful); inspect GPS accuracy/EXIF status; confirm/adjust pin on the map; submit and reload to prove persistence and status history.
3. **AI Damage Detection (2–3 min — Ayushi):** Open the submitted report detail; display stored prediction, bounding box/class, confidence, model version, and runtime (PyTorch/ONNX); summarize reproducible RDD2022 metrics and failure cases; reiterate why AI confidence ≠ reliability and why depth is not claimed.
4. **Geospatial Map & Road Networks (2–3 min — Ansh):** View the new report on MapLibre; demonstrate interactive filters, bounding-box/radius querying, heatmap layer, and road-segment association (explicitly distinguishing matched vs unmatched segments if any).
5. **Crowd Intelligence & Validation (2–3 min — Astha):** Switch to a second user account; submit a validation (`confirm` or `dispute`); demonstrate a nearby *potential duplicate candidate* and explain multi-signal review vs proximity-only deletion; show moderator review queue for suspicious flags.
6. **Road Scoring & Analytics Dashboard (2–3 min — Vinayak):** Present live KPIs, severity distribution, historical trends, and road-segment summaries; walk through the documented scoring methodology (`formula_version`, `insufficient_data` rule); verify numbers reflect live persisted data (explicitly flagging any labeled `seeded_demo` dataset).
7. **Engineering Rigor, Testing & Limitations (2 min — All 6):** Briefly show passing GitHub Actions CI (`Pytest`, `Vitest`, migrations), security/edge-case summary, deployment status, key limitations, and open Q&A.
