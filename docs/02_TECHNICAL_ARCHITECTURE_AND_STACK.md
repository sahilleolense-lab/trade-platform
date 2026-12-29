# Bhoovarah Impex Pvt Ltd — Technical Architecture & Stack Specification

**Document Reference:** `BHOOVARAH-ARCH-002`  
**Architecture Style:** Modular Full-Stack Modern Web Platform & Micro-service Ready API  
**Target Runtimes:** Node.js 20 LTS (Alpine Linux Container)  
**Version:** 1.0.0  

---

## 1. High-Level Architectural Diagram

```
                                  [ Global Clients & Buyers ]
                                  (Desktop / Tablet / Mobile)
                                               │
                                       HTTPS (Port 443)
                                               ▼
                              ┌──────────────────────────────────┐
                              │     Docker Container / Nginx      │
                              │   SSL Termination & Rate Limit   │
                              └────────────────┬─────────────────┘
                                               │
                                               ▼
                             ┌───────────────────────────────────┐
                             │       Next.js 14/15 Fullstack     │
                             │        Node.js 20 LTS Engine      │
                             ├─────────────────┬─────────────────┤
                             │   React Server  │   API Route     │
                             │    Components   │    Handlers     │
                             │  (Tailwind CSS) │  (Node Engine)  │
                             └────────┬────────┴────────┬────────┘
                                      │                 │
         ┌────────────────────────────┼─────────────────┼────────────────────────────┐
         ▼                            ▼                 ▼                            ▼
┌─────────────────┐          ┌─────────────────┐ ┌───────────────┐          ┌─────────────────┐
│   Static Pages  │          │   RFQ Engine    │ │ Notification  │          │  Data Layer     │
│  & Commodity    │          │  Zod Validation │ │     Engine    │          │  Prisma ORM     │
│   Catalog SSR   │          │  Payload Format │ │  (Nodemailer) │          │ (SQLite / Postg)│
└─────────────────┘          └─────────────────┘ └───────┬───────┘          └─────────────────┘
                                                         │
                                        ┌────────────────┴────────────────┐
                                        ▼                                 ▼
                             [ SMTP Server / Mailer ]           [ WhatsApp API / Deep-Link ]
                           (Directors: Sales & Support)           (Instant Trading Desk)
```

---

## 2. Technology Stack Selection & Rationale

| Layer | Chosen Technology | Version | Engineering Rationale |
|---|---|---|---|
| **Runtime Environment** | Node.js | v20 LTS | Long-term support, enterprise stability, fast async I/O for high-throughput RFQ handling. |
| **Framework** | Next.js (App Router) | v14 / v15 | Zero-overhead unified frontend and backend; Server-Side Rendering (SSR) for global SEO; React Server Components for near-zero client bundle size. |
| **Frontend UI Library** | React | v18 / v19 | Industry-standard declarative component architecture with TypeScript strict type-checking. |
| **Styling & Design System** | Tailwind CSS + CSS Variables | v3.4+ | Utility-first, zero runtime CSS overhead, dark/light theme support, custom corporate color tokens (Navy/Bronze/Gold/Slate). |
| **UI Component Primitives**| Radix UI / Shadcn UI | Latest | Unstyled, fully accessible (WAI-ARIA compliant), keyboard navigatable interactive elements (Modals, Selects, Drawers, Tabs). |
| **Icons & Visuals** | Lucide React | Latest | Clean, consistent, lightweight SVG icon suite suited for industrial and trading interfaces. |
| **Animation Engine** | Framer Motion | Latest | Subtle, professional institutional interactions (fade-ins, progress bars, interactive trade flow). |
| **Form Management & Schema** | React Hook Form + Zod | Latest | Strongly-typed schema validation, zero-lag client validation, server-side payload safety. |
| **Data Persistence** | Prisma ORM + SQLite / PostgreSQL | Latest | Flexible ORM; SQLite enables zero-dependency instant startup in Docker, with seamless migration to Postgres when scaling. |
| **Email Dispatch Engine** | Nodemailer | Latest | Flexible SMTP client supporting enterprise Google Workspace, Microsoft 365, or transactional relays (SendGrid, Resend, Amazon SES). |
| **Containerization** | Docker & Docker Compose | Multi-stage | Single artifact build, deterministic cross-platform deployment, resource-capped runtime. |

---

## 3. Directory & Codebase Organization

The project will follow a clean, maintainable modular structure:

```
bhoovarah-impex/
├── .github/                      # CI/CD workflows (Linting, Docker Build, Healthcheck)
├── docs/                         # System architecture & specification documents
│   ├── 01_PROJECT_OVERVIEW_AND_SRS.md
│   ├── 02_TECHNICAL_ARCHITECTURE_AND_STACK.md
│   ├── 03_UI_UX_DESIGN_AND_SITEMAP.md
│   ├── 04_DOCKER_CONTAINERIZATION_AND_DEVOPS.md
│   └── 05_GIT_WORKFLOW_AND_IMPLEMENTATION_ROADMAP.md
├── docker/                       # Docker build artifacts
│   ├── Dockerfile
│   ├── Dockerfile.dev
│   ├── .dockerignore
│   └── docker-compose.yml
├── prisma/                       # Database schema and migrations
│   ├── schema.prisma
│   └── seed.ts
├── public/                       # Static public assets
│   ├── images/
│   │   ├── commodities/          # Metals, Energy, Agri, Minerals photography
│   │   ├── hero/                 # Institutional trade banners
│   │   └── certificates/         # Compliance badges & logos
│   ├── brand/                    # Bhoovarah Impex logos (SVG/PNG)
│   ├── documents/                # Sample spec sheets & company profile PDF
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── layout.tsx            # Global Root Layout (Header, Footer, Floating WhatsApp)
│   │   ├── page.tsx              # Home Page
│   │   ├── about/page.tsx        # Company Profile, Leadership & Story
│   │   ├── commodities/
│   │   │   ├── page.tsx          # Full Catalog & Filter Engine
│   │   │   └── [slug]/page.tsx   # Detailed Commodity Spec Page
│   │   ├── trade-process/page.tsx# 6-Step Facilitation & Sourcing Protocol
│   │   ├── compliance/page.tsx   # KYC, AML & Sanctions Policy
│   │   ├── contact/page.tsx      # Dual-channel RFQ & Contact Desk
│   │   └── api/
│   │       ├── rfq/route.ts      # RFQ Submission & Email Dispatch
│   │       ├── contact/route.ts  # General Inquiry Route
│   │       ├── commodities/route.ts # Dynamic Commodity Metadata
│   │       └── health/route.ts   # Docker & K8s Healthcheck Endpoint
│   ├── components/
│   │   ├── layout/               # Header, Footer, MobileNav, WhatsAppButton
│   │   ├── home/                 # HeroBanner, PillarCards, ProcessPreview, GlobalMap
│   │   ├── commodities/          # CommodityCard, SpecTable, FilterBar, RfqModal
│   │   ├── forms/                # RfqForm, ContactForm, FormInput, FileUpload
│   │   └── ui/                   # Button, Card, Badge, Modal, Tabs, Accordion
│   ├── config/                   # Site config, Navigation links, Company constants
│   ├── data/                     # Commodities catalog dataset & specs
│   ├── lib/                      # Utility functions, Prisma client, Mailer
│   └── types/                    # TypeScript interfaces (Commodity, RFQ, Inquiry)
├── .env.example                  # Environment variable blueprint
├── next.config.mjs               # Next.js build & security headers
├── package.json
├── tailwind.config.ts            # Tailwind custom colors & tokens
└── tsconfig.json                 # Strict TypeScript configuration
```

---

## 4. API Endpoints Specification

### 4.1 Request for Quotation (POST `/api/rfq`)
* **Purpose:** Ingests trade inquiries from international counterparties, validates payload structure with Zod, persists record to database, dispatches notification email to operations, and returns pre-formatted WhatsApp continuation payload.
* **Request Schema (Zod):**
  ```typescript
  export const RfqSubmissionSchema = z.object({
    fullName: z.string().min(2, "Full name required"),
    companyName: z.string().min(2, "Company name required"),
    corporateEmail: z.string().email("Valid corporate email required"),
    phoneOrWhatsApp: z.string().min(8, "Valid phone/WhatsApp number required"),
    country: z.string().min(2, "Country required"),
    role: z.enum(["Buyer", "Buyer Mandate", "Seller", "Seller Mandate", "Trader"]),
    commodityCategory: z.enum(["Metals & Minerals", "Energy & Petroleum", "Precious Metals", "Agricultural Commodities"]),
    commodityItem: z.string().min(2, "Commodity name required"),
    volumeMetricTons: z.string().min(1, "Volume required"),
    frequency: z.enum(["Spot Deal", "Monthly Contract (12 Months)", "Trial + Contract"]),
    incoterm: z.enum(["CIF", "FOB", "CFR", "DAP", "Ex-Works"]),
    dischargePort: z.string().min(2, "Destination port required"),
    paymentTerms: z.enum(["DLC (MT700)", "SBLC (MT760)", "LC at Sight", "Escrow", "Other"]),
    inspectionPreference: z.enum(["SGS", "Alex Stewart", "Cotecna", "Bureau Veritas", "Buyer Designated"]),
    targetPriceOrFormula: z.string().optional(),
    additionalNotes: z.string().optional(),
  });
  ```
* **Response Status Codes:**
  * `200 OK`: Submission recorded, confirmation dispatch triggered.
  * `400 Bad Request`: Validation failure with specific field error map.
  * `429 Too Many Requests`: Rate limiter triggered.
  * `500 Internal Error`: Fallback error with support contact link.

### 4.2 Health Check Endpoint (GET `/api/health`)
* **Purpose:** Used by Docker container healthcheck, AWS/GCP load balancers, and uptime monitors.
* **Response:**
  ```json
  {
    "status": "healthy",
    "timestamp": "2026-10-30T11:30:00Z",
    "uptime": 1420.5,
    "environment": "production",
    "version": "1.0.0"
  }
  ```

---

## 5. Security & International Trade Compliance

1. **Security Headers:** Strict Content Security Policy (CSP), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Strict-Transport-Security: max-age=31536000; includeSubDomains`.
2. **Rate Limiting:** IP-based token-bucket rate limiter enforcing max 5 RFQ submissions per 10 minutes per IP address to prevent spamming and automated bot attacks.
3. **CORS:** Locked to designated official domains.
4. **Data Privacy:** GDPR and DPDP Act (India) compliant cookie disclosure and inquiry privacy policy.
