# Clinical Trial Study Planner

> A modern, interactive React-based dashboard for planning and managing multi-country clinical trial studies. Built for pharmaceutical study planners to allocate sites across countries, manage recruitment constraints, and visualize site locations on interactive maps.

---

## Getting Started

### Prerequisites

- **Node.js** ≥ 18.x
- **npm** ≥ 9.x

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd StudyHub

# Install dependencies
npm install --legacy-peer-deps
```

### Development Server

```bash
npm run dev
```

The app will start on `http://localhost:5173` (or the next available port).

### Production Build

```bash
npm run build
```

The optimized output will be in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

### Linting

```bash
npm run lint
```



## Features

### Country Management
- **Scenario Highlights** — Real-time KPI cards showing recruitment rate, country count, total sites, patient range, and latest LPFV date
- **Dynamic Allocation Engine** — Weighted site allocation based on recruitment rate with configurable constraints (max sites, min patients per country)
- **AG Grid Data Table** — Sortable, resizable columns with custom cell renderers for country flags, metric pairs, timeline progress bars, and action buttons
- **Row Pinning** — Pin important countries to the top of the table for quick reference
- **Row Highlighting** — Click rows to highlight them; scenario highlights recalculate based on the selected subset
- **Country Deletion** — Remove countries from the allocation with confirmation dialog
- **Constraint Editing** — Toggle an inline panel to adjust max sites and minimum patients per country
- **Calculate Allocation** — Re-run the allocation algorithm on demand with timestamp tracking

### Site Selection
- **Country-Scoped Browsing** — Filter sites by country using a custom dropdown with click-outside-to-close behavior
- **Interactive Map View** — Highcharts MapPoint series on OpenStreetMap tiles with zoom, pan, and rich tooltips
- **List View Toggle** — Switch between map and card list layouts
- **Search** — Real-time text search across site name, city, and state
- **Filter Chips** — Bookmarked, Site Type, Therapeutic Areas, Sponsors, Site Metrics, Trial Names
- **Site Cards** — Compact cards showing site ID, name, address, type, trial count, enrollment metrics
- **Bookmark Sorting** — Bookmarked sites are automatically sorted to the top

### Layout & Navigation
- **Collapsible Sidebar** — Smooth expand/collapse with animated icon transitions
- **Nested Navigation** — Hierarchical sidebar with collapsible study outline sub-links
- **React Router** — Client-side routing with automatic redirect from `/` to `/country`
- **URL-Driven State** — Site page reads the active country from `?country=` search params

---

## Project Structure

```
/StudyHub
├── index.html                          # HTML entry point
├── package.json                        # Dependencies & scripts
├── vite.config.js                      # Vite build configuration
├── eslint.config.js                    # ESLint flat config (v9)
├── screenshots/                        # Application screenshots
│   ├── country-dashboard.png
│   ├── edit-constraints.png
│   ├── site-selection-map.png
│   ├── site-selection-list.png
│   └── sidebar-collapsed.png
│
└── src/
    ├── main.jsx                        # React DOM root mount
    ├── App.jsx                         # Router setup & route definitions
    ├── App.css                         # App-level component styles
    ├── index.css                       # Global design system & styles
    │
    ├── app/                            # Page-level modules
    │   ├── country/
    │   │   ├── page.jsx                # Country dashboard page
    │   │   └── components/
    │   │       ├── CountryTable.jsx     # AG Grid country table
    │   │       └── CountryTable.css     # AG Grid theme overrides
    │   │
    │   └── site/
    │       ├── page.jsx                # Site selection page
    │       └── components/
    │           ├── SiteMap.jsx          # Highcharts map component
    │           ├── SiteList.jsx         # Site card list container
    │           └── SiteCard.jsx         # Individual site card
    │
    ├── components/                     # Shared UI components
    │   ├── Common/
    │   │   ├── Button.jsx              # Polymorphic button (primary/ghost)
    │   │   ├── Card.jsx                # Section card wrapper
    │   │   └── Table.jsx               # Generic HTML table
    │   │
    │   └── Layout/
    │       └── AppLayout.jsx           # Sidebar + main content shell
    │
    ├── data/                           # Static JSON datasets
    │   ├── countries.json              # 25 countries with trial metadata
    │   └── sites.json                  # ~150+ clinical site records
    │
    ├── services/                       # Data access layer
    │   ├── countryService.js           # Async country data provider
    │   └── siteService.js              # Async site data provider
    │
    ├── store/                          # Custom React hooks (state management)
    │   ├── useCountryStore.js          # Country allocation logic & state
    │   └── useSiteStore.js             # Site filtering, search & selection
    │
    ├── utils/                          # Shared utility functions
    │   ├── helpers.js                  # formatPercent, clamp, paginate, sortBy, uniqueValues
    │   └── mapData.js                  # GeoJSON feature collection for country boundaries
    │
    └── assets/                         # Static assets
        ├── hero.png
        ├── react.svg
        └── vite.svg
```

---

## Architecture

### State Management

The app uses **custom React hooks** as lightweight stores instead of external state management libraries:

| Store | Purpose |
|-------|---------|
| `useCountryStore` | Manages country list, allocation constraints, pinned/selected rows, and computes derived allocation metrics (sites, patients, timelines, LPFV dates) |
| `useSiteStore` | Manages site data for a given country — filtering, search, selection, view mode, bookmark sorting, and active site tracking |

### Data Flow

```
JSON Data (countries.json / sites.json)
    ↓
Services (countryService / siteService)
    ↓  structuredClone() for immutable copies
Custom Hooks (useCountryStore / useSiteStore)
    ↓  useMemo for derived state
Page Components (CountryPage / SitePage)
    ↓  props
Feature Components (CountryTable / SiteMap / SiteList)
```

### Allocation Algorithm

The country allocation engine in `useCountryStore` works as follows:

1. **Filter** — Only countries marked `included` and meeting `minPatientsPerCountry` are eligible
2. **Weight** — Each country's recruitment rate is divided by total recruitment to get a proportional weight
3. **Allocate Sites** — Weighted sites are scaled to `maxSites`, clamped between 1–6 per country
4. **Compute Metrics** — Expected patients, patients per site, estimated timeline, LPFV date, and progress percentage are derived for each row
5. **Aggregate** — Scenario-level KPIs are computed from the active (or highlighted) row subset

---

## Tech Stack

| Category | Technology | Version |
|----------|-----------|---------|
| **Framework** | React | 19.2.4 |
| **Build Tool** | Vite | 8.0.4 |
| **Routing** | React Router DOM | 7.14.1 |
| **Data Grid** | AG Grid (Community) | 35.2.1 |
| **Charts / Maps** | Highcharts + TiledWebMap module | 12.6.0 |
| **Icons** | React Icons (Fi, Io, Ai, Pi, Ci, Tb, Lu, Rx, Md, Fa) | 5.6.0 |
| **Country Flags** | react-country-flag | 3.1.0 |

---

## Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `vite` | Start the Vite development server with HMR |
| `build` | `vite build` | Create an optimized production build |
| `preview` | `vite preview` | Serve the production build locally |

---

## Data Models

### Country Schema (`countries.json`)

```json
{
  "id": 1,
  "country": "Argentina",
  "code": "AR",
  "startupMonths": 10.39,
  "recruitmentRate": 0.51,
  "patients": 371,
  "timeline": 7.97,
  "included": true,
  "priority": true
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | number | Unique country identifier |
| `country` | string | Country name |
| `code` | string | ISO 3166-1 alpha-2 code (used for flag rendering) |
| `startupMonths` | number | Estimated country startup time in months |
| `recruitmentRate` | number | Patients per site per month |
| `patients` | number | Current patient count |
| `timeline` | number | Base estimated timeline in months |
| `included` | boolean | Whether the country is included in allocation |
| `priority` | boolean | Whether the country is flagged as priority |

### Site Schema (`sites.json`)

| Field | Type | Description |
|-------|------|-------------|
| `id` | number | Unique site identifier |
| `name` | string | Clinical site name |
| `country` | string | Country the site belongs to |
| `city` | string | City name |
| `state` | string | State / province |
| `address` | string | Street address |
| `lat` | number | Latitude coordinate |
| `lng` | number | Longitude coordinate |
| `siteType` | string | Hospital, Research Hospital, Clinic, etc. |
| `therapeuticArea` | string | Oncology, Cardiology, Neurology, etc. |
| `sponsor` | string | Sponsoring organization |
| `trialCount` | number | Number of active trials |
| `trialNameCount` | number | Number of NN trials |
| `avgPatientsEnrollment` | number | Average patients enrolled |
| `siteScore` | number | Composite site quality score |
| `bookmarked` | boolean | Whether the site is bookmarked |

---

## Design System

The application uses a custom CSS design system defined in `index.css` with:

- **Color Palette** — Blue-dominant professional theme (`#1d4ed8` primary, `#0f172a` text, `#f7f9fc` background)
- **Typography** — Segoe UI system font stack
- **Spacing** — Consistent 8px-based spacing scale
- **Border Radius** — 6–14px range for cards, buttons, and inputs
- **Shadows** — Subtle elevation via `box-shadow` with blue-tinted rgba values
- **Transitions** — 200ms ease transitions on interactive elements
- **AG Grid Theme** — Custom Alpine theme overrides for header colors, row hover, pinned row styling, and cell borders

---
---

## Screenshots

### Country Allocation Dashboard

The primary workspace showing scenario highlights (Recruitment Rate, Countries, Sites, Patients, LPFV), allocation constraints, and a sortable AG Grid table with all enrolled countries.

![Country Dashboard](screenshots/country-dashboard.png)

### Site Selection — Map View

Drill into any country to explore individual clinical sites plotted on an interactive OpenStreetMap-powered Highcharts map. Sites are color-coded by selection and hover state.

![Site Selection Map](screenshots/site-selection-map.png)

### Site Selection — List View

Toggle between map and list views. The list view shows detailed site cards with metadata — site type, trial count, average patient enrollment, and NN trial count.

![Site Selection List](screenshots/site-selection-list.png)

---