# Bhoovarah Impex Pvt Ltd — Global Commodity Trading & Sourcing Platform

[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](./docs/04_DOCKER_CONTAINERIZATION_AND_DEVOPS.md)
[![Next.js 14](https://img.shields.io/badge/Next.js-14%2F15-black?logo=next.js&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com)

> **"Sourcing Simplified"** — Institutional Cross-Border Commodity Trading & Transaction Facilitation Desk.  
> **Status:** Phase 1 Complete — Architecture, SRS, UI/UX Design System & DevOps Blueprint *(application scaffolding pending)*.

---

## 🏛️ Company Profile

* **Entity Name:** Bhoovarah Impex Private Limited
* **Registration:** Ministry of Corporate Affairs, Maharashtra, India
* **Corporate Identification Number (CIN):** `U46620MH2024PTC434399` (Inc. October 30, 2024)
* **Registered Office:** 204, Neopolis, Kavesar, Waghbil, Ghodbunder Road, Thane, Maharashtra – 400615, India
* **Leadership Experience:** Directors have 10+ years of operational & global supply chain experience
* **Global Corridors:** Domestic Pan-India, United Kingdom, United States, European Union, Africa, Middle East, China, Southeast Asia

---

## 📦 Core Commodity Desks

1. **Industrial Metals & Minerals:** Copper Cathodes (Grade A 99.99% Cu), Copper Ore / Concentrates, Bauxite, Industrial Machinery.
2. **Energy & Petroleum Products:** EN590 Ultra-Low Sulphur Diesel (10 ppm), Jet Fuel A1 (ASTM D1655), LNG, Bitumen.
3. **Precious Metals:** Gold Dore Bars (Assay-verified, bonded refinery delivery), Bullion.
4. **Agricultural Commodities:** Refined Cane Sugar (ICUMSA 45), Non-GMO Grains, Pulses, Edible Oils in bulk.

---

## 📚 Architectural & Design Documentation

Comprehensive technical documentation is prepared in the [`docs/`](./docs) directory:

1. [`01_PROJECT_OVERVIEW_AND_SRS.md`](./docs/01_PROJECT_OVERVIEW_AND_SRS.md): Product Requirements Document, Business Model, 4 Commodity Verticals, and User Personas.
2. [`02_TECHNICAL_ARCHITECTURE_AND_STACK.md`](./docs/02_TECHNICAL_ARCHITECTURE_AND_STACK.md): Fullstack Next.js/React/Node.js Architecture, API Routes, Zod Schemas, and Email/WhatsApp integration.
3. [`03_UI_UX_DESIGN_AND_SITEMAP.md`](./docs/03_UI_UX_DESIGN_AND_SITEMAP.md): Brand Identity, Color Palette (Sovereign Navy & Commodity Gold), Sitemap, Page Layouts, and Mobile responsiveness.
4. [`04_DOCKER_CONTAINERIZATION_AND_DEVOPS.md`](./docs/04_DOCKER_CONTAINERIZATION_AND_DEVOPS.md): Multi-stage Dockerfile (Alpine), Docker Compose, Nginx SSL reverse proxy, and operational runbook.
5. [`05_GIT_WORKFLOW_AND_IMPLEMENTATION_ROADMAP.md`](./docs/05_GIT_WORKFLOW_AND_IMPLEMENTATION_ROADMAP.md): Phased execution roadmap, branching strategy, commit conventions, and Git push plan.

---

## 🚀 Quick Start (Docker Orchestration)

### Prerequisites
* Docker Engine 24.0+
* Docker Compose v2+

### Running via Docker
```bash
# 1. Clone repository
git clone https://github.com/sahilleolense-lab/bhoovarah-impex.git
cd bhoovarah-impex

# 2. Configure environment
cp .env.example .env

# 3. Build and launch container in background
docker compose up -d --build

# 4. Verify health check
curl http://localhost:3000/api/health
```

The platform will be live at `http://localhost:3000`.
