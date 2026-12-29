# Bhoovarah Impex Pvt Ltd — Software Requirements Specification (SRS) & PRD

**Document Reference:** `BHOOVARAH-SRS-001`  
**Client:** Bhoovarah Impex Private Limited  
**CIN:** `U46620MH2024PTC434399` (Incorporated October 30, 2024, Maharashtra, India)  
**Registered Office:** 204, Neopolis, Kavesar, Waghbil, Ghodbunder Road, Thane, Maharashtra – 400615, India  
**Tagline:** *"Sourcing Simplified"*  
**Version:** 1.0.0  
**Status:** Approved for Architectural Review  

---

## 1. Executive Summary & Business Context

Bhoovarah Impex Private Limited is an India-based international commodity trading, sourcing, and trade facilitation enterprise. Operating across domestic Indian markets and key global corridors (Africa, Middle East, Europe, United States, China, and Southeast Asia), the company bridges verified producers, refineries, and mines with institutional B2B buyers and manufacturers.

The company functions across three commercial structures:
1. **Trading Principal:** Direct purchase and sale of physical commodities.
2. **Sourcing Partner:** Mandated sourcing of specific grades, volumes, and delivery terms.
3. **Transaction Intermediary / Facilitator:** Commercial negotiation, counterparty verification, contract harmonization (SPA), inspection oversight (SGS / Alex Stewart), and trade settlement facilitation (DLC / SBLC / Escrow).

### Primary Objective of the Digital Platform
Transform the digital presence of Bhoovarah Impex from a basic informational web presence into an **Institutional Cross-Border Trade & Facilitation Desk**. The platform must establish tier-1 corporate credibility, showcase active commodity verticals, provide an automated Request for Quotation (RFQ) engine, and offer streamlined dual-channel communication (direct automated email routing + instant WhatsApp Trade Desk connectivity).

---

## 2. Core Commodity Verticals & Specifications

The platform is architected around four primary commodity trading desks:

```
                            Bhoovarah Impex Portals
                                       │
     ┌──────────────────┬──────────────┴──────────────┬──────────────────┐
     ▼                  ▼                             ▼                  ▼
1. Metals &        2. Energy &                   3. Precious        4. Agricultural
   Minerals           Petroleum                     Metals             Commodities
  • Copper Cathodes  • EN590 Diesel (10 ppm)      • Gold Dore Bars   • Non-GMO Grains
  • Copper Ore       • Jet Fuel A1 / Colonial      • Bullion Bars     • Sugar (ICUMSA 45)
  • Bauxite & Alum     Colonial Grade 54          • Assay Protocols  • Pulses & Spices
  • Industrial Equip • LNG & LPG / Bitumen        • Refinery Links   • Edible Oils
```

### 2.1 Industrial Metals & Minerals
* **Copper Cathodes:** Grade A (Cu purity 99.99% min, LME standard BS EN 1978:1998), non-radioactive, sheets bundled with steel strapping.
* **Copper Ore / Concentrates:** Typical Cu grade 15%–35%, low impurities, sourced from compliant African and South American mining concessions.
* **Industrial Equipment & Minerals:** Mining consumables, ore handling apparatus, heavy industrial plant spares.

### 2.2 Energy & Petroleum Products
* **Ultra-Low Sulphur Diesel (EN590 10 PPM):** Standard Euro 5/6 automotive diesel specifications, CIF/FOB delivery.
* **Aviation Kerosene (Jet Fuel A1):** Standard ASTM D1655 / Def Stan 91-091 specifications.
* **Liquefied Natural Gas (LNG) & Heavy Fuel / Bitumen:** Industrial grade for infrastructure and power generation.

### 2.3 Precious Metals
* **Gold Dore Bars:** Purity 92%+ (22k–24k potential), accompanied by valid export permits, Kimberly-equivalent chain-of-custody documentation, bank-to-bank assay procedures, customs clearance, and delivery to designated bonded refineries.

### 2.4 Agricultural Commodities
* **Refined Cane Sugar (ICUMSA 45):** Food-grade crystal sugar for commercial manufacturers and state distribution.
* **Grains & Pulses:** Milling wheat, yellow maize/corn (animal feed & human consumption), non-GMO soybeans, chickpeas.
* **Edible Oils:** Crude & refined palm oil, sunflower oil, soybean oil in flexitanks and bulk tankers.

---

## 3. User Personas & Target Audiences

| Persona | Role | Key Needs / Objectives | Primary Platform Interaction |
|---|---|---|---|
| **International Buyer** | Procurement Director at Refinery / Industrial Plant | Confirm supplier credibility, review commodity specifications, verify Incoterms (CIF/FOB), submit formal RFQ. | Product Catalogue, Spec Sheet Download, RFQ Form, WhatsApp Desk. |
| **Commodity Supplier / Mine Owner** | Mine concession holder or Refinery Representative | Seek accredited distributor or intermediary with international buying mandate and clear banking mechanisms. | "Sell to Us" / Partnership Portal, KYC Onboarding form. |
| **Trade Intermediary / Mandate** | Broker / Facilitator | Validate Bhoovarah's directness to genuine sellers/buyers, understand procedures (LOI -> FCO -> ICPO -> SPA). | Trade Process Walkthrough, Compliance / KYC page, Direct Contact. |
| **Bhoovarah Trading Desk (Admin)** | Directors & Operations Leads | Receive real-time inquiries, review buyer credentials, dispatch quotes, monitor lead status. | Email Alerts, Admin Inquiry Dashboard, WhatsApp webhook logs. |

---

## 4. Key Functional Requirements

### 4.1 Request for Quotation (RFQ) Engine
* **Dynamic Commodity Selector:** Selecting a commodity vertical automatically customizes required fields (e.g., Purity for Copper/Gold, Sulphur content for Fuel, ICUMSA rating for Sugar).
* **Trade Terms Capture:**
  * Order Volume & Frequency (Spot deal vs. 12-Month Revolving Contract).
  * Incoterms 2020 preference: `CIF` (Cost, Insurance & Freight), `FOB` (Free On Board), `DAP` (Delivered At Place), `CFR`.
  * Preferred Discharge Port & Country.
  * Target Pricing or Market Formula reference (e.g., LME minus discount, Platts index).
  * Payment Instrument Preference: Documentary Letter of Credit (`DLC - MT700`), Standby Letter of Credit (`SBLC - MT760`), Bank Guarantee (`BG`), Escrow.
  * Inspection Agency: `SGS`, `Alex Stewart International`, `Cotecna`, `Bureau Veritas`.
* **Automated Dispatch:**
  * Immediate transactional acknowledgment email to the buyer with tracking reference.
  * Real-time formatted notification email to Bhoovarah directors (`sales@bhoovarahimpex.com` / configured management inbox).
  * Optional 1-click continuation to WhatsApp pre-filled with RFQ summary.

### 4.2 Counterparty KYC & Due Diligence Hub
* Clear outline of required institutional verification documents (Company Incorporation Certificate, Tax Registration / GST / IEC code, Banker's Comfort Letter / BCL, Authorized Signatory Passport).
* Anti-Money Laundering (AML) and Sanctions compliance declaration (OFAC, UN, EU compliance commitments).

### 4.3 Interactive 6-Step Trade Facilitation Workflow
A visual step-by-step interactive roadmap demonstrating transparency:
1. **Inquiry & Requirement Assessment (LOI / RFQ):** Buyer issues Letter of Intent or RFQ.
2. **Commercial Alignment (FCO / Soft Offer):** Bhoovarah issues Full Corporate Offer with pricing and procedures.
3. **Counterparty Due Diligence & KYC:** Exchange of company profiles, banking credentials, and non-disclosure agreements.
4. **Sales & Purchase Agreement (SPA):** Execution of bilateral contract with international legal jurisdiction.
5. **Banking & Financial Collateral:** Buyer opens DLC / SBLC; Seller posts Performance Bond (PB 2%) if applicable.
6. **Inspection, Loading & Settlement:** Third-party inspection (SGS), Bill of Lading (BL) generation, financial settlement against shipping documents.

### 4.4 Direct Dual-Channel Communication Hub
* **WhatsApp Trade Desk:** Prominently accessible floating and embedded widget. Automatically detects selected commodity and pre-populates message:
  * *"Hello Bhoovarah Impex Desk, I would like to enquire about [Commodity Name] for [Volume] MT delivery to [Port]."*
* **Contact & Head Office Verification:** Detailed Thane office location, CIN number verification, direct phone and verified email contacts.

---

## 5. Non-Functional Requirements

* **Performance & Speed:** Target Lighthouse score >= 95 across Performance, Accessibility, Best Practices, and SEO. First Contentful Paint (FCP) < 1.0s, Largest Contentful Paint (LCP) < 1.8s.
* **Device Responsiveness:** 100% fluid responsive design from mobile devices (320px) up to ultra-wide desktop displays (2560px).
* **Security & Data Integrity:**
  * Strict input sanitization with Zod to prevent XSS and SQL/NoSQL injection.
  * Cloudflare / Nginx SSL/TLS termination with modern cipher suites.
  * Rate-limiting on public API endpoints (RFQ submission max 5 per minute per IP) to mitigate spam and DoS.
* **Container Portability:** 100% Docker-based containerization ensuring deterministic, zero-configuration local and production deployments.
