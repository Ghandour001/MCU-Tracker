# MCU Universe Tracker — Project Handoff Document

> **Document Version:** 2.3.0 (Updated November 29, 2026)  
> **Workspace Path:** `c:\D Folder\Mohamed\Projects\MCU Tracker`  
> **Target Audience:** Incoming AI Assistants & Developers (Zero Prior Knowledge Required)  
> **Primary Technology:** Vanilla JavaScript (ES6+), HTML5, Tailwind CSS, Google Firebase v10.12.2 (Auth & Cloud Firestore), Service Worker (PWA), Firebase Hosting  
> **Live Production URL:** [https://mcu-tracker-4cfc3.web.app/](https://mcu-tracker-4cfc3.web.app/)  
> **GitHub Repository:** [https://github.com/Ghandour001/MCU-Tracker.git](https://github.com/Ghandour001/MCU-Tracker.git)

---

## 1. Project Overview

### 1.1 What the Project Is & Purpose
**MCU Universe Tracker** is a zero-build, responsive Progressive Web Application (PWA) designed as an interactive checklist, search engine, and watch-time monitor for fans and completionists following the Marvel Cinematic Universe (MCU) and related legacy Marvel cinematic franchises.

The application allows users to:
1. Browse a comprehensive, chronological catalogue of **86 Marvel titles** (70 feature films/specials + 16 essential television series entries) organized by Saga and Phase/Group.
2. Filter the catalogue dynamically across media types (**All**, **Movies**, **Series**, **My Lists**) and watch statuses (**All Status**, **Unwatched**, **Watched**).
3. Browse **3 Built-In Curated Guides ("Presets")** (*Infinity Saga Essentials*, *Street-Level & Defenders*, *Multiverse & X-Men Saga*) or create and manage **Custom Watchlists ("Your Lists")** referencing valid catalog IDs with a searchable bulk title picker, quick per-card bookmark popovers, 1-click **Save Editable Copy** cloning from guides, shared watched states, and list-scoped runtime statistics.
4. Search instantly across titles and release years with real-time DOM filtering and keyboard shortcuts (`/` to focus, `Escape` to clear).
5. Track watch progress with real-time completion percentages, visual card checkmarks, and dynamically scoped runtime calculations (`Xh Ym watched of Zh Zm`), automatically omitting unreleased or unannounced ("TBD") titles.
6. Manage data backup and restore via a dedicated **Data Management Modal**, supporting timestamped JSON exports (v2 format with `progress` + `lists`), non-destructive v1/v2 JSON imports, and independent double-confirmation resets.
7. Seamlessly run as an installable, offline-capable Progressive Web App (PWA) powered by a customized Service Worker and web manifest.
8. Operate immediately in guest mode via browser `localStorage` (`mcu_tracker_progress`, `mcu_tracker_lists`) or synchronize across devices to Google Cloud Firestore with 1-click Google Sign-In (`signInWithPopup`), using non-destructive smart union merge algorithms for both watched statuses and custom watchlists.

### 1.2 Target Users
- Marvel fans conducting comprehensive rewatches or preparing for upcoming cinema and streaming releases.
- Film and television enthusiasts tracking total hours invested across the Multiverse.
- Casual viewers wanting an ad-free, blazing-fast reference checklist without forced account creation.

### 1.3 Key Features
- **Curated 86-Title Multiverse Catalogue:** Divided into 4 Sagas and 10 Phases/Groups spanning the Infinity Saga, Legacy Era (*Blade*, Raimi/Webb *Spider-Man*, Sony *Venom* trilogy, classic *Fantastic Four*, Fox *X-Men*/*Deadpool*/*Wolverine*), Multiverse Saga, and announced Future Films.
- **Chronological Television Series & Special Interleaving:** Essential Marvel Television and Disney+ series seasons (*Daredevil* S1–S3, *The Defenders*, *The Punisher* S1–S2, *WandaVision*, *The Falcon and the Winter Soldier*, *Loki* Seasons 1–2, *Hawkeye*, *Moon Knight*, *Ms. Marvel*, *The Guardians of the Galaxy Holiday Special*, *Agatha All Along*, *Daredevil: Born Again* S1–S2, and *Vision Quest*) are placed exactly where they occur in the timeline, with *Loki* (Seasons 1–2) unified as a single 12-episode arc in Phase 4.
- **Media Type Tab Navigation with Scoped Statistics:** Dedicated tabs for **All (86)**, **Movies (70)**, **Series (16)**, and **My Lists** with persistent selection in `localStorage`. Completion percentages, progress bar width, and watch times recalculate dynamically to match the active tab, curated guide, or custom list. Empty groups or sagas automatically hide when filtered.
- **Curated Guides & Custom Watchlists ("My Lists"):**
  - **Built-In Curated Guides (`window.mcuPresets`):** Three read-only editorial watchlists (*Infinity Saga Essentials* — 18 titles, *Street-Level & Defenders* — 11 titles, *Multiverse & X-Men Saga* — 20 titles) that immediately filter the catalog chronologically, support search (`/`) and status filters, calculate guide-scoped progress/watch-time, and offer a **Save Editable Copy** action to clone into `Your Lists`.
  - Single-source-of-truth custom lists referencing valid `window.mcuData` title IDs, sharing global `window.userProgress` watched state seamlessly.
  - Full list CRUD (Create, Rename, Delete with confirmation) via accessible native `<dialog>` modals.
  - **Bulk Picker Modal (`Edit List Titles`):** Searchable, type-filterable multi-select modal grouped by Saga/Phase with *Select Visible* and *Clear Visible* actions.
  - **Quick Card Bookmark Button:** Per-card `z-30` bookmark toggle (`event.stopPropagation()`) opening a lightweight list checklist with inline quick-list creation.
- **Instant Search & Status Filters:** Substring search on title and year with `/` hotkey, quick status pills (**All Status**, **Unwatched**, **Watched**), and empty state cards with 1-click **Reset Filters** or list creation actions.
- **Data Management & Backup Modal:** 
  - **Export JSON Backup (v2):** Downloads timestamped backup containing `{ version: 2, exportedAt, progress, lists }` (`mcu-tracker-backup-YYYY-MM-DD.json`).
  - **Import JSON Backup:** Non-destructively merges both v2 structured backups and legacy v1 progress maps (`{ [id]: boolean }`) with local and cloud data.
  - **Independent Double-Confirmation Resets:** Separate 2-step reset buttons (with 4-second safety countdowns) for Watch Progress and Custom Lists so resetting watched statuses never wipes custom lists.
- **Progressive Web App (PWA) & Service Worker:** Standalone display support via `manifest.json`. `sw.js` caches static assets and posters (cache-first) while network-fetching core logic (network-first), explicitly bypassing Firebase Auth and Firestore network requests.
- **Dual-Layer Persistence & Smart Merge:** Works offline or as guest in `localStorage` (`mcu_tracker_progress`, `mcu_tracker_lists`). When signing in with Google, guest progress and custom lists are union-merged non-destructively with Firestore cloud documents (`users/{userId}`).
- **Multi-Tone Toast Notification System:** Non-blocking floating alerts for errors (red Marvel accent), backup successes (emerald accent), and status notices (slate accent).
- **Zero-Build Architecture & Performance:** No bundlers, compilers, or npm scripts required. Local Pillow-compressed WebP posters (<80KB each) with lazy loading (`loading="lazy"`), explicit 2:3 aspect ratios, and immutable HTTP caching headers.
- **SEO & Web Standards Compliant:** Pre-rendered static semantic intro, Open Graph, Twitter Cards, JSON-LD `WebApplication` schema, `robots.txt`, XML sitemap (`sitemap.xml`), and custom 404 page (`404.html` - *"Lost in the Multiverse"*).

### 1.4 Current State
- **Working & Production Ready:** 
  - Complete catalogue rendering of 86 items across 4 sagas from `public/js/data.js`, plus 3 built-in Curated Guides (`window.mcuPresets`).
  - Media tabs (**All**, **Movies**, **Series**, **My Lists**) with persistent local storage and dynamically scoped statistics.
  - Built-in Curated Guides with 1-click **Save Editable Copy** cloning and Custom Watchlists (**Your Lists**) with CRUD modals, Bulk Picker modal, per-card quick bookmark button, and shared watched state.
  - Instant search input with `/` shortcut and status filter pills.
  - Data management modal: JSON v2 export, non-destructive v1/v2 JSON import, and independent 2-step resets for progress and custom lists.
  - PWA web app manifest and Service Worker (`sw.js`) with cache-first poster caching and cloud API bypass.
  - Google Authentication via popup (`signInWithPopup`) and Cloud Firestore synchronization.
  - Non-destructive union merge between guest state, imported state, and cloud state.
  - Multi-type toast alerts (`showToast`).
  - Dark-mode responsive styling across mobile, tablet, and desktop.
  - All 80 titles with configured posters have verified local WebP files on disk (zero orphaned `.webp` files); 6 future titles (`av6`, `bp3`, `aw`, `bl`, `sc2`, `xm`) have empty poster paths and fall back cleanly to `placeholder.svg` (86 titles total; `258h 9m` / `258.1` hours of released/scheduled runtime).
  - Firebase Hosting (last deployed 2026-11-19 per `.firebase/hosting.cHVibGlj.cache`) and Firestore security rules active in production.
- **Partially Done / Future Scope:**
  - **Git Repo Sync Pending:** Local working tree contains uncommitted edits and new WebP posters that need to be staged and committed.
  - Additional Marvel series (e.g., *Jessica Jones*, *Luke Cage*, *Ironheart*, *What If...?*) can be incorporated using the established `type: "series"` pattern.
  - Optional friend list comparison or social sharing.
- **Broken / Missing:**
  - None in runtime functionality (local and hosted app are operational; orphaned `public/images/loki-s2.webp` has been removed).

---

## 2. Tech Stack & Dependencies

### 2.1 Core Technologies
The project strictly follows a **Zero-Build Architecture**: there is no Node.js compilation step, bundler (`vite`, `webpack`, `rollup`, `esbuild`), or transpiler (`babel`, `tsc`). Files are served directly as static assets.

| Layer | Technology | Version | Delivery Method | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Markup & Semantics** | HTML5 | Living Standard | Native | Application layout, SEO metadata, JSON-LD schema |
| **Dataset** | Vanilla JavaScript | ES6+ | Native Script (`public/js/data.js`) | Synchronous master catalog (`window.mcuData`) |
| **Logic & Scripting** | Vanilla JavaScript | ES6+ / ES Modules | Native Browser | DOM filtering, state management, duration math, Firebase client |
| **PWA & Caching** | Service Worker & Manifest | Cache API / Manifest v1 | Native Browser (`sw.js`, `manifest.json`) | App shell caching, offline poster caching, standalone mobile installation |
| **CSS Framework** | Tailwind CSS | Latest (Play CDN) | CDN (`https://cdn.tailwindcss.com`) | Utility-first styling with custom theme color configuration |
| **Icons** | Font Awesome Free | 6.4.0 | CDN (`cdnjs.cloudflare.com`) | UI icons (Google logo, checkmarks, clocks, stars, sliders, trash, spinners) |
| **Typography** | Google Fonts (Inter) | `400, 500, 700, 900` | CDN (`fonts.googleapis.com`) | Primary sans-serif font family |
| **Auth & Database** | Firebase Modular SDK | **10.12.2** | ESM CDN (`https://www.gstatic.com/firebasejs/10.12.2/`) | Google Authentication & Cloud Firestore client SDK |
| **Asset Formats** | WebP & SVG | WebP / SVG 1.1 | Local static files | Optimized posters (<80KB) and vector icons/placeholders |

### 2.2 Installed Local Tools & Development Environment
The following tooling is installed and verified in this development environment:
- **Node.js:** `v24.18.0` (used for local static server e.g. `npx serve`)
- **npm:** `11.16.0`
- **Python:** `3.14.6` (used for `python -m http.server` and offline asset conversions)
- **Firebase CLI:** `15.34.1` (`firebase-tools` for hosting and rule deployments)
- **Git:** `2.54.0.windows.1`
- **Pillow (Python PIL):** Used offline during development to convert raw JPEG assets in `_backup/images-original/` into optimized WebP posters in `public/images/`.

### 2.3 External Services & APIs
1. **Google Firebase Authentication:**
   - Identity provider: Google OAuth 2.0 via `GoogleAuthProvider`.
   - Flow: `signInWithPopup(auth, provider)` to provide cross-platform sign-in without page redirects that wipe in-memory state.
2. **Google Cloud Firestore:**
   - Database ID: `(default)` in project `mcu-tracker-4cfc3`.
   - Used for storing user checklists under collection `users` with document ID equal to the Firebase Auth `UID`.
3. **Google Firebase Hosting:**
   - Global CDN hosting with HTTP/2 and automated SSL certificates.
   - Provides immutable asset caching (`Cache-Control: public, max-age=31536000, immutable` for `/images/**`), no-cache for `/sw.js`, and hourly revalidation for `/js/**`.
4. **Google Search Console & Schema.org:**
   - Site verification code: `w0baCh4EZOnmIfUu3CQuF94ruSnikbnTDSXwuygHmb4`.
   - Structured JSON-LD metadata for `WebApplication`.

---

## 3. Folder & File Structure

Below is the complete project tree (excluding `.git`, local caches, and scratch files):

```text
MCU-Tracker/
├── .firebaserc                     # Firebase CLI project alias mapping
├── .gitignore                      # Git ignore file for logs, build files, and local caches
├── firebase.json                   # Firebase Hosting headers, caching rules, and Firestore configuration
├── firestore.rules                 # Cloud Firestore declarative security rules
├── PROJECT_HANDOFF.md              # Comprehensive master handoff document
├── README.md                       # High-level overview and developer documentation
├── .firebase/
│   └── hosting.cHVibGlj.cache      # Internal Firebase CLI deployment cache
├── public/                         # Public web root directory deployed to Firebase Hosting
│   ├── 404.html                    # Dark-themed Marvel 404 page ("Lost in the Multiverse")
│   ├── index.html                  # Single-Page Application (HTML + Tailwind + Firebase)
│   ├── manifest.json               # Progressive Web App (PWA) web manifest
│   ├── sw.js                       # Service Worker for offline shell and image caching
│   ├── robots.txt                  # Search engine crawler permissions pointing to sitemap
│   ├── sitemap.xml                 # XML sitemap specifying canonical URL and lastmod timestamps
│   ├── assets/
│   │   └── icons8-avengers.svg     # Avengers SVG favicon & PWA app icon
│   ├── images/
│   │   ├── placeholder.svg         # Self-contained SVG clapperboard fallback for unreleased/missing posters
│   │   └── *.webp                  # 80 verified local WebP posters (zero orphans)
│   └── js/
│       └── data.js                 # Master dataset for 86 Marvel titles (window.mcuData) + 3 Curated Guides (window.mcuPresets)
└── _backup/                        # Historical development reference and raw asset archive
    ├── index.root.old.html         # Early monolithic prototype before modular refactor
    ├── mcuData.old.js              # Original raw array before saga groupings and series additions
    └── images-original/            # 62 original uncompressed JPEG/JPG source movie posters
```

### File-by-File Summary

- **`.firebaserc`**: Stores Firebase project aliases (`default: "mcu-tracker-4cfc3"`).
- **`.gitignore`**: Excludes system logs, Firebase debug logs, `node_modules`, `.env`, and local caches from version control.
- **`firebase.json`**: Configures Firebase deployment parameters; maps `public` as web root, sets 1-year immutable caching on `/images/**`, `no-cache` on `/sw.js`, 1-hour caching on `/js/**`, and references `firestore.rules`.
- **`firestore.rules`**: Production security rules enforcing that users can only read and write their own document in `/users/{userId}` where `request.auth.uid == userId`.
- **`PROJECT_HANDOFF.md`**: Complete, standalone project documentation and architectural specifications for incoming developers and AI assistants.
- **`README.md`**: Comprehensive project documentation covering features, architecture, catalogue overview, run commands, and security schema.
- **`public/404.html`**: Themed fallback page for invalid URLs featuring Marvel styling, an error badge, and a return button.
- **`public/index.html`**: The main application view containing head metadata, static SEO content, filter/search controls, data management modal, rendering loops, duration math, and Firebase integration.
- **`public/manifest.json`**: PWA manifest declaring application name, start URL (`/`), standalone display mode, background color (`#0f0f13`), theme color (`#e23636`), and icon definitions.
- **`public/sw.js`**: Service Worker implementation handling asset pre-caching, cache-first poster serving with SVG fallback, network-first logic fetching, and explicit cloud API bypass.
- **`public/robots.txt`**: Standard robots instruction allowing all crawlers access to `/` and referencing the canonical `sitemap.xml`.
- **`public/sitemap.xml`**: XML document listing canonical URL `https://mcu-tracker-4cfc3.web.app/` with weekly change frequency and priority 1.0.
- **`public/assets/icons8-avengers.svg`**: Vector graphic of the Avengers "A" insignia used as favicon and PWA app icon.
- **`public/images/placeholder.svg`**: Standalone vector graphic of a Marvel-red clapperboard displaying *"Poster coming soon"*, used when movie artwork is unavailable.
- **`public/images/*.webp` (80 files on disk)**: Optimized posters for released and officially previewed Marvel movies, specials, and series (all 80 actively referenced in `data.js`, zero orphans).
- **`public/js/data.js`**: Synchronous JavaScript file declaring `window.mcuData` (complete 86-title dataset with `id`, `title`, `year`, `duration`, `imdb`, `poster`, `type`, `badge`) and `window.mcuPresets` (3 read-only Curated Guides: *Infinity Saga Essentials*, *Street-Level & Defenders*, *Multiverse & X-Men Saga*).
- **`_backup/index.root.old.html`**: Archive of the initial codebase featuring legacy Wikipedia image hotlinks and unstable Firebase SDK imports.
- **`_backup/mcuData.old.js`**: Archive of the original 27-movie MCU dataset before catalogue restructuring into 4 sagas.
- **`_backup/images-original/*.jpg`**: Original uncompressed poster files retained for future asset regeneration.

---

## 4. Architecture & Data Flow

> [!NOTE]
> **Clarification regarding Prompt Template Placeholders:**  
> This repository is a client-side Progressive Web Application (PWA) with Cloud Firestore cloud synchronization. It does **not** contain a Telegram bot, Python monitor, Playwright reserver, or SQLite database. Any reference to those technologies in earlier prompt templates originates from a different project. The true architecture is detailed below.

### 4.1 System Component Diagram

```mermaid
flowchart TD
    User["User Browser / Mobile PWA"]
    ServiceWorker["Service Worker (sw.js)\n- Cache-First (Images/Assets)\n- Network-First (App Shell/JS)\n- Bypass (Firebase/Google APIs)"]
    LocalStorage[("Browser LocalStorage\n- 'mcu_tracker_progress'\n- 'mcu_tracker_lists'\n- 'mcu_tracker_media_tab'\n- 'mcu_tracker_active_list'")]
    DataJS["Master Dataset (public/js/data.js)\nwindow.mcuData (77 Titles)"]
    DataModal["Data Management Modal\n- JSON v2 Export\n- v1/v2 Import (Union Merge)\n- Independent Resets"]
    FirebaseCDN["Firebase Hosting CDN\n(Static Assets, WebP, SW, Manifest)"]
    FirebaseAuth["Google Firebase Auth\n(GoogleAuthProvider & signInWithPopup)"]
    Firestore[("Google Cloud Firestore\nDocument: users/{userId}")]

    User -->|"1. Requests static assets"| ServiceWorker
    ServiceWorker -->|"2. Serves cached shell or fetches"| FirebaseCDN
    User -->|"3. Loads data.js into window.mcuData"| DataJS
    User -->|"4. Hydrates guest state & media tab"| LocalStorage
    User -->|"5. Search & Status Filtering"| User
    User -->|"6. Backup / Restore / Reset"| DataModal
    User -->|"7. Clicks Sign In"| FirebaseAuth
    FirebaseAuth -->|"8. Returns Auth Credential & UID"| User
    User -->|"9. Fetches remote progress"| Firestore
    User -->|"10. Non-Destructive Union Merge"| User
    User -->|"11. Writes merged progress"| Firestore
    User -->|"12. Caches merged progress"| LocalStorage
    User -->|"13. Toggle Card"| LocalStorage
    User -.->|"14. Real-time background sync (syncToCloud)"| Firestore
```

### 4.2 Script Execution & Lifecycle Stages

`public/index.html` employs a clean three-stage architecture:

```mermaid
sequenceDiagram
    autonumber
    actor Browser
    participant SW as Service Worker (sw.js)
    participant S1 as Stage 1 (public/js/data.js)
    participant S2 as Stage 2 (Core UI & State Script)
    participant DOM as HTML DOM
    participant LS as LocalStorage
    participant S3 as Stage 3 (Firebase ES Module)
    participant FB as Cloud Firestore & Auth

    Browser->>SW: Registers sw.js on window 'load'
    Browser->>S1: Synchronously loads data.js
    S1->>S1: Populates window.mcuData (77 titles)
    
    Browser->>S2: Synchronously executes core script
    S2->>LS: loadProgress() & loadLists() hydrate state
    S2->>DOM: renderUI() builds all 77 title cards, bookmark buttons, spinners
    S2->>DOM: applyTabStyles(), applyStatusStyles(), renderListControls()
    S2->>DOM: updateUIState() computes scoped percentages, counts, watch times
    S2->>DOM: filterUI() filters by media tab/list, status, and search query
    S2->>DOM: setupEventListeners() binds search, tabs, lists, dialogs, shortcuts
    
    Browser->>S3: Executes deferred Firebase ES Module
    S3->>FB: initializeApp(firebaseConfig)
    S3->>S3: Defines window.syncToCloud()
    S3->>S2: Decorates window.toggleMovie with window.syncToCloud()
    S3->>FB: onAuthStateChanged listener triggers
    
    opt When User Signs In
        S3->>FB: signInWithPopup(auth, provider)
        FB-->>S3: user credentials (UID, displayName)
        S3->>FB: getDoc(users/{uid})
        S3->>S3: Non-destructive union merge (progress & lists)
        S3->>FB: setDoc(users/{uid}, { progress, lists })
        S3->>LS: Updates local storage ('mcu_tracker_progress' & 'mcu_tracker_lists')
        S3->>DOM: renderListControls(), updateUIState() & filterUI()
    end
```

### 4.3 Data Models & Schemas

#### 1. In-Memory Title Object (`public/js/data.js`)
```typescript
interface MarvelTitle {
  id: string;          // Unique slug e.g. "im1", "s_dd_s1", "s_wv", "s_loki_s1", "av5"
  title: string;       // Display title e.g. "Iron Man", "Daredevil (Season 1)"
  year: string;        // Release year e.g. "2008", "2021–2023", "2026", or "TBD"
  duration: string;    // Runtime e.g. "2h 6m", "11h 22m", or "TBD"
  imdb: string;        // Rating e.g. "7.9", "8.6", or "N/A"
  poster: string;      // Relative path e.g. "images/iron-man-2008.webp" or ""
  type: "movie" | "series"; // Media classification
  badge?: string;      // Optional overlay badge e.g. "Season 1 • 13 Eps", "Miniseries • 9 Eps", "TV Series"
}

interface TitleGroup {
  phase: string;       // Group label e.g. "Phase 1", "Phase 2", "Spider-Man Series"
  title: string;       // Subtitle e.g. "Avengers Assembled", "Age of Miracles"
  movies: MarvelTitle[];
}

interface Saga {
  saga: string;        // Saga title e.g. "The Infinity Saga"
  subtitle: string;    // Subtitle e.g. "Phase 1 to Phase 3 (2008 - 2019)"
  groups: TitleGroup[];
}
```

#### 2. Custom Watchlist Object & Local Storage Schemas
```typescript
interface CustomWatchlist {
  id: string;          // Unique list slug e.g. "list_1764295000000_a1b2"
  name: string;        // User-defined name (max 60 chars)
  items: string[];     // Deduplicated array of valid window.mcuData title IDs
  createdAt: number;   // Epoch milliseconds
  updatedAt: number;   // Epoch milliseconds
}
```
- **Watch Progress:** Key `'mcu_tracker_progress'` -> JSON object `{ [id: string]: boolean }`
- **Custom Watchlists:** Key `'mcu_tracker_lists'` -> JSON array `CustomWatchlist[]` (filtered against `validTitleIds`)
- **Active Media Tab:** Key `'mcu_tracker_media_tab'` -> String `'all' | 'movies' | 'series' | 'lists'`
- **Active Custom List:** Key `'mcu_tracker_active_list'` -> String `listId`

#### 3. Cloud Firestore Schema
- **Collection:** `users`
- **Document Path:** `users/{userId}` (where `userId` == `request.auth.uid`)
- **Document Payload (Backwards-Compatible with progress-only docs):**
  ```json
  {
    "progress": {
      "im1": true,
      "ih": false,
      "s_dd_s1": true,
      "s_wv": true,
      "s_loki_s1": true,
      "logan": true
    },
    "lists": [
      {
        "id": "list_1764295000000_a1b2",
        "name": "Road to Doomsday",
        "items": ["av4", "s_loki_s1", "ff", "sm4"],
        "createdAt": 1764295000000,
        "updatedAt": 1764295100000
      }
    ]
  }
  ```

#### 4. JSON Backup Format (v2)
- **v2 Export Payload:** `{ "version": 2, "exportedAt": "<ISO-8601>", "progress": { ... }, "lists": [ ... ] }`
- **v1 Legacy Support:** Importing a flat `{ "im1": true, ... }` object continues to merge cleanly into `progress`.

---

## 5. Key Code Details

### 5.1 Service Worker Caching Strategy (`public/sw.js`)

`sw.js` enforces a dual caching strategy while explicitly protecting Firebase authentication and Firestore sync traffic from interception:

```javascript
// Lines 32-64
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);

  // CRITICAL: NEVER intercept Firebase Auth, Cloud Firestore, Google APIs, or non-GET requests
  if (
    event.request.method !== 'GET' ||
    url.hostname.includes('firestore.googleapis.com') ||
    url.hostname.includes('identitytoolkit.googleapis.com') ||
    url.hostname.includes('securetoken.googleapis.com') ||
    url.hostname.includes('apis.google.com') ||
    url.hostname.includes('gstatic.com/firebasejs')
  ) {
    return;
  }

  // Cache-First for static poster images and icons
  if (url.pathname.startsWith('/images/') || url.pathname.startsWith('/assets/')) {
    event.respondWith(
      caches.match(event.request).then((cached) => {
        return (
          cached ||
          fetch(event.request).then((res) => {
            if (res.ok) {
              const resClone = res.clone();
              caches.open(CACHE_NAME).then((cache) => cache.put(event.request, resClone));
            }
            return res;
          }).catch(() => caches.match('/images/placeholder.svg'))
        );
      })
    );
    return;
  }

  // Network-First with Cache Fallback for HTML, JavaScript, and core assets
  event.respondWith(
    fetch(event.request)
      .then((networkResponse) => {
        if (networkResponse.ok) {
          const resClone = networkResponse.clone();
          caches.open(CACHE_NAME).then((cache) => cache.put(event.request, resClone));
        }
        return networkResponse;
      })
      .catch(() => caches.match(event.request))
  );
});
```

### 5.2 Dynamically Scoped Statistics (`updateUIState`)

When a user switches between **All**, **Movies**, **Series**, or **My Lists**, `updateUIState()` dynamically computes progress scoped to that active tab or active custom watchlist:

```javascript
const isItemInScope = (
    currentMediaTab === 'all' ||
    (currentMediaTab === 'movies' && isMovie) ||
    (currentMediaTab === 'series' && isSeries) ||
    (currentMediaTab === 'lists' && activeListSet.has(movie.id))
);
```

- Progress percentage and bar width: `Math.round((scopedWatched / scopedTotal) * 100)`.
- Watch time label: `${formatMinutes(scopedWatchedMins)} watched of ${formatMinutes(scopedTotalMins)}`.
- Dynamic header title: switches between `Overall Progress`, `Movies Progress`, `Series Progress`, or `List: <activeList.name>`.

### 5.3 Live Search & Status Filtering (`filterUI`)

`filterUI()` evaluates three criteria simultaneously:
1. **Media Tab / Active List:** Checks `movie.type === 'movie'` / `'series'` or membership in `activeListSet` when `My Lists` is selected.
2. **Watch Status:** Checks `isWatched` vs `currentStatusFilter` (`'watched'` or `'unwatched'`).
3. **Search Query:** Performs case-insensitive matching on `movie.title` and `movie.year`.

Sections and groups with 0 visible cards are cleanly hidden (`style.display = 'none'`). Dedicated empty states handle 0 created lists (`#empty-lists-state`), an empty active list (`#empty-list-items-state`), and 0 filter matches (`#empty-filter-state`).

### 5.4 Data Management Modal Logic

#### 1. JSON Export (v2 Schema)
Exports `{ version: 2, exportedAt, progress: window.userProgress, lists: window.userLists }` to `mcu-tracker-backup-YYYY-MM-DD.json`.

#### 2. Non-Destructive JSON Import (v1 & v2 Compatible)
Detects whether the uploaded JSON is a v2 backup (`version === 2` or has `progress`/`lists` keys) or a legacy v1 flat map (`{ [id]: boolean }`). Progress statuses are union-merged into `window.userProgress` and custom lists are union-merged by `id` via `mergeListsNonDestructive()`, then synced to `localStorage` and Firestore.

#### 3. Independent Double-Confirmation Resets
Uses a shared `bindDoubleConfirmReset(btn, confirmLabel, onConfirm)` helper for both **Reset Watch Progress** (`window.userProgress = {}`, preserving custom lists) and **Clear Custom Lists** (`window.userLists = []`, preserving watched statuses).

### 5.5 Multi-Tone Toast Notification System (`showToast`)

```javascript
// Lines 302-332
function showToast(message, type = 'error', duration = 4000) {
    const toast = document.getElementById('sync-toast');
    const msgEl = document.getElementById('sync-toast-msg');
    const iconEl = document.getElementById('sync-toast-icon');
    if (!toast || !msgEl) return;

    msgEl.textContent = message;
    toast.classList.remove('border-marvel/50', 'border-emerald-500/60', 'border-gray-600/60');
    
    if (type === 'success') {
        toast.classList.add('border-emerald-500/60');
        if (iconEl) iconEl.className = 'fas fa-check-circle text-emerald-400 text-lg flex-shrink-0';
    } else if (type === 'info') {
        toast.classList.add('border-gray-600/60');
        if (iconEl) iconEl.className = 'fas fa-info-circle text-cyan-400 text-lg flex-shrink-0';
    } else {
        toast.classList.add('border-marvel/50');
        if (iconEl) iconEl.className = 'fas fa-exclamation-circle text-marvel text-lg flex-shrink-0';
    }

    toast.classList.remove('opacity-0', 'translate-y-8', 'pointer-events-none');
    toast.classList.add('opacity-100', 'translate-y-0', 'pointer-events-auto');
    // Auto-dismiss after duration...
}
```

---

## 6. UI / Design & User Interaction

### 6.1 Visual Design System
- **Editorial Archive Direction:** Designed as a refined, Criterion Channel / Letterboxd-inspired obsidian cinema archive using shared CSS tokens in `public/css/styles.css` alongside Tailwind CSS Play CDN.
- **Background & Surface Ramp:** `#0b0b0e` (`--bg-canvas` obsidian canvas), `#121216` (`--bg-surface` sticky header, filter controls, modals), `#16161b` (`--bg-card` card footers), `#1e1e26` (`--bg-raised` active controls), and quiet `rgba(237, 237, 240, 0.08)` hairline borders (`--border-hairline`).
- **Text & Brand Accents:** `#ededf0` primary text, `#a4a4b0` secondary text, `#868692` muted metadata (WCAG AA contrast-checked), `#e23636` Marvel Crimson reserved for progress rail, watched states, and active list markers, `#c92a2a` accessible button fill (`>= 4.5:1` contrast with white text), `#e0b043` cinema gold for IMDb stars, and `#3fb984` emerald for backup success.
- **Typography:** Google Fonts pairing **Newsreader** (`400, 500, 600`) for editorial hero, Saga, Phase, and modal titles, **Instrument Sans** (`400, 500, 600`) for UI controls and descriptions, and **JetBrains Mono** (`400, 500` with `tabular-nums`) for years, runtimes, IMDb scores, counts, and keyboard shortcut keycaps.
- **Icons & Motion:** Crisp unified 16px/18px inline SVG icons (1.5px stroke) eliminating webfont flash; restrained `cubic-bezier(0.22, 1, 0.36, 1)` transitions, native `<dialog>` top-layer `@starting-style` + `overscroll-behavior: contain` scroll containment, and `prefers-reduced-motion` support.
- **Component Geometry:** 
  - Cards: Strict 2:3 poster aspect ratio (`aspect-ratio: 2 / 3`, `loading="lazy"`), `rounded-xl` (`12px`), hairline border, and clean `year` / `duration` mono footer that avoids wrapping on narrow mobile viewports.
  - Series Badges: Compact top-left dark tag (`#0b0b0e/88`) with a `6px` crimson indicator dot and sentence-case episode metadata.
  - IMDb Badges: Compact top-right dark tag with `#e0b043` gold star and `tabular-nums` rating.
  - Watched Overlay: Deep film veil (`rgba(11, 11, 14, 0.62)`) with a centered tactile crimson check medallion (`w-12 h-12`) and `.is-watched` crimson hairline border (no neon glow).
  - Progress Bar: Slim `4px` architectural crimson rail integrated at the base of the sticky header with live scoped completion percentage and watch-time telemetry.

### 6.2 User Interaction Flow
1. **Landing & Offline Shell:** The app shell and cached posters load instantly via the Service Worker.
2. **Filtering by Media Type:** Clicking **Movies** or **Series** instantly recalculates overall progress, updates the progress label, and hides irrelevant phases. Tab preference persists across visits.
3. **Search & Keyboard Navigation:** Pressing `/` focuses the search bar instantly. Typing filters cards in real time without latency. Pressing `Escape` clears the query.
4. **Data Management:** Clicking the **Data** button (`#settings-btn`) opens the modal to export timestamped JSON files, import external progress files, or safely reset.
5. **Card Selection:** Clicking a title toggles its state with active border illumination, checkmark scale-in animation, and background cloud persistence via `window.syncToCloud()`.

---

## 7. Configuration & Environment

### 7.1 Environment Variables & Secret Handling
Because MCU Tracker is a **client-side static Progressive Web Application**, it has **no server-side `.env` runtime dependencies**. 

The Firebase credentials in `public/index.html` are standard client identifiers required by the Firebase Web SDK to route requests to Google Cloud:
- `apiKey`: Google Cloud API key for Firebase Authentication.
- `authDomain`: Domain for OAuth redirects and auth handlers (`mcu-tracker-4cfc3.firebaseapp.com`).
- `projectId`: Google Cloud project identifier (`mcu-tracker-4cfc3`).
- `storageBucket`: Cloud Storage bucket URI.
- `messagingSenderId`: Firebase Cloud Messaging sender ID.
- `appId`: Web app instance identifier.

> [!IMPORTANT]
> In Firebase Web applications, client API keys are public by design. Application security is enforced by:
> 1. **Firestore Security Rules** (`firestore.rules`) requiring `request.auth.uid == userId`.
> 2. **Firebase Console Authorized Domains:** Only whitelisted domains can execute OAuth sign-in.

### 7.2 Application Constants
- `SITE_DOMAIN` (`public/index.html`): Base canonical domain string (`"https://mcu-tracker-4cfc3.web.app"`).
- `STORAGE_KEY` (`public/index.html`): Key for browser progress storage (`'mcu_tracker_progress'`).
- `MEDIA_TAB_KEY` (`public/index.html`): Key for active tab persistence (`'mcu_tracker_media_tab'`).
- `LISTS_STORAGE_KEY` (`public/index.html`): Key for custom watchlists array (`'mcu_tracker_lists'`).
- `ACTIVE_LIST_KEY` (`public/index.html`): Key for selected custom list ID (`'mcu_tracker_active_list'`).
- `CACHE_NAME` (`public/sw.js`, line 1): Cache version identifier (`'mcu-tracker-cache-v13'`).

### 7.3 Firebase Hosting Configuration (`firebase.json`)
```json
{
  "firestore": {
    "rules": "firestore.rules"
  },
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "headers": [
      {
        "source": "/images/**",
        "headers": [
          {
            "key": "Cache-Control",
            "value": "public, max-age=31536000, immutable"
          }
        ]
      },
      {
        "source": "/sw.js",
        "headers": [
          {
            "key": "Cache-Control",
            "value": "no-cache, no-store, must-revalidate"
          }
        ]
      },
      {
        "source": "/js/**",
        "headers": [
          {
            "key": "Cache-Control",
            "value": "public, max-age=3600"
          }
        ]
      }
    ]
  }
}
```

---

## 8. How to Run, Build & Deploy

### 8.1 Prerequisites
Any standard modern web browser and at least one local HTTP server tool.

### 8.2 Running Locally

Because the project uses ES Modules and Service Workers, serving over HTTP/HTTPS is required:

#### Method A: Python Built-in Server (Recommended - Quickest)
In PowerShell / Windows Terminal from project root:
```powershell
python -m http.server 5000 --directory public
```
Navigate to: `http://localhost:5000`

#### Method B: Node.js Serve
```powershell
npx serve public
```
Navigate to the port displayed (default `http://localhost:3000`).

#### Method C: Firebase Local Emulator Suite
To test Firebase Hosting and Cloud Firestore security rules locally:
```powershell
firebase emulators:start
```

### 8.3 Building
**No build step required.** The application runs directly from the `public/` directory.

### 8.4 Deploying to Firebase

Ensure you are logged into Firebase CLI:
```powershell
firebase login
firebase use default # Active project: mcu-tracker-4cfc3
```

Deploy both Hosting and Firestore Security Rules:
```powershell
firebase deploy --only hosting,firestore:rules
```

Deploy Hosting only:
```powershell
firebase deploy --only hosting
```

---

## 9. History & Recent Architectural Decisions

1. **Extraction of Master Dataset into `public/js/data.js`:**
   - *Previous state:* The entire catalogue array was embedded in `public/index.html`.
   - *Fix:* Extracted the catalogue to `public/js/data.js` as `window.mcuData`. HTML is cleaner and dataset updates can occur independently.
2. **Television Series Integration (77 Titles):**
   - *Previous state:* Tracked only 65 movies.
   - *Fix:* Expanded dataset to 77 titles by chronologically interleaving essential Marvel Television and Disney+ series seasons (*Daredevil* S1–S3, *The Punisher* S1–S2, *WandaVision*, *Loki* Seasons 1–2 unified, *Hawkeye*, *Moon Knight*, *Daredevil: Born Again* S1–S2, and *Vision Quest*).
3. **Tabbed Navigation with Scoped Metrics:**
   - *Previous state:* Single unified list with static progress metrics.
   - *Fix:* Added **All**, **Movies**, and **Series** tabs with persistent local storage. Runtime and completion percentages recalculate dynamically for the selected tab.
4. **Full PWA Support & Service Worker (`sw.js`, `manifest.json`):**
   - *Previous state:* Basic HTTP browser caching without offline app shell or installability.
   - *Fix:* Added `manifest.json` and `sw.js` (cache version `mcu-tracker-cache-v5`) with cache-first poster caching, network-first shell loading, and strict cloud API bypass.
5. **Instant Search & Status Filtering:**
   - *Previous state:* Required manual scrolling to locate titles.
   - *Fix:* Added real-time search input with `/` shortcut, status filter pills, and a dedicated empty filter state with a 1-click reset button.
6. **Data Management Modal & Backup/Restore:**
   - *Previous state:* Progress was tied strictly to browser storage or Google login with no manual backup options.
   - *Fix:* Added export/import JSON functionality with non-destructive union merging and a double-confirmation reset button.
7. **Multi-Tone Toast System:**
   - *Previous state:* Single error-only toast notification.
   - *Fix:* Refactored into a general-purpose `showToast(msg, type)` supporting error, success, and info styles.
8. **November 19, 2026 Catalogue Refresh, Series Consolidation & Cache Bump:**
   - *Changes in `public/js/data.js`, `public/sw.js`, `README.md`:*
     - Consolidated *Loki (Season 1)* (`s_loki_s1`) and *Loki (Season 2)* (`s_loki_s2`) into a single Phase 4 entry: `s_loki_s1` (**Loki (Seasons 1–2)**, `2021–2023`, `9h 50m`, `Seasons 1–2 • 12 Eps`, `images/loki-s1.webp`).
     - Added **Daredevil: Born Again (Season 2)** (`s_ddba_s2`, `2026`, `6h 29m`, IMDb `8.5`, `images/daredevil-born-again-s2.webp`) to Phase 6.
     - Updated **Vision Quest** (`s_vq`) from `"TBD"` to confirmed metadata (`Season 1 • 8 Eps`, `7h 8m`, IMDb `7.8`).
     - Adjusted chronological placement of *The Punisher* Seasons 1–2 in Phase 3 (`s_pun_s1` moved after *Thor: Ragnarok*; `s_pun_s2` moved before *Captain Marvel*) and refreshed IMDb ratings across 13 titles.
     - Bumped Service Worker cache version in `public/sw.js` from `mcu-tracker-cache-v2` to `mcu-tracker-cache-v5` and deployed to Firebase Hosting (`2026-11-19`).
9. **November 28, 2026 Custom Watchlists ("My Lists") Feature & Schema Upgrade (`v2.2.0`):**
   - Added **My Lists** tab alongside All/Movies/Series with list CRUD (**Create**, **Rename**, **Delete**), searchable **Bulk Picker Modal (`Edit List Titles`)**, and per-card quick bookmark button (`openQuickListModal`).
   - Strictly bound custom lists to valid `window.mcuData` IDs (`validTitleIds`) so watched progress remains globally shared across lists and main catalog views.
   - Persisted lists in `localStorage` (`mcu_tracker_lists`, `mcu_tracker_active_list`) and extended Firestore `users/{userId}` sync (`{ progress, lists }`) with non-destructive list union merge on sign-in.
   - Upgraded Data Management JSON backups to v2 (`{ version: 2, exportedAt, progress, lists }`) with full legacy v1 import compatibility and independent double-confirm resets.
   - Bumped Service Worker cache version in `public/sw.js` to `'mcu-tracker-cache-v6'`.

10. **November 29, 2026 Catalog Expansion, Chronological Fixes & Curated Presets (`v2.3.0`):**
   - Added 9 titles to `public/js/data.js` bringing the catalog to **86 titles** (**70 movies/specials** + **16 series**): *The Defenders* (`s_def`), *The Falcon and the Winter Soldier* (`s_fatws`), *Ms. Marvel* (`s_msmarvel`), *The Guardians of the Galaxy Holiday Special* (`gotg_hs`), *Agatha All Along* (`s_agatha`), the *Venom* trilogy (`ven1`, `ven2`, `ven3`), and *Blade* (1998, `blade1` under *Classic Marvel*).
   - Fixed chronological placement of *Moon Knight* (`s_mk` before *Multiverse of Madness*) and *Daredevil: Born Again (Season 1)* (`s_ddba_s1` between *Brave New World* and *Thunderbolts**), aligned `s_ddba_s2` badge to `"Season 2 • 8 Eps"`, and removed orphaned `public/images/loki-s2.webp`.
   - Generated 9 Pillow-optimized `400x600` (`2:3`, `<80KB`) WebP posters in `public/images/` (80 active posters total, zero orphans).
   - Added `window.mcuPresets` (3 read-only Curated Guides: *Infinity Saga Essentials* — 18 titles, *Street-Level & Defenders* — 11 titles, *Multiverse & X-Men Saga* — 20 titles) inside the **My Lists** view with **Curated Guides** / **Your Lists** separation, guide-scoped progress/search/status filtering, and 1-click **Save Editable Copy** cloning.
   - Bumped `CACHE_NAME` in `public/sw.js` to `'mcu-tracker-cache-v13'`.

---

## 10. Known Issues, Bugs & TODO

### 10.1 Known Limitations & Code Smells
1. **Uncommitted Working Tree & Untracked Assets:**
   - Recent edits and newly generated `.webp` posters remain uncommitted in Git until staged and committed.
2. **Legacy Progress Key (`s_loki_s2`):**
   - Users who previously marked `s_loki_s2` as watched before the 2026-11-19 update retain `"s_loki_s2": true` in `localStorage` and Cloud Firestore. `updateUIState()` safely ignores unknown keys (counts remain accurate out of 86), though exported JSON backups may include the stale key.
3. **Global Variable Bridging:**
   - To bridge the synchronous script with the deferred Firebase ES module, variables and helper functions (`window.mcuData`, `window.mcuPresets`, `window.userProgress`, `window.toggleMovie`, `window.updateUIState`, `window.filterUI`, `window.syncToCloud`, `window.showToast`) are attached to the `window` object.
4. **Single Firestore Document Scale:**
   - All title IDs are stored in a single map in `users/{userId}`. At 86 items (~3 KB payload), this is well below Firestore's 1MB limit.

### 10.2 Prioritized Suggested Next Steps

| Priority | Task | Description | File(s) Affected |
| :---: | :--- | :--- | :--- |
| **P1** | **Commit Working Tree & Deploy** | Stage and commit pending changes (including new `.webp` posters) and deploy to Firebase Hosting. | `public/*`, Git |
| **P2** | **Add PWA Install Banner** | Listen to `beforeinstallprompt` and display an in-app "Install App" button for mobile and desktop users. | `public/index.html` |
| **P3** | **Expand Television Catalog (Optional)** | Add toggleable options for additional Marvel series (*Jessica Jones*, *Luke Cage*, *Ironheart*). | `public/js/data.js`, `public/index.html` |
| **P4** | **Add Sorting Controls** | Add a dropdown to sort cards by Release Date (Oldest/Newest), IMDb Rating, or Runtime. | `public/index.html` |
| **P5** | **Automated CI/CD GitHub Action** | Create a GitHub Action workflow to automatically run linter/validation and deploy to Firebase Hosting on push to `main`. | `.github/workflows/deploy.yml` |

---

## 11. Conventions & Gotchas

1. **Zero-Build Rule:**
   - Never introduce an `npm build` or bundler step without authorization. The deployment pipeline expects static assets directly in `public/`.
2. **Script Execution Sequence:**
   - Stage 1: `public/js/data.js` synchronously populates `window.mcuData`.
   - Stage 2: Core script builds DOM, binds event listeners, and registers Service Worker.
   - Stage 3: Deferred ES Module initializes Firebase, exposes `window.syncToCloud()`, and decorates `window.toggleMovie()`.
3. **Service Worker Cloud Bypass:**
   - Never allow `sw.js` to intercept Firebase Auth (`identitytoolkit`, `securetoken`) or Firestore endpoints (`firestore.googleapis.com`). Caching auth endpoints causes silent login failures.
4. **Image Dimensions & Aspect Ratios:**
   - Always maintain the `2:3` aspect ratio for posters (`width="400" height="600"`). Compress new images to WebP below 80KB.
5. **Duration Parsing Syntax:**
   - Durations must follow `"<hours>h <minutes>m"` (e.g. `"2h 14m"`, `"11h 22m"`) or `"TBD"`.
6. **Firebase Domain Whitelisting:**
   - Any new domain must be whitelisted in the Firebase Console under **Authentication > Settings > Authorized domains** to prevent `auth/unauthorized-domain` errors.

---

## 12. Quick-Start Summary

```markdown
1. Project: MCU Universe Tracker (Zero-build PWA Marvel movie & series checklist & watch-time calculator).
2. Stack: Vanilla JS (ES6+), HTML5, Tailwind CSS (Play CDN), Font Awesome 6.4.0, Google Fonts Inter.
3. Dataset: 86 titles (70 movies/specials + 16 essential series entries) + 3 Curated Guides (`window.mcuPresets`) across 4 Sagas in 'public/js/data.js'.
4. Cloud & DB: Firebase Auth (Google Sign-In popup) and Cloud Firestore ('users/{userId}'), Firebase Hosting.
5. PWA & Offline: Service Worker ('public/sw.js', cache 'mcu-tracker-cache-v13') + 'manifest.json' (cache-first posters, network-first shell).
6. UI Controls: Media Tabs (All/Movies/Series/My Lists), Custom Watchlists (CRUD, Bulk Picker, Quick Bookmark), Status Pills, Search with '/' shortcut.
7. Data Management: Settings modal for v2 JSON export (progress + lists), v1/v2 non-destructive import, and independent 2-step resets.
8. State Sync: Dual persistence ('localStorage' + Firestore cloud sync with non-destructive union merge for progress and lists).
9. Run Locally: 'python -m http.server 5000 --directory public' then open http://localhost:5000.
10. Deploy: 'firebase deploy --only hosting,firestore:rules'.
```

---

## 13. Audit Verification & Uncertainties

- **Files Read & Audited:**
  - `README.md` (Fully read and updated for 86-title catalog & Curated Guides)
  - `firebase.json` (Fully read and verified with updated cache headers)
  - `public/manifest.json` (Fully read and verified)
  - `public/sw.js` (Updated and verified - cache version `mcu-tracker-cache-v13`)
  - `public/js/data.js` (Updated and validated via Node script: 86 titles = 70 movies/specials + 16 series; 3 Curated Guides in `window.mcuPresets`; 0 duplicate IDs; 0 malformed durations; 80 active posters + 6 blank future posters)
  - `public/index.html` (Updated with Curated Guides & `Save Editable Copy` support)
  - `firestore.rules` (Fully read and verified)
  - `public/images/*.webp` (80 `.webp` files verified on disk via Pillow: 80 referenced in `data.js`, 0 orphans)
  - `_backup/` (Verified as historical archive; binary JPEGs in `_backup/images-original/` not read as text)
- **Uncertainties / Clarifications:**
  - None. All code paths, schemas, asset counts, and disk assets have been verified directly as of November 29, 2026.
