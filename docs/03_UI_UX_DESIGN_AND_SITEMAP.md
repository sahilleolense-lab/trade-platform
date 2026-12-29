# Bhoovarah Impex Pvt Ltd — UI/UX Design System & Sitemap Specification

**Document Reference:** `BHOOVARAH-UIUX-003`  
**Brand Aesthetic:** Institutional B2B Commodity Trading & Sourcing Firm  
**Color Mood:** Deep Sovereign Navy, Refined Commodity Gold, Crisp Slate White  
**Version:** 1.0.0  

---

## 1. Visual Identity & Design System

### 1.1 Brand Color Palette

The color system is engineered to project institutional trust, global scale, and commodity authenticity:

```css
:root {
  /* Primary Sovereign Navy - Authority, Stability, Maritime Trade */
  --color-primary-950: #060d17;
  --color-primary-900: #0A192F;
  --color-primary-800: #112240;
  --color-primary-700: #1d3557;

  /* Accent Commodity Gold & Bronze - Precious Metals, Petroleum, Excellence */
  --color-accent-gold-500: #D4AF37;
  --color-accent-gold-600: #C5A059;
  --color-accent-bronze:   #A3704C;
  --color-accent-copper:   #B87333;

  /* Neutral Surface & Backgrounds */
  --color-slate-50:  #F8FAFC;
  --color-slate-100: #F1F5F9;
  --color-slate-200: #E2E8F0;
  --color-slate-700: #334155;
  --color-slate-900: #0F172A;

  /* Status Colors */
  --color-success: #10B981;
  --color-warning: #F59E0B;
  --color-info:    #3B82F6;
}
```

### 1.2 Typography System

* **Display & Heading Font:** `Cinzel` or `Outfit` — clean, stately, commanding architectural presence suited for international trade and corporate governance.
* **Body & Technical Specs Font:** `Inter` or `Plus Jakarta Sans` — high legibility across numerical data, specifications tables, Incoterms, and legal disclaimers.
* **Monospace Font:** `JetBrains Mono` — utilized for CIN numbers, HS codes, purity percentages (e.g. `99.99% Cu`), and Incoterm tags (`CIF`, `FOB`, `DLC`).

---

## 2. Complete Sitemap & Page Layouts

```
                                  [ Global Navigation Bar ]
                                              │
    ┌──────────┬──────────────┬───────────────┼───────────────┬──────────────┬──────────┐
    ▼          ▼              ▼               ▼               ▼              ▼          ▼
[ Home ]   [ About ]   [ Commodities ] [ Trade Desk ]  [ Compliance ] [ Contact ] [ RFQ ]
 (Hero,     (Heritage,  (Metals, Fuel,  (6-Step Trade   (KYC, Sanctions (Thane HQ,  (Dynamic
  Pillars,   Directors,  Agri, Minerals, Facilitation,   & AML Policy,   Map, WA,   Order
  Markets)   CIN Info)   Spec Sheets)    Instruments)    Checklists)     Direct)    Engine)
```

---

## 3. Page-by-Page Specifications

### 3.1 Home Page (`/`)
* **Header / Top Bar:**
  * Quick contact: Thane, Maharashtra, India | WhatsApp Trade Desk Link | Registered CIN: `U46620MH2024PTC434399`.
  * Navigation links: About Us, Commodities, Trade Process, Compliance & KYC, Contact.
  * Primary Action: High-visibility *"Submit Trade RFQ"* button with golden accent.
* **Hero Section:**
  * Headline: *"Connecting Global Commodity Supply with Institutional Demand."*
  * Subheading: *"Bhoovarah Impex Private Limited facilitates cross-border trading across Industrial Metals, Energy, Precious Metals, and Agricultural commodities with direct counterparty verification and transparent execution."*
  * Tagline Callout: **"Sourcing Simplified"**
  * Primary Call-to-Actions:
    * `[ Submit Trade RFQ ]` (triggers dynamic quotation modal)
    * `[ WhatsApp Trade Desk ]` (instant chat trigger with live availability badge)
    * `[ Explore Commodities ]` (anchor scroll to catalogue)
* **Corporate Highlights & Value Pillars:**
  * **Direct Buyer & Seller Connections:** Eliminating unverified broker chains.
  * **Clean & Clear Transactions:** Transparent contract terms, verified banking procedures (DLC/SBLC).
  * **End-to-End Trade Facilitation:** Sourcing, commercial negotiation, SGS inspection, and logistics coordination.
  * **10+ Years Operational Heritage:** Backed by director leadership across international supply chains.
* **Featured Commodity Desks:**
  * 4 interactive feature cards with high-definition imagery and key specs:
    1. **Metals & Minerals:** Copper Cathodes 99.99%, Copper Ore & Concentrates.
    2. **Energy & Petroleum:** EN590 Diesel 10ppm, Jet Fuel A1, LNG.
    3. **Precious Metals:** Gold Dore Bars, assay verification protocols.
    4. **Agricultural Commodities:** Sugar ICUMSA 45, Non-GMO Grains & Edible Oils.
* **Interactive 6-Step Facilitation Roadmap:**
  * Visual progress tracker displaying the journey from `LOI` to `SGS Inspection` to `Port Delivery`.
* **Global Trade Corridors (Interactive Map / Grid):**
  * Displays active trading hubs: Domestic Pan-India, Africa (Mining concessions), Middle East (Energy & Hubs), Europe, United Kingdom, USA, China, Southeast Asia.
* **Trust & Verification Banner:**
  * Stating compliance with international ICC rules (Incoterms 2020, UCP 600 for Letters of Credit).

### 3.2 About Us (`/about`)
* **Company Profile:** Detailed narrative of Bhoovarah Impex Private Limited, incorporated under the Ministry of Corporate Affairs, Maharashtra, India.
* **The Strategic Need We Solve:**
  * Overcoming fragmented global commodity markets.
  * Alleviating trust and counterparty verification challenges.
  * Navigating complex international banking instruments and logistics.
* **Leadership & Heritage:** Highlighting the founders and directors with 10+ years of operational experience in sourcing, maritime logistics, and trade execution.
* **Corporate Mission & Vision:**
  * *Mission:* To provide international manufacturers, refineries, and traders with a direct, transparent, and legally sound commodity sourcing conduit.
  * *Vision:* To become the trusted trading partner of choice for institutional cross-border commodity flows.
* **Core Values:** Absolute Integrity, Transparency in Terms, Verification-First Mindset, Swift Execution.

### 3.3 Commodities Catalogue (`/commodities` & `/commodities/[slug]`)
* **Category Filter Bar:** `All Commodities` | `Industrial Metals & Minerals` | `Energy & Petroleum` | `Precious Metals` | `Agricultural Commodities`.
* **Product Card Specifications:**
  * Commodity Title and Grade (e.g., *Copper Cathodes Grade A 99.99%*).
  * Standard Specifications Summary (Origin, Packing, Minimum Order Quantity, Typical Delivery Terms).
  * Action buttons:
    * `[ Download Technical Spec Sheet (PDF) ]`
    * `[ Request Quotation / RFQ ]` (opens modal with pre-selected item)
    * `[ Inquire via WhatsApp ]`

### 3.4 Trade Desk & Facilitation (`/trade-process`)
* **Step-by-step Institutional Procedure:**
  1. **Requirement Definition (LOI / ICPO):** Buyer submits formal request with company profile.
  2. **Soft Offer / FCO:** Seller / Bhoovarah issues Full Corporate Offer with specification and pricing formula.
  3. **Verification & Due Diligence:** Exchange of corporate documentation and banking coordinates.
  4. **Sales & Purchase Agreement (SPA):** Bilateral agreement with designated dispute jurisdiction.
  5. **Financial Instrument Issuance:** Buyer's top-tier bank issues DLC/SBLC to seller's fiduciary bank.
  6. **Inspection & Cargo Delivery:** Independent inspection by SGS or Alex Stewart at loading port; title transfer upon settlement.
* **Accepted Financial & Trade Instruments:** Clear guide on Documentary Letters of Credit (UCP 600), Standby Letters of Credit (ISP98), and Performance Guarantees.

### 3.5 Compliance & KYC Portal (`/compliance`)
* **KYC Documentation Guidelines:**
  * Certificate of Incorporation and Business License.
  * Company Profile and Authorized Signatory Identification (Passport).
  * Bank Comfort Letter (BCL) or Proof of Funds (POF) for major allocations.
  * Non-Circumvention, Non-Disclosure Agreement (NCNDA) commitments.
* **Sanctions & AML Policy:** Affirmation of strict adherence to international anti-money laundering regulations and sanction lists (OFAC, UN Security Council).

### 3.6 Contact & Trade Desk (`/contact`)
* **Head Office Details:**
  * Address: 204, Neopolis, Kavesar, Waghbil, Ghodbunder Road, Thane, Maharashtra – 400615, India.
  * Interactive Google Maps location.
  * Official Email addresses for Inquiries, Operations, and Compliance.
* **Dual-Channel Engagement:**
  * Left Column: Detailed interactive RFQ & Inquiry submission form.
  * Right Column: Direct WhatsApp Trade Desk card with instant click-to-chat QR code & button for mobile / desktop.

---

## 4. Mobile & Responsive Layout Principles

* **Touch-Friendly Controls:** All interactive targets have minimum 48px touch bounding boxes.
* **Persistent Mobile Action Bar:** On mobile screens (< 768px), a fixed bottom bar provides instant 1-tap access to:
  * `[ WhatsApp Desk ]`
  * `[ Quick RFQ ]`
  * `[ Call Office ]`
* **Fluid Data Tables:** Specification tables automatically transition into clean stacked key-value cards on narrow screens.
