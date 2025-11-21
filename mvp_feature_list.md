### Taybcompta: MVP Feature List

This document outlines the core features required for the Minimum Viable Product (MVP) launch of Taybcompta. The focus is on delivering a flawless company formation experience and immediate post-formation value.

---

#### **SECTION 1: LANDING & CORE UI/UX**

*   **Visuals & Aesthetics:**
    *   **Animated Gradient Background:** A high-performance, animated gradient (Midnight Blue, Moroccan Teal, Violet) will serve as the primary background.
    *   **Glassmorphism Panels:** All UI panels (forms, cards, modals) will use the frosted glass effect (`backdrop-filter: blur`).
    *   **Depth & Layering:** Panels will feature subtle drop shadows and 1px glowing inner borders (`rgba(255,255,255,0.1)`) for a spatial feel.
    *   **Accent Colors:** Use Electric Neon Blue for primary CTAs, Warm Amber for pending states, and Soft Emerald for success states.
    *   **Typography:** Implement a clean, sans-serif font (Inter) with a clear typographic scale for headings and body text.
*   **Landing Page:**
    *   **Hero Section:** Animated gradient background with the headline: "Start your Moroccan Company. From Anywhere. Today."
    *   **Magic Input Field:** A single, centered, glowing input field for the desired company name to initiate the onboarding flow.
    *   **Persona Toggle:** A "Foreigner" vs. "Local" toggle that dynamically adapts the subsequent user flow.
*   **Micro-interactions & Animations:**
    *   **Hover States:** Bento Grid cards and interactive elements will lift and brighten on hover (`scale: 1.02x`).
    *   **Page Transitions:** Implement smooth, shared-element transitions between pages/steps (using Framer Motion).
    *   **Loading States:** Use shimmering "Skeleton Screens" instead of traditional spinners during data fetching.

---

#### **SECTION 2: COMPANY FORMATION WIZARD**

*   **OMPIC Name Check Simulation:**
    *   Input for company name search.
    *   A "scanning" animation (pulsing radar) to reduce wait-time anxiety.
    *   Display a "reservation" message, turning the asynchronous check into a premium service promise.
*   **Split-Screen Layout:**
    *   **Left Panel (Input):** A "one question at a time" form (Typeform style) for all required information (shareholders, capital, address, etc.).
    *   **Right Panel (Live Preview):** A 2D rendering of the legal statutes ("Statuts") that updates in real-time as the user inputs their information.
*   **Dynamic Flow Adaptation:**
    *   **Foreigner Flow:** Include extra tooltips and explanatory text in plain English/French for local concepts (e.g., "Certificat Négatif").
    *   **Local Flow:** Use standard local terminology (e.g., CNSS, Patente) and streamline steps for users familiar with the process.
*   **Gamification & Progress:**
    *   **Apple Fitness-Style Progress Ring:** A circular progress indicator that visually closes as the user completes the required steps of the wizard.
    *   Clear step indicators (e.g., "Step 1 of 6").
*   **Document Upload:**
    *   A secure interface for uploading required documents (e.g., passport copies).

---

#### **SECTION 3: CLIENT DASHBOARD (FOUNDATIONAL MVP)**

*   **Layout:**
    *   A "Bento Grid" layout for a modular, "Mission Control" feel.
*   **Core Dashboard Cards (MVP):**
    *   **Document Vault (Tall Card):**
        *   Glass icons representing core company documents (RC, Patente, IF).
        *   Clicking an icon opens the document in a clean, "Light" modal viewer.
        *   A clear "Download" option for each document.
    *   **Compliance Tracker (Square Card):**
        *   A visual countdown to the next critical tax deadline (e.g., VAT declaration).
        *   The card's border will glow amber or red to indicate urgency as the deadline approaches.
    *   **"Ask an Expert" (Action Card):**
        *   An integrated, non-modal chat interface for direct communication with a Taybcompta expert.
        *   The feature will be complimentary for new formations.
*   **User Account & Settings:**
    *   Secure user login and authentication.
    *   A simple page for users to view and manage their account details (name, email, password).
