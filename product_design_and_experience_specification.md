### Design Narrative: The First Five Minutes

**00:00 - The Landing: A Portal to Possibility**

Anya, a Parisian entrepreneur, opens her browser to Taybcompta.com. She’s heard whispers of a new, seamless way to launch a business in Morocco. What loads is not a website, but an *environment*. The screen is a canvas of deep midnight blue, slowly shifting into a subtle Moroccan teal. Abstract, soft-edged 3D shapes drift serenely in the background, casting faint, dynamic light. It feels less like a webpage and more like looking through a window into a calm, zero-gravity space.

In the center, floating above the mesmerizing background, is a single piece of frosted glass—a glowing, translucent panel. The headline, in crisp, white SF Pro Display, reads: **"Start your Moroccan Company. From Anywhere. Today."**

Below it, a single input field pulses with a soft, neon blue glow. The placeholder text isn't a suggestion; it's an invitation: *"What is your dream company name?"*

**00:30 - The First Interaction: Instant Engagement**

Curious, Anya types "Atlas Artisans." The moment she starts typing, the world around the input field subtly reacts. The background gradient seems to focus its light on the central panel, making it feel like the system is concentrating on her input.

Just above the input field, a small, elegant toggle appears: **"I am a Foreigner"** vs. **"I am Local."** It defaults to "Foreigner." Anya feels seen. She clicks a glowing blue arrow to proceed.

**01:00 - The OMPIC Check: Anxiety, Transformed**

The central glass panel expands slightly. A message appears: "Let's see if 'Atlas Artisans' is available." A beautiful animation begins. A pulsing radar, composed of fine concentric rings of neon blue light, expands from the center of the screen, simulating a deep scan of a database. The micro-interaction is designed to feel powerful and thorough, not like a frustrating wait.

After two seconds, the result appears on the glass panel: *"We are checking the official registry for 'Atlas Artisans.' This name is likely available. Reserve it now, and our team guarantees a confirmation within 2 hours."* The anxiety of the unknown is replaced by the assurance of a premium, hands-on service. She clicks "Reserve My Name."

**02:00 - The Wizard: Building in Real-Time**

The interface gracefully morphs. The single glass panel recedes and splits into two.

*   **On the left,** a new, larger frosted glass panel takes focus. It asks a single, simple question: "Who are the shareholders?" The design is minimalist, focusing her attention entirely on the task at hand.
*   **On the right,** a stunning visual appears: a live, 2D rendering of her company's legal statutes ("Statuts"). It looks like a high-fidelity document, subtly glowing with an inner white border.

Anya enters her name and email. As she types, she watches in real-time as the corresponding fields on the document to her right fill in with elegant, rendered text. This isn't just a form; it's a creation process. She feels in complete control, watching her company being born.

**03:30 - The Progress Ring: A Dopamine Loop**

At the bottom of the left panel, a circular progress ring, inspired by Apple's Fitness app, begins to fill with a vibrant, electric blue. With each completed step, the ring closes a little further, providing a satisfying sense of accomplishment. The text below it reads "Step 1 of 6: Shareholders." The gamified progress makes the bureaucratic process feel engaging, even addictive.

**04:30 - Context-Aware Guidance**

The next question asks for her residency status. A small, glowing information icon sits next to the field. Hovering over it, a tooltip appears on a small glass shard: *"As a foreign director, you will need to provide a copy of your passport. We will guide you through the process of obtaining a Moroccan residency card (Carte de Séjour) after formation."* The explanation is clear, concise, and anticipates her exact question. The system feels like an intelligent guide, not a dumb form.

**05:00 - A Glimpse of the Future**

She completes the shareholder section. The left panel animates to the next question, and the progress ring closes another segment with a soft, haptic-like pulse. Anya leans back. In just five minutes, she hasn't just filled out a form. She has reserved her company name, started her legal paperwork, and seen it come to life before her eyes. The process, which she dreaded for weeks, now feels effortless, trustworthy, and exhilarating. She is no longer navigating Moroccan bureaucracy; she is being guided through it by a system that feels like magic.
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
### Taybcompta: Technical Architecture Recommendation

This document outlines the recommended technical stack to achieve the hyper-modern, immersive, and trustworthy "VisionOS on the Web" experience for Taybcompta. The choices prioritize developer experience, performance, and the ability to deliver the specified high-fidelity user interface.

---

*   **Framework: Next.js**
    *   **Why:**
        *   **Performance & SEO:** Next.js provides a powerful hybrid approach of Server-Side Rendering (SSR) and Static Site Generation (SSG). This is crucial for the landing page's SEO, ensuring Taybcompta ranks well and loads instantly for new users.
        *   **Developer Experience:** The file-based routing and API routes of Next.js streamline the development process, allowing for the rapid creation of both the frontend and the necessary backend endpoints for the wizard.
        *   **Ecosystem:** It has a mature ecosystem with excellent support for the rest of the recommended stack.

*   **Styling: Tailwind CSS**
    *   **Why:**
        *   **Utility-First Workflow:** Tailwind's utility-first approach is ideal for rapidly building the complex, layered, and precise "Glassmorphism" UI. It avoids the need for writing custom CSS files, keeping the codebase clean and maintainable.
        *   **Just-in-Time (JIT) Engine:** The JIT engine ensures that the final CSS bundle is extremely small and performant, only including the styles that are actually used.
        *   **Customization:** It's highly customizable, allowing us to configure the exact color palette (Midnight Blue, Neon Blue, etc.), spacing, and noise textures required for the design. We can easily define custom `backdrop-filter` utilities.

*   **Animation: Framer Motion**
    *   **Why:**
        *   **Declarative Animations:** Framer Motion provides a simple, declarative API for creating complex animations in React. This is perfect for implementing the specified micro-interactions like cards lifting on hover, shared-element page transitions, and the Apple Fitness-style progress ring.
        *   **Gesture Support:** It has excellent support for gestures, which can be leveraged for future interactive elements.
        *   **Performance:** It's optimized for performance, ensuring that the animations are smooth and don't degrade the user experience.

*   **Backend & Database: Supabase**
    *   **Why:**
        *   **All-in-One Solution:** Supabase provides a powerful, open-source alternative to Firebase, offering a PostgreSQL database, authentication, instant APIs, and storage out of the box.
        *   **PostgreSQL Database:** A robust and scalable SQL database that can handle the structured data of user accounts, company information, and compliance deadlines.
        *   **Authentication:** Built-in, secure user authentication that is easy to integrate with the Next.js frontend.
        *   **Storage:** Secure and scalable storage for user-uploaded documents (passport copies, etc.).
        *   **Realtime Capabilities:** While not a primary MVP feature, its realtime capabilities could be leveraged in the future for features like live chat notifications in the "Ask an Expert" module.

---

#### **Summary of Synergy:**

*   **Next.js** provides the robust application structure.
*   **Tailwind CSS** is used within Next.js components to precisely style the "Glassmorphism" and "Bento Grid" layouts.
*   **Framer Motion** is integrated into the React components to bring the UI to life with fluid animations and micro-interactions.
*   **Supabase** handles all the backend logic, from user sign-ups to storing company formation data, with its client library being easily used within Next.js API routes and server components.

This stack is a modern, powerful, and cohesive choice that directly enables the execution of the Taybcompta product vision.
