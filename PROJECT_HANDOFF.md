# MCU Universe Tracker — Project Handoff Document

> **Document Version:** 1.0.0  
> **Workspace Path:** `c:\D Folder\Mohamed\Projects\MCU Tracker`  
> **Target Audience:** Incoming AI Assistants & Developers (Zero Prior Knowledge Required)  
> **Primary Technology:** Vanilla JavaScript (ES6+), HTML5, Tailwind CSS, Google Firebase v10.12.2 (Auth & Cloud Firestore), Firebase Hosting  
> **Live Production URL:** [https://mcu-tracker-4cfc3.web.app/](https://mcu-tracker-4cfc3.web.app/)  
> **GitHub Repository:** [https://github.com/Ghandour001/MCU-Tracker.git](https://github.com/Ghandour001/MCU-Tracker.git)

---

## 1. Project Overview

### 1.1 What the Project Is & Purpose
**MCU Universe Tracker** is a zero-build, responsive web application designed as an interactive checklist and watch-time monitor for fans and completionists following the Marvel Cinematic Universe (MCU) and related legacy Marvel cinematic franchises.

The application allows users to:
1. Browse a comprehensive catalogue of 65 Marvel movies organized by Saga and Phase/Group.
2. Track watch progress with real-time percentage indicators and visual card checkmarks.
3. Automatically calculate total watch time (hours and minutes) accumulated versus total released saga duration, automatically omitting unreleased or unannounced ("TBD") films.
4. Seamlessly use the app offline or as a guest using browser `localStorage`.
5. Synchronize their watch checklist to Google Cloud Firestore with 1-click Google Sign-In, using a non-destructive smart union merge algorithm that guarantees guest progress is never overwritten or lost.

### 1.2 Target Users
- Marvel fans conducting comprehensive rewatches or preparing for new cinematic releases.
- Film enthusiasts tracking total hours invested across the Multiverse.
- Casual moviegoers wanting a clean, fast, ad-free reference checklist without account creation barriers.

### 1.3 Key Features
- **Curated 65-Film Multiverse Catalogue:** Divided into 4 Sagas and 8 Phases/Groups spanning the MCU Infinity Saga, Legacy Era (Raimi/Webb Spider-Man, Story Fantastic Four, Fox X-Men/Deadpool/Wolverine), Multiverse Saga, and upcoming Future Films.
- **Dual-Layer Persistence & Smart Merge:** Operates immediately in guest mode via `localStorage` (`mcu_tracker_progress`). When a user signs in via Google (`signInWithPopup`), local progress and Firestore cloud document progress (`users/{userId}`) are union-merged non-destructively.
- **Dynamic Watch Time Calculator:** Real-time duration parser that aggregates viewing minutes (`parseDuration`) and formats them into readable strings (`formatMinutes`), ignoring unreleased films.
- **Zero-Build & Extreme Performance:** Zero compilation, bundling, or npm dependencies required for running or deploying. All posters are local, Pillow-compressed WebP images (<80KB each) with lazy loading (`loading="lazy"`), explicit aspect ratios (2:3), and immutable HTTP caching headers.
- **Ad-Blocker & Offline Resilience:** Employs a self-contained SVG fallback (`placeholder.svg`) for unreleased titles and network image failures, avoiding third-party placeholder services blocked by ad-blockers.
- **Toast Notification Alert System:** Non-blocking floating toast notification alerting users when cloud synchronization fails while keeping local updates intact.
- **SEO & Web Standards Compliant:** Pre-rendered static semantic introductory HTML, Open Graph, Twitter Cards, JSON-LD `WebApplication` schema, `robots.txt`, XML sitemap (`sitemap.xml`), and custom 404 page (`404.html` - *"Lost in the Multiverse"*).

### 1.4 Current State
- **Working:** 
  - Complete catalogue rendering of all 65 movies.
  - LocalStorage toggle, card selection animations, checkmark overlays.
  - Overall progress calculation, group progress counters (`X / Y Watched`), and runtime counters.
  - Google Authentication via popup (`signInWithPopup`) and Cloud Firestore synchronization.
  - Non-destructive union merge between guest state and cloud state.
  - Dark-mode responsive styling across desktop, tablet, and mobile browsers.
  - Fallback error handling for image loading.
  - Firebase Hosting and Firestore security rules deployed and active.
- **Partially Done / Future Scope:**
  - Search and filter bar (e.g., search by title, filter unwatched/watched, sort by release year or IMDb rating).
  - PWA capabilities (Service Worker and `manifest.json` for home-screen installation and full offline caching).
  - Expansion to Marvel television series (Disney+ MCU series like *WandaVision*, *Loki*, *Daredevil: Born Again*).
- **Broken / Missing:**
  - None in core functionality. The app is fully operational in production.

---

## 2. Tech Stack & Dependencies

### 2.1 Core Technologies
The project strictly follows a **Zero-Build Architecture**: there is no Node.js compilation step, bundler (`vite`, `webpack`, `rollup`, `esbuild`), or transpiler (`babel`, `tsc`). Files are served directly as static assets.

| Layer | Technology | Version | Delivery Method | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Markup & Semantics** | HTML5 | Living Standard | Native | Application layout, SEO metadata, JSON-LD schema |
| **Logic & Scripting** | Vanilla JavaScript | ES6+ / ES Modules | Native Browser | DOM manipulation, state management, duration math, Firebase client |
| **CSS Framework** | Tailwind CSS | Latest (Play CDN) | CDN (`https://cdn.tailwindcss.com`) | Utility-first styling with custom theme color configuration |
| **Icons** | Font Awesome Free | 6.4.0 | CDN (`cdnjs.cloudflare.com`) | UI icons (Google logo, checkmarks, clocks, stars, spinners) |
| **Typography** | Google Fonts (Inter) | `400, 500, 600, 700, 900` | CDN (`fonts.googleapis.com`) | Primary sans-serif font family |
| **Auth & Database** | Firebase Modular SDK | **10.12.2** | ESM CDN (`https://www.gstatic.com/firebasejs/10.12.2/`) | Google Authentication & Cloud Firestore client SDK |
| **Asset Formats** | WebP & SVG | WebP / SVG 1.1 | Local static files | Optimized posters (<80KB) and vector icons/placeholders |

### 2.2 Installed Local Tools & Development Environment
The following tooling is installed and verified in this development environment:
- **Node.js:** `v24.18.0` (can be used for local static server e.g. `npx serve`)
- **npm:** `11.16.0`
- **Python:** `3.14.6` (used for `python -m http.server` and image processing)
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
   - Provides immutable asset caching (`Cache-Control: public, max-age=31536000, immutable` for `/images/**`).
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
├── firebase.json                   # Firebase Hosting headers, cache control, and Firestore rules config
├── firestore.rules                 # Cloud Firestore declarative security rules
├── README.md                       # High-level overview and developer documentation
├── .firebase/
│   └── hosting.cHVibGlj.cache      # Internal Firebase CLI deployment cache
├── public/                         # Public web root directory deployed to Firebase Hosting
│   ├── 404.html                    # Dark-themed Marvel 404 page ("Lost in the Multiverse")
│   ├── index.html                  # Single-Page Application (HTML, Tailwind config, dataset, logic)
│   ├── robots.txt                  # Search engine crawler permissions pointing to sitemap
│   ├── sitemap.xml                 # XML sitemap specifying canonical URL and last modified date
│   ├── assets/
│   │   └── icons8-avengers.svg     # Avengers emblem SVG icon (site favicon and social share preview)
│   └── images/
│       ├── placeholder.svg         # Self-contained SVG clapperboard fallback for unreleased/missing posters
│       └── *.webp                  # 59 Pillow-compressed movie posters (400x600, <80KB each)
└── _backup/                        # Historical development reference and raw asset archive
    ├── index.root.old.html         # Early monolithic prototype before refactor
    ├── mcuData.old.js              # Original raw array before saga groupings and Legacy Era additions
    └── images-original/            # 62 original uncompressed JPEG/JPG source movie posters
```

### File-by-File Summary

- **`.firebaserc`**: Stores Firebase project aliases (`default: "mcu-tracker-4cfc3"`).
- **`.gitignore`**: Excludes system logs, Firebase debug logs, `node_modules`, `.env`, and local caches from version control.
- **`firebase.json`**: Configures Firebase deployment parameters; maps `public` as web root, sets 1-year immutable caching on `/images/**`, and references `firestore.rules`.
- **`firestore.rules`**: Production security rules enforcing that users can only read and write their own document in `/users/{userId}` where `request.auth.uid == userId`.
- **`README.md`**: Project documentation covering features, architecture, catalogue overview, run commands, and security schema.
- **`public/404.html`**: Themed fallback page for invalid URLs featuring Marvel styling, an error badge, and a return button.
- **`public/index.html`**: The complete single-page application containing head metadata, static SEO content, the 65-movie dataset, UI rendering loops, progress calculations, and Firebase Auth/Firestore synchronization.
- **`public/robots.txt`**: Standard robots instruction allowing all crawlers access to `/` and referencing the canonical `sitemap.xml`.
- **`public/sitemap.xml`**: XML document listing canonical URL `https://mcu-tracker-4cfc3.web.app/` with weekly change frequency and priority 1.0.
- **`public/assets/icons8-avengers.svg`**: Vector graphic of the Avengers "A" insignia used as favicon and Open Graph preview image.
- **`public/images/placeholder.svg`**: Standalone vector graphic of a Marvel-red clapperboard displaying *"Poster coming soon"*, used when movie artwork is unavailable.
- **`public/images/*.webp` (59 files)**: Optimized posters for released and officially previewed Marvel titles.
- **`_backup/index.root.old.html`**: Archive of the initial codebase featuring legacy Wikipedia image hotlinks and unstable Firebase SDK imports.
- **`_backup/mcuData.old.js`**: Archive of the original 27-movie MCU dataset before catalogue restructuring into 4 sagas.
- **`_backup/images-original/*.jpg`**: Original uncompressed poster files retained for future asset regeneration.

---

## 4. Architecture & Data Flow

> [!NOTE]
> **Clarification regarding Prompt Template Placeholders:**  
> This repository is a client-side static web application with Google Firebase cloud synchronization. It does **not** contain a Telegram bot, Python monitor, Playwright reserver, or SQLite database. Any reference to those technologies in earlier prompt templates originates from a different project. The true architecture is detailed below.

### 4.1 System Component Diagram

```mermaid
flowchart TD
    User["User Browser / Client"]
    LocalStorage[("Browser LocalStorage\n(Key: 'mcu_tracker_progress')")]
    FirebaseCDN["Firebase Hosting CDN\n(Static Assets & WebP Images)"]
    FirebaseAuth["Google Firebase Auth\n(GoogleAuthProvider & signInWithPopup)"]
    Firestore[("Google Cloud Firestore\nDocument: users/{userId}")]

    User -->|"1. Requests static assets"| FirebaseCDN
    FirebaseCDN -->|"2. Returns HTML, SVG, WebP"| User
    User -->|"3. Loads guest checklist"| LocalStorage
    LocalStorage -->|"4. Hydrates UI State"| User
    User -->|"5. Clicks Sign In"| FirebaseAuth
    FirebaseAuth -->|"6. Returns Auth Credential & UID"| User
    User -->|"7. Fetches remote progress"| Firestore
    User -->|"8. Non-Destructive Union Merge"| User
    User -->|"9. Writes merged progress"| Firestore
    User -->|"10. Caches merged progress"| LocalStorage
    User -->|"11. Toggle Movie Card"| LocalStorage
    User -.->|"12. Real-time background sync (if authenticated)"| Firestore
```

### 4.2 Script Execution & Lifecycle Stages

`public/index.html` employs a two-stage script lifecycle to ensure fast initial page load and graceful degradation:

```mermaid
sequenceDiagram
    autonumber
    actor Browser
    participant S1 as Script 1 (Standard JS)
    participant DOM as HTML DOM
    participant LS as LocalStorage
    participant S2 as Script 2 (ES Module)
    participant FB as Firebase Auth & Firestore

    Browser->>S1: Executes synchronous script
    S1->>S1: Initializes mcuData (65 movies)
    S1->>S1: Calculates totalMovies (65) & totalSagaMinutes
    S1->>LS: loadProgress() retrieves 'mcu_tracker_progress'
    S1->>DOM: renderUI() builds movie cards, posters, checkmarks
    S1->>DOM: updateUIState() updates percentage, counts, watch time
    S1->>DOM: Hides #loading-state, shows #movies-container
    
    Browser->>S2: Executes deferred ES Module script
    S2->>FB: initializeApp(firebaseConfig)
    S2->>FB: Attaches onAuthStateChanged listener
    S2->>S1: Wraps window.toggleMovie with Firestore setDoc
    
    opt When User Signs In
        S2->>FB: signInWithPopup(auth, provider)
        FB-->>S2: user credentials (UID, displayName)
        S2->>FB: getDoc(users/{uid})
        S2->>S2: Performs non-destructive union merge
        S2->>FB: setDoc(users/{uid}, mergedProgress)
        S2->>LS: Saves mergedProgress to local storage
        S2->>DOM: Updates UI and changes #auth-btn text
    end
```

### 4.3 Data Models & Schemas

#### 1. In-Memory Movie Object (`mcuData`)
The catalog is defined as an array of Saga objects:
```typescript
interface Movie {
  id: string;          // Unique slug e.g. "im1", "sm02", "av5"
  title: string;       // Display title e.g. "Iron Man"
  year: string;        // Release year e.g. "2008" or "TBD"
  duration: string;    // Runtime e.g. "2h 6m" or "TBD"
  imdb: string;        // Rating e.g. "7.9" or "N/A"
  poster: string;      // Relative path e.g. "images/iron-man-2008.webp" or ""
}

interface MovieGroup {
  phase: string;       // Group label e.g. "Phase 1", "Spider-Man Series"
  title: string;       // Subtitle e.g. "Avengers Assembled", "Classic & Amazing"
  movies: Movie[];
}

interface Saga {
  saga: string;        // Saga title e.g. "The Infinity Saga"
  subtitle: string;    // Optional subtitle e.g. "Foundations of the Multiverse"
  groups: MovieGroup[];
}
```

#### 2. Local Storage Schema
- **Key:** `'mcu_tracker_progress'`
- **Type:** Stringified JSON object
- **Format:**
  ```json
  {
    "im1": true,
    "ih": false,
    "sm02": true,
    "av5": false
  }
  ```

#### 3. Cloud Firestore Schema
- **Path:** `users/{userId}`
- **Security Rule:** Enforced ownership (`request.auth.uid == userId`)
- **Document Payload:**
  ```json
  {
    "progress": {
      "im1": true,
      "ih": false,
      "sm02": true,
      "logan": true
    }
  }
  ```

---

## 5. Key Code Details

### 5.1 Movie Duration Parser & Formatter (`public/index.html`)

`parseDuration` extracts hours and minutes using regular expressions. It specifically treats unreleased movies marked with `"TBD"` or empty strings as `null`, ensuring they are excluded from the total minute calculation:

```javascript
// Lines 768-775
function parseDuration(durationStr) {
    if (!durationStr || durationStr === "TBD") return null;
    const hMatch = durationStr.match(/(\d+)h/);
    const mMatch = durationStr.match(/(\d+)m/);
    const hours = hMatch ? parseInt(hMatch[1], 10) : 0;
    const mins = mMatch ? parseInt(mMatch[1], 10) : 0;
    return hours * 60 + mins;
}

// Lines 777-781
function formatMinutes(totalMins) {
    const h = Math.floor(totalMins / 60);
    const m = totalMins % 60;
    return m ? `${h}h ${m}m` : `${h}h`;
}
```

### 5.2 Dynamic UI Rendering (`renderUI`)
- **Lines 824-933:** Traverses `mcuData`, creating semantic `<section>` and grid containers (`grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5`).
- **Image Fallback Strategy:** If `movie.poster` is empty, it assigns `images/placeholder.svg`. Furthermore, an `onerror` handler protects against failed loads:
  ```html
  <img src="${imageSrc}" 
       loading="lazy" 
       width="400" 
       height="600" 
       onerror="this.onerror=null; this.src='images/placeholder.svg';" 
       onload="document.getElementById('spinner-${movie.id}').style.display='none'" 
       alt="${movie.title} poster" 
       class="poster-image w-full h-full object-cover opacity-80 group-hover:opacity-100 z-10 relative" 
       id="img-${movie.id}">
  ```

### 5.3 UI State Updates & Runtime Aggregation (`updateUIState`)
- **Lines 943-1003:** Iterates over all movie cards to apply active styles:
  - Adds `border-marvel`, removes `border-gray-800`.
  - Removes `opacity-0`, adds `opacity-100` to overlay.
  - Transforms checkmark icon from `scale-50` to `scale-100`.
  - Aggregates `totalWatched` and `watchedMinutes`.
  - Computes overall percentage: `Math.round((totalWatched / totalMovies) * 100)`.
  - Updates progress bar width: `style.width = '${progressPercent}%'`.
  - Updates runtime badge: `${formatMinutes(watchedMinutes)} watched of ${formatMinutes(totalSagaMinutes)}`.

### 5.4 Smart Non-Destructive Cloud Merge Algorithm (`public/index.html`)

When a user logs in, the app must not overwrite the cloud with guest progress (which might be empty), nor overwrite local guest work with outdated cloud data. It executes a mathematical union:

```javascript
// Lines 1084-1094
const localStored = localStorage.getItem('mcu_tracker_progress');
const localProgress = localStored ? JSON.parse(localStored) : {};
const cloudProgress = docSnap.exists() ? (docSnap.data().progress || {}) : {};
const mergedProgress = { ...localProgress, ...cloudProgress };

// A movie counts as watched if either source marked it true
Object.keys(localProgress).forEach(id => {
    if (localProgress[id]) mergedProgress[id] = true;
});

window.userProgress = mergedProgress;
await setDoc(docRef, { progress: mergedProgress }, { merge: true });
localStorage.setItem('mcu_tracker_progress', JSON.stringify(mergedProgress));
window.updateUIState();
```

### 5.5 Monkey-Patching / Decorator on `toggleMovie`

To allow the synchronous script to declare `window.toggleMovie` while the modular Firebase script adds asynchronous cloud synchronization, the module decorates the function:

```javascript
// Lines 1115-1130
const originalToggleMovie = window.toggleMovie;
window.toggleMovie = async function(movieId) {
    originalToggleMovie(movieId); // 1. Instant local state update & UI redraw
    
    if (currentUser) {            // 2. Background cloud persistence
       try {
           await setDoc(doc(db, "users", currentUser.uid), {
               progress: window.userProgress
           }, { merge: true });
       } catch (error) {
           console.error("خطأ في حفظ البيانات:", error);
           showSyncErrorToast("Couldn't sync your progress to the cloud. It's saved locally.");
       }
    }
};
```

### 5.6 Toast Notification System (`showSyncErrorToast`)
- **Lines 1034-1055 & 1134-1137:** Manages a non-blocking toast alert (`#sync-toast`) in the bottom-right corner.
- Resets previous timeouts via `clearTimeout(toastTimeout)` if multiple errors occur.
- Automatically hides after 4000 milliseconds using Tailwind transitions (`translate-y-8 opacity-0 pointer-events-none`).

### 5.7 Cloud Firestore Security Rules (`firestore.rules`)
```javascript
// Lines 1-11
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```
- **Rule Analysis:** Authenticated users can only read and write their own document matching their UID. Unauthenticated access and traversal of arbitrary collections are completely blocked.

---

## 6. UI / Design & User Interaction

### 6.1 Visual Design System
- **Background Palette:** `#0f0f13` (Main background `darkbg`), `#1a1a24` (Card container `cardbg`), `#272733` (Card borders).
- **Brand Accents:** `#e23636` (Marvel Red), with hover state `#c52b2b`.
- **Typography:** Google Fonts *Inter* with weights 400 (Body), 500/600 (Meta), 700 (Headings), and 900 (Logo and emphasis).
- **Component Geometry:** 
  - Movie cards: 2:3 aspect ratio (`aspect-[2/3]`), `rounded-xl`, subtle border (`border-gray-800`).
  - Overlay: Backdrop blur (`backdrop-blur-[2px]`), dark vignette (`bg-black/65`), central red circular badge with checkmark (`w-14 h-14`).
  - Progress bar: Pill-shaped (`rounded-full`), smooth duration transition (`duration-700 ease-out`).

### 6.2 User Interaction Flow
1. **Landing:** User opens the site. The static header and intro text render instantly. The loading spinner `#loading-state` spins briefly until `renderUI()` generates the cards and reveals `#movies-container`.
2. **Checking Movies:** Clicking a card triggers `toggleMovie(id)`. The card smoothly scales up (`scale(1.03)`), the border illuminates Marvel red, and the checkmark overlay pops in (`scale-100 opacity-100`). The header progress bar animates forward, and the watch-time updates.
3. **Authentication:** 
   - Clicking `#auth-btn` opens a Google OAuth popup.
   - Upon authentication, `#auth-btn` updates to show a sign-out icon and the user's first name (e.g., `<i class="fas fa-sign-out-alt"></i> Mohamed`).
   - Progress is automatically merged and synced.
4. **Network Interruptions:** If a user loses connectivity or Firestore throws an error, the floating toast alert slides in for 4 seconds stating: *"Couldn't sync your progress to the cloud. It's saved locally."* Local progress remains fully interactive.

---

## 7. Configuration & Environment

### 7.1 Environment Variables & Secret Handling
Because MCU Tracker is a **client-side static single-page application**, it has **no server-side `.env` runtime dependencies**. 

The Firebase credentials in `public/index.html` are standard client identifiers required by the Firebase Web SDK to route requests to the Google Cloud backend:
- `apiKey`: Google Cloud API key for Firebase Authentication.
- `authDomain`: Domain for OAuth redirects and auth handlers (`mcu-tracker-4cfc3.firebaseapp.com`).
- `projectId`: Google Cloud project identifier (`mcu-tracker-4cfc3`).
- `storageBucket`: Cloud Storage bucket URI.
- `messagingSenderId`: Firebase Cloud Messaging sender ID.
- `appId`: Web app instance identifier.

> [!IMPORTANT]
> In Firebase Web applications, client API keys are public by design. Application security is enforced by:
> 1. **Firestore Security Rules** (`firestore.rules`) requiring `request.auth.uid == userId`.
> 2. **Firebase Console Authorized Domains:** Only whitelisted domains can execute OAuth sign-in with this app ID.

### 7.2 Application Constants
- `SITE_DOMAIN` (`public/index.html`, line 144): Base canonical domain string (`"https://mcu-tracker-4cfc3.web.app"`). If moving to a custom domain, update this constant, `public/robots.txt`, and `public/sitemap.xml`.
- `STORAGE_KEY` (`public/index.html`, line 757): Key for browser storage (`'mcu_tracker_progress'`).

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
      }
    ]
  }
}
```

---

## 8. How to Run, Build & Deploy

### 8.1 Prerequisites
Any standard modern web browser (Chrome, Firefox, Edge, Safari, Brave) and at least one local HTTP server tool.

### 8.2 Running Locally

Because the project uses ES Modules, opening `public/index.html` directly via `file:///` is restricted by browser CORS security policies. Use one of the following methods:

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
```

Verify active project:
```powershell
firebase use default
# Should output: Active project: mcu-tracker-4cfc3
```

Deploy both Hosting and Firestore Security Rules:
```powershell
firebase deploy --only hosting,firestore:rules
```

Deploy Hosting only:
```powershell
firebase deploy --only hosting
```

Deploy Firestore Rules only:
```powershell
firebase deploy --only firestore:rules
```

---

## 9. History & Recent Architectural Decisions

1. **Migration from Remote Wikipedia Hotlinks to Local WebP Posters:**
   - *Previous state:* Posters were referenced using dynamic Wikipedia image URLs (`wikiBase + "..." + wikiEnd`).
   - *Issue:* High failure rate, hotlink blocking, slow image loading, rate limiting, and ad-blocker blocking.
   - *Fix:* Downloaded all source posters into `_backup/images-original/`, converted them to WebP using Python Pillow (dimensions 400x600, quality 80, file sizes <80KB), stored in `public/images/`, and configured 1-year immutable caching headers in `firebase.json`.
2. **Resolution of Firebase Modular SDK Version Mismatch:**
   - *Previous state:* Code in `_backup/index.root.old.html` imported mismatched Firebase versions (`12.17.0` for core app and `10.x.x` for auth/firestore), causing initialization failures.
   - *Fix:* Standardized all Firebase imports to official stable release `10.12.2`.
3. **Switch to Popup Authentication (`signInWithPopup`):**
   - *Previous state:* Early prototypes tested redirect authentication.
   - *Issue:* Redirecting caused full page reloads, wiping out local in-memory states and disrupting mobile user experiences.
   - *Fix:* Standardized on `signInWithPopup(auth, provider)` across all devices.
4. **Introduction of the Smart Union Merge:**
   - *Previous state:* Logging in would either overwrite guest progress or ignore cloud progress.
   - *Fix:* Developed a mathematical union merge on `onAuthStateChanged`. Movies marked as watched in either the local storage or the Firestore document remain checked.
5. **Catalogue Restructuring & Legacy Era Expansion:**
   - *Previous state:* Only tracked core MCU films (27 movies).
   - *Fix:* Expanded dataset to 65 movies across 4 Sagas, incorporating the Legacy Era (Tobey Maguire / Andrew Garfield Spider-Man movies, classic Fantastic Four, and the complete Fox X-Men / Deadpool universe) leading into *Deadpool & Wolverine* and *Avengers: Secret Wars*.
6. **Robust Duration Math & TBD Handling:**
   - Added regex-based `parseDuration` and `formatMinutes` with explicit safeguards returning `null` on `"TBD"` entries to prevent `NaN` in runtime counters.
7. **Ad-Blocker Proof Fallback (`placeholder.svg`):**
   - Created a local vector SVG placeholder to prevent broken image states when tracking unreleased films or when running under strict privacy shields (Brave, uBlock Origin).

---

## 10. Known Issues, Bugs & TODO

### 10.1 Known Limitations & Code Smells
1. **Catalog Hardcoded in HTML:**
   - `mcuData` resides directly inside `<script>` in `public/index.html` (lines 147–752). Updating a release date or adding a film requires editing HTML and redeploying.
2. **Global Variable Bridging:**
   - To bridge the classic `<script>` (which renders the DOM immediately) with the `<script type="module">` (which connects to Firebase), variables and functions (`window.userProgress`, `window.toggleMovie`, `window.updateUIState`) are bound to the `window` object.
3. **Single Firestore Document Scale:**
   - All movie IDs are stored in a single map in `users/{userId}`. While perfectly fine for 65 movies (~2 KB payload), if user ratings, notes, or reviews are added later, document size limits (1MB) should be considered.
4. **Absence of Service Worker / PWA Manifest:**
   - While assets cache via HTTP headers, the site lacks an offline service worker and `manifest.json`, preventing home-screen installation as a native-like PWA.
5. **Absence of Movie Search & Filter Controls:**
   - Currently, users must scroll through the entire page. There is no instant title search, phase filter, or toggle to hide already-watched films.

### 10.2 Prioritized Suggested Next Steps

| Priority | Task | Description | File(s) Affected |
| :---: | :--- | :--- | :--- |
| **P1** | **Extract `mcuData` into separate module** | Move catalog array to `public/js/data.js` or `public/data/movies.json` to keep HTML lean and allow easy content updates. | `public/index.html`, `public/js/data.js` |
| **P2** | **Add Search & Filter Controls** | Add a search bar in the header to filter titles dynamically, plus toggle buttons: `All`, `Unwatched Only`, and `Filter by Saga`. | `public/index.html` |
| **P3** | **Implement PWA Support** | Add `manifest.json`, icons (192px/512px), and a lightweight Service Worker for offline availability. | `public/manifest.json`, `public/sw.js`, `public/index.html` |
| **P4** | **Add Data Export / Import** | Provide a settings modal allowing users to download their progress as a `.json` backup file or restore from one. | `public/index.html` |
| **P5** | **Optional Disney+ Series Toggle** | Add an optional section or tab for Marvel Studios Disney+ series (*WandaVision*, *Loki*, *Moon Knight*, etc.). | `public/index.html` |

---

## 11. Conventions & Gotchas

1. **Zero-Build Rule:**
   - Never add an `npm build` or compilation step unless explicitly authorized by the project owner. The deployment pipeline expects static assets directly in `public/`.
2. **Script Execution Sequence:**
   - Do not merge the two `<script>` tags in `public/index.html` without care. The first tag renders the DOM synchronously before Firebase initializes, ensuring fast First Contentful Paint (FCP). The second tag is an ES Module (`type="module"`) that handles auth asynchronously.
3. **Image Dimensions & Aspect Ratios:**
   - Always maintain the `2:3` aspect ratio for movie posters (`width="400" height="600"`). When adding new posters, compress them to WebP below 80KB to maintain sub-second load times.
4. **Duration Parsing Syntax:**
   - Movie durations must follow the format `"<hours>h <minutes>m"` (e.g., `"2h 14m"`) or `"TBD"`. Any other syntax may fail regex matching in `parseDuration`.
5. **Firebase Domain Whitelisting:**
   - If deploying to a new custom domain, that domain **must** be added to the Google Firebase Console under **Authentication > Settings > Authorized domains**; otherwise, `signInWithPopup` will reject the request with `auth/unauthorized-domain`.
6. **Date & Timezone Reference:**
   - Release years are strings (`"2008"`, `"2026"`, `"TBD"`). No time-zone specific offsets are required for movie tracking.
7. **Color Scheme Integrity:**
   - Custom Tailwind colors (`marvel: '#e23636'`, `darkbg: '#0f0f13'`, `cardbg: '#1a1a24'`) must be respected across all new components to maintain visual cohesion.

---

## 12. Quick-Start Summary

```markdown
1. Project: MCU Universe Tracker (Zero-build Marvel movie checklist & watch-time calculator).
2. Stack: Vanilla JavaScript (ES6+), HTML5, Tailwind CSS (Play CDN), Font Awesome 6.4.0, Google Fonts Inter.
3. Cloud & DB: Firebase Auth (Google Sign-In via popup) and Cloud Firestore (users/{userId}), Firebase Hosting.
4. Dataset: 65 films across 4 Sagas (The Infinity Saga, The Legacy Era, The Multiverse Saga, Future Films).
5. State: Dual-layer persistence (localStorage 'mcu_tracker_progress' + Firestore cloud sync with non-destructive union merge).
6. Assets: 59 local Pillow-compressed WebP posters (<80KB each) + offline SVG fallback ('placeholder.svg').
7. Run Locally: 'python -m http.server 5000 --directory public' then open http://localhost:5000.
8. Deploy: 'firebase deploy --only hosting,firestore:rules'.
9. Security: Strict owner-only firestore.rules ('request.auth.uid == userId').
10. Note: No Telegram bot or Playwright reserver exists here; this is a pure web-based movie tracker.
```

---

## 13. Audit Verification & Uncertainties

- **Files Read & Audited:**
  - `README.md` (Fully read and verified)
  - `firebase.json` (Fully read and verified)
  - `.firebaserc` (Fully read and verified)
  - `firestore.rules` (Fully read and verified)
  - `.gitignore` (Fully read and verified)
  - `public/robots.txt` (Fully read and verified)
  - `public/sitemap.xml` (Fully read and verified)
  - `public/404.html` (Fully read and verified)
  - `public/index.html` (All 1,139 lines fully read and analyzed)
  - `public/images/placeholder.svg` (Fully read and verified)
  - `public/assets/icons8-avengers.svg` (Fully read and verified)
  - `public/images/*.webp` (All 59 image files verified on disk against `mcuData`)
  - `_backup/index.root.old.html` & `_backup/mcuData.old.js` (Historical comparison conducted)
- **Unread Files:**
  - Binary JPEG files in `_backup/images-original/` were not parsed as text, as they are raw historical image files.
- **Uncertainties / Clarifications:**
  - None. All code paths, schemas, and assets have been verified directly against disk and Git version history.
