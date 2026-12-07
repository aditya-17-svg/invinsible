# INVISIBLE — Community Inclusion Map & Tested Community Module

> *"One world. No one invisible."*

Frontend implementation for the **Community Mapping & Quality Assurance Engineer** role of **INVISIBLE**. Built to run standalone with realistic mock data + `localStorage` persistence, and ready to connect to your teammate's backend via `VITE_API_BASE_URL`.

## Core Capabilities Implemented
1. **Community Inclusion Map (`src/components/InclusionMap.tsx`)**: Interactive Leaflet neighborhood map powered by **Free Map APIs** (**CartoDB Voyager**, **OpenStreetMap**, **CartoDB Light**) out of the box—with optional **Google Maps JS API (Free Tier)** switching via `VITE_GOOGLE_MAPS_API_KEY` or the in-app **Connect Google Key** button.
2. **Real-Time 6-Language Translation (`src/i18n/`)**: Instant whole-page switching across **English, Deutsch, हिन्दी (Hindi), Español, Türkçe, and Українська** from either the Header language picker or the Filter Bar language selector.
3. **Privacy-by-Design $k$-Anonymity Engine (`src/utils/gapEngine.ts`)**: Enforces `K_ANONYMITY_THRESHOLD = 5`. Neighborhoods with fewer than 5 anonymous signals (e.g., *Untergiesing*) mask exact counts and category breakdowns.
4. **Neighborhood Gap Insights & Anonymous Signals (`src/components/ZoneInsightDrawer.tsx`)**: Shows demand vs. supply, unmet need breakdown, session-rate-limited `+1` anonymous need signals, and an Organization/NGO workflow to **Propose Activity to Close Gap**.
5. **Community & Event Discovery (`src/components/DiscoveryPanel.tsx`, `src/components/FilterBar.tsx`)**: Search and filter by support need, language, format, accessibility flags, and high-gap zones, with **Anonymous RSVP** (pseudonym alias) and AI Matching badges.
6. **Accessibility-First Controls (`src/components/AccessibleListView.tsx`, `src/components/Header.tsx`)**: One-click **Accessible List** table view (100% keyboard/screen-reader parity with the map), **Large Text**, **High Contrast**, and skip-to-content link.
7. **Safety, Moderation & Feedback Workflows (`ReportModal`, `FeedbackModal`, `SafetyCenterDrawer`, `CrisisHelpModal`)**: Safety reporting with automatic quarantine at 2+ unresolved reports, moderation triage queue, post-activity welcoming checks, and an Urgent/Crisis Support resource dialog.

## Quick Start (No `npm` Preview Also Included!)

- **Zero-setup browser preview:** Double-click [`preview.html`](./preview.html) to open the live Free OpenStreetMap/CartoDB map + real-time 6-language UI directly in Chrome or Edge.
- **Full Vite/React app:**

```powershell
# 1. Install dependencies
npm.cmd install

# 2. Run automated tests (unit + 7 user journeys + axe-core WCAG audit)
npm.cmd test

# 3. Start local dev server
npm.cmd run dev

# 4. Typecheck & build production bundle
npm.cmd run build
```

## Connecting Your Teammate's Backend & Optional Google Maps Key
Create a `.env` file in the project root (see [`.env.example`](./.env.example)):

```env
VITE_API_BASE_URL=http://localhost:4000
# Optional: leave blank to use free OpenStreetMap / CartoDB maps
VITE_GOOGLE_MAPS_API_KEY=
```

When `VITE_API_BASE_URL` is set, [`src/services/communityApi.ts`](./src/services/communityApi.ts) automatically sends requests to the REST endpoints documented in [`API_CONTRACT.md`](./API_CONTRACT.md).
