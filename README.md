# RoadAtlas

**A Crowdsourced Geospatial Intelligence Platform for Road Condition Monitoring Using Lightweight Computer Vision**

*Turning everyday citizen road reports into structured, verifiable, map-ready intelligence.*

![Status](https://img.shields.io/badge/Status-Planning%20%26%20Foundation-blue)
![Team](https://img.shields.io/badge/Team-6%20Members-informational)
![Timeline](https://img.shields.io/badge/Timeline-8%20Weeks-lightgrey)
![Architecture](https://img.shields.io/badge/Architecture-Modular%20Monolith-64748b)

> **Project Stage:** RoadAtlas is currently in its **initial planning and foundation stage**. This README describes the planned product vision, architecture, and roadmap. Application code, datasets, tests, and deployments have not yet been implemented. See the authoritative [MASTER_ROADMAP.md](MASTER_ROADMAP.md) for full details.

---

## Overview

**RoadAtlas** is a six-member, eight-week university engineering project designed to make road-condition monitoring more accessible, transparent, and spatially organized.

It enables citizens to submit photographs of visible road damage along with location metadata, applies lightweight computer vision to detect surface defects, anchors reports to geographical areas and road segments, supports community verification, and transforms persisted evidence into interactive maps and road-condition analytics.

---

## Problem Statement

Traditional road-condition monitoring struggles to keep up with continuously changing urban and semi-urban roads:

- **Delayed reporting:** Surface defects such as potholes and cracks often go unreported until they worsen or cause disruption.
- **Fragmented information:** Reports submitted through scattered channels lack consistent photographs, structured metadata, and trackable history.
- **Limited monitoring coverage:** Specialized survey vehicles and manual patrols are costly and cannot continuously monitor every road.
- **Lack of centralized intelligence:** Without geospatial organization, duplicate filtering, and historical tracking, reviewers struggle to identify recurring hotspots or prioritize field checks.

---

## Our Solution

RoadAtlas brings five complementary capabilities together inside one unified platform:

1. **Citizen-submitted road photographs** provide direct visual evidence from real road users.
2. **Geolocation metadata** (browser GPS, EXIF GPS when available, and manual pin confirmation) ties each report to a verifiable place on the map.
3. **Lightweight computer vision** assists in identifying visible surface defects consistently without relying on heavy, impractical infrastructure.
4. **Geospatial intelligence** organizes reports using spatial queries, heatmaps, and road-segment associations so recurring problem areas stand out.
5. **Community validation and reliability signals** help reviewers distinguish corroborated reports from potential duplicates or suspicious submissions.

Combining these layers turns isolated citizen photos into structured, searchable, decision-support information.

---

## Key Features

> All capabilities below are **planned** and tracked against verifiable milestones in [MASTER_ROADMAP.md](MASTER_ROADMAP.md). None are claimed as implemented at this stage.

| Feature | Description | Status |
| :--- | :--- | :---: |
| **Citizen Road-Damage Reporting** | Capture or upload road photographs with validation, preview, and structured submission details. | Planned |
| **GPS-Based Location Capture** | Browser geolocation with reported accuracy, optional EXIF GPS extraction, and manual map-pin confirmation. | Planned |
| **AI-Powered Road Damage Detection** | Lightweight computer-vision baseline (evaluated on RDD2022) to identify visible road defects and store versioned predictions. | Planned |
| **Interactive Geospatial Mapping** | MapLibre GL JS explorer with spatial queries, report markers, popups, heatmaps, and road-segment overlays where data is available. | Planned |
| **Community Verification & Validation** | User confirmations/disputes, multi-signal potential duplicate candidates, and rule-based suspicious-report flags. | Planned |
| **Road-Condition Analytics & Dashboard** | Database-backed KPIs, severity distributions, historical trends, and road-condition summaries using a documented methodology. | Planned |
| **Report History & Management** | User authentication, profiles, ownership checks, report lifecycle tracking, and append-only status history. | Planned |

---

## How RoadAtlas Works

```mermaid
flowchart LR
    A["Citizen Submits Road Photo"] --> B["Location Captured & Confirmed"]
    B --> C["Report Stored (PostGIS)"]
    C --> D["AI Analyzes Visible Damage"]
    D --> E["GIS Associates Location / Segment"]
    E --> F["Community Validation"]
    F --> G["Dashboard & Map Intelligence"]
```

1. **Report submission:** An authenticated citizen captures or uploads a photograph of visible road damage.
2. **Location capture:** Browser geolocation (and EXIF GPS if present) is captured with accuracy details, followed by manual map-pin confirmation.
3. **Persistence:** The backend validates the submission and stores the report, media reference, and spatial point in PostgreSQL + PostGIS.
4. **AI analysis:** A lightweight computer-vision model analyzes the photograph and records versioned detection predictions.
5. **Geospatial association:** Spatial queries organize the report on the map and link it to a matching road segment when reference road data is available.
6. **Community validation:** Other users can confirm or dispute reports, while multi-signal checks surface potential duplicates or suspicious submissions for review.
7. **Road-condition intelligence:** Interactive maps, heatmaps, and analytics dashboards summarize persisted evidence over time.

---

## System Architecture

RoadAtlas follows a **single-system modular monolith** architecture: one repository, one shared React frontend, one shared design system, one central FastAPI backend, and one PostgreSQL + PostGIS database. This keeps integration, testing, and collaboration manageable across a six-person team.

```mermaid
flowchart TD
    FE["Shared React Frontend (UI + MapLibre GL JS)"]
    BE["Modular Monolith Backend (Python + FastAPI)"]
    DB["PostgreSQL + PostGIS Database"]
    STORAGE["Image Storage Adapter"]
    AI["Lightweight CV Engine (PyTorch / OpenCV)"]
    GIS["Geospatial Layer (GeoJSON / Spatial Queries)"]

    FE -- "REST API & GeoJSON" --> BE
    BE --> DB
    BE --> STORAGE
    BE --> AI
    BE --> GIS
    GIS --> DB
    AI --> DB
```

- **Frontend:** Single web application providing reporting, mapping, detection results, validation workflows, and analytics views with a consistent design system.
- **Backend:** Modular FastAPI server separating auth/reports, media ingestion, AI inference, geospatial logic, crowd intelligence, and analytics into clean internal packages.
- **Database:** PostgreSQL with PostGIS stores relational records, audit history, model predictions, validations, and spatial geometries in one linear migration chain.
- **AI Engine:** Lightweight vision pipeline evaluated offline on RDD2022 and integrated behind a versioned inference interface (with ONNX Runtime optimization evaluated where feasible).
- **Geospatial Layer:** PostGIS spatial queries and GeoJSON endpoints drive interactive map layers, bounding-box/radius filtering, heatmaps, and road-segment matching.

---

## Technology Stack

> The technologies below represent the **planned stack** documented in [MASTER_ROADMAP.md](MASTER_ROADMAP.md). They are not yet integrated or operational in this repository.

| Layer | Planned Technologies | Role |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, TypeScript | Single-page responsive web application |
| **UI & Styling** | Tailwind CSS, shadcn/ui | Shared design system and accessible UI components |
| **Mapping** | MapLibre GL JS | Interactive maps, markers, GeoJSON layers, and heatmaps |
| **Backend** | Python, FastAPI | Modular monolithic REST API and OpenAPI contracts |
| **Database** | PostgreSQL, PostGIS | Relational persistence and native geospatial queries |
| **ORM & Migrations** | SQLAlchemy, Alembic | Typed data access and single-chain schema migrations |
| **AI & Computer Vision** | PyTorch, OpenCV | Model training, evaluation, preprocessing, and inference |
| **DevOps & CI** | Docker, GitHub Actions | Reproducible local containers and automated PR checks |

*Final choices for the CV model architecture, ONNX Runtime adoption, severity methodology, road-condition scoring formula, road-network dataset, image storage backend, and hosting provider remain open decisions to evaluate.*

---

## Project Structure

The layout below is the **planned directory structure** from [MASTER_ROADMAP.md](MASTER_ROADMAP.md). Source-code directories will be created during implementation phases—they do not exist yet.

```text
roadatlas/
├── MASTER_ROADMAP.md        # Frozen master roadmap and single source of truth
├── README.md                # Project overview and introduction
├── docker-compose.yml       # Planned local orchestration (PostGIS, backend, frontend)
├── .github/workflows/       # Planned GitHub Actions CI checks
├── docs/                    # Planned architecture notes, ADRs, API & scoring methodology
├── ml/                      # Planned offline RDD2022 preparation, training & evaluation
├── frontend/                # Planned React + Vite + TypeScript application
│   └── src/
│       ├── components/      # Shared layout and shadcn/ui components
│       ├── features/        # Module views (auth, reports, reporting, detection, map, validation, analytics)
│       ├── pages/           # Route pages composing feature modules
│       ├── lib/             # Shared API client and utilities
│       └── types/           # Shared TypeScript API types
└── backend/                 # Planned modular monolithic FastAPI application
    ├── alembic/             # Single linear database migration chain
    ├── tests/               # Unit, integration, and security tests
    └── app/
        ├── core/            # Config, security, logging, and storage adapter
        ├── db/              # Database session, base metadata, and spatial helpers
        ├── api/v1/          # Central versioned API router
        └── modules/         # Internal modules (auth_users, reports, reporting_media, ai_detection, geospatial, crowd_intelligence, analytics)
```

---

## Team

All six members share end-to-end engineering responsibilities (frontend, backend, database, testing, code review, and integration) alongside one primary module assignment:

| Member | Primary Module |
| :--- | :--- |
| **Vinayak** | Road Intelligence Dashboard & Analytics |
| **Ishan** | Core Platform Engineering & Report Lifecycle |
| **Ayushi** | AI Damage Detection & Analysis |
| **Ansh** | Geospatial Mapping & Road Networks |
| **Astha** | Crowd Intelligence & Validation |
| **Abhijeet** | Citizen Reporting & GPS |

---

## Project Roadmap

Development follows **eight project-wide phases** executed across an indicative eight-week timeline with overlapping workstreams:

1. **Phase 1 —** Project Foundation & Architecture
2. **Phase 2 —** Shared Infrastructure, Database & Contracts
3. **Phase 3 —** Core Application & Citizen Reporting Workflow
4. **Phase 4 —** AI Detection & Geospatial Foundation Integration
5. **Phase 5 —** Integrated MVP & Professor Demonstration *(MVP milestone target)*
6. **Phase 6 —** Crowd Intelligence, Road Scoring & Advanced Analytics
7. **Phase 7 —** System Testing, Security & Optimization
8. **Phase 8 —** Deployment, Documentation & Final Delivery

The first **integrated MVP and professor demonstration** is targeted at approximately **60–70% of total planned project effort** (Phase 5), focusing on a coherent end-to-end citizen-to-map-to-AI-to-analytics workflow backed by real persistence.

For full phase tasks, dependencies, deliverables, risk mitigations, unresolved technical decisions, and acceptance criteria, read **[MASTER_ROADMAP.md](MASTER_ROADMAP.md)**.

---

## Current Project Status

- **Stage:** Initial planning and repository foundation.
- **Completed artifacts:** [MASTER_ROADMAP.md](MASTER_ROADMAP.md) and this `README.md`.
- **Not yet implemented:** Application frontend/backend code, database schema, RDD2022 model training, automated tests, benchmarks, screenshots, and deployment.

Progress will be tracked strictly through completed, tested, and integrated capabilities inside Section 18 of [MASTER_ROADMAP.md](MASTER_ROADMAP.md).

---

## Limitations & Responsible Use

- **Decision-support only:** RoadAtlas assists crowdsourced monitoring and prioritization; it does **not** replace professional civil-engineering road inspections or official safety assessments.
- **Location uncertainty:** GPS accuracy varies with environment, device hardware, and browser permissions, and EXIF GPS metadata may be absent from uploaded images.
- **Visual and model limits:** Image quality, lighting, and dataset coverage affect AI predictions. Model confidence is **not** equivalent to report reliability, and a standard 2D photograph cannot reliably measure pothole depth.
- **Careful validation:** Geographic proximity alone does not prove two reports are duplicates, and automated flags are intended for review rather than silent removal.

---

## Getting Started

RoadAtlas is not yet runnable. Local setup instructions, environment variable templates, container commands, and testing guides will be added here as the implementation progresses through Phases 1 and 2.

In the meantime, start with [MASTER_ROADMAP.md](MASTER_ROADMAP.md) for the planned architecture, collaboration workflow, and milestone checklist.
