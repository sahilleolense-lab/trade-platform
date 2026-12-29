# Bhoovarah Impex Pvt Ltd — Git Workflow & End-to-End Implementation Roadmap

**Document Reference:** `BHOOVARAH-ROADMAP-005`  
**Version:** 1.0.0  
**Target Repository:** `bhoovarah-impex-portal`  
**Execution Methodology:** Phased Step-by-Step Implementation  

---

## 1. Git Repository Architecture & Branching Model

```
  main (v1.0.0 Stable Release)
    ▲
    │ (Pull Request after verification)
  develop (Active Integration)
    ▲
    ├─ feature/core-pages-and-design-system
    ├─ feature/commodities-catalog-and-filters
    ├─ feature/rfq-engine-and-notifications
    ├─ feature/docker-containerization
    └─ feature/documentation-and-runbooks
```

### 1.1 Conventional Commit Standards
All commits must follow the standard conventional commit format:
* `feat(catalog): implement dynamic category filtering and specification cards`
* `feat(rfq): add Zod schema validation and WhatsApp template payload builder`
* `feat(docker): configure multi-stage alpine build and docker-compose`
* `docs(arch): finalize system architecture and UI/UX design specifications`
* `fix(nav): correct mobile drawer z-index and touch event handling`

### 1.2 Git Configuration & `.gitignore`
The `.gitignore` strictly protects credentials, node modules, build artifacts, and environment secrets:
```gitignore
# Dependencies
node_modules/
.pnp/
.pnp.js

# Testing & Coverage
coverage/

# Next.js Build Output
.next/
out/
build/
dist/

# Environment Variables
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Debug logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Database & Uploads
*.sqlite
*.sqlite-journal
prisma/dev.db
uploads/

# OS Specific
.DS_Store
Thumbs.db
```

---

## 2. End-to-End Phased Implementation Roadmap

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           Implementation Phases                                 │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────────────┤
│   Phase 1    │   Phase 2    │   Phase 3    │   Phase 4    │   Phase 5 & 6       │
│ Architecture │ Next.js & UI │ Feature Pages│ RFQ Engine & │ Docker & Git Push   │
│ & Docs [DONE]│ Foundation   │ & Catalogue  │ WhatsApp Desk│ Production Ready    │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────────────┘
```

### Phase 1: Requirements Analysis & System Design Documentation [COMPLETED]
* Detailed review of client questionnaire responses (Bhoovarah Impex Pvt Ltd, CIN U46620MH2024PTC434399, Thane, India).
* Complete documentation package created in `/docs`:
  * `01_PROJECT_OVERVIEW_AND_SRS.md`: Business requirements, 4 commodity verticals, user personas.
  * `02_TECHNICAL_ARCHITECTURE_AND_STACK.md`: Fullstack Node/React/Next.js stack, API contracts, security.
  * `03_UI_UX_DESIGN_AND_SITEMAP.md`: Brand identity, palette, typography, page layouts.
  * `04_DOCKER_CONTAINERIZATION_AND_DEVOPS.md`: Multi-stage Dockerfile, docker-compose, Nginx SSL.
  * `05_GIT_WORKFLOW_AND_IMPLEMENTATION_ROADMAP.md`: Git strategy and execution milestones.

### Phase 2: Next.js + React Foundation & Institutional Design Tokens [UPON USER APPROVAL]
* Initialize modern Next.js 14/15 TypeScript application with App Router.
* Install Tailwind CSS, Lucide React, Framer Motion, Radix UI primitives.
* Configure custom Tailwind theme tokens: Sovereign Navy (`#0A192F`), Commodity Gold (`#D4AF37`), Bronze (`#A3704C`), Slate surfaces.
* Build Master Layout:
  * Persistent Corporate Header with CIN disclosure, navigation links, and primary CTA.
  * Corporate Footer with legal disclaimer, registered address (Thane, MH), trade corridors, and copyright.
  * Global floating WhatsApp Trade Desk widget with quick pulse animation.

### Phase 3: High-Impact Core Pages & Dynamic Commodity Catalog
* **Home Page (`/`):**
  * Institutional Hero with commanding headline, tagline ("Sourcing Simplified"), and primary CTAs.
  * 4 Core Commodity Pillar Cards (Industrial Metals, Energy, Precious Metals, Agricultural Commodities).
  * Interactive 6-step trade facilitation walkthrough.
  * Global trade corridors map/grid (Pan-India, Africa, Middle East, Europe, USA, Asia).
* **About Us (`/about`):**
  * Founding vision, corporate registration details, directors' 10+ years operational background.
  * Strategic problem solved: Bridging fragmented global supply with verified institutional demand.
* **Commodities Catalog (`/commodities`):**
  * Filterable catalog by category with rich technical specifications:
    * Copper Cathodes Grade A 99.99% (LME grade).
    * Copper Ore / Concentrates.
    * EN590 Diesel 10 PPM & Jet A1 Aviation Fuel.
    * Gold Dore Bars (Assay protocol, bonded refinery delivery).
    * Sugar ICUMSA 45 & Agricultural Grains.
  * Modal trigger for instant RFQ submission pre-filled with the selected commodity.
* **Trade Facilitation Desk (`/trade-process`):**
  * Detailed breakdown of standard ICC trade procedures: LOI -> FCO -> Due Diligence -> SPA -> DLC/SBLC -> SGS Inspection -> Delivery.
* **Compliance & KYC (`/compliance`):**
  * Institutional due diligence criteria, AML declaration, and required onboarding documents.
* **Contact & Trade Desk (`/contact`):**
  * Thane registered office details, map link, direct email routing, and WhatsApp instant trigger.

### Phase 4: Dynamic RFQ Engine, Zod Validation & Dual-Channel Dispatch
* Implement `/api/rfq` endpoint with strict Zod validation schema.
* Connect transactional email handler (Nodemailer) sending notifications to Bhoovarah trading directors.
* Generate pre-formatted WhatsApp continuation links so buyers can seamlessly follow up on mobile or desktop.
* Provide user feedback with immediate transaction reference number and confirmation modal.

### Phase 5: Docker Containerization & Healthcheck Verification
* Build multi-stage `Dockerfile` with Alpine Linux base.
* Configure `docker-compose.yml` for unified one-command execution (`docker compose up --build`).
* Implement and test `/api/health` endpoint for Docker container health check.
* Verify memory usage, sub-second response times, and production build optimization.

### Phase 6: Git Repository Initialization & Remote Push
* Initialize Git repository (`git init`).
* Add comprehensive `.gitignore` and `README.md` with full project operating instructions.
* Make structured conventional commits across all milestones.
* Link to designated remote repository (GitHub / GitLab) and execute initial push.
