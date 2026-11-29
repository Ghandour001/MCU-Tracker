# 🎬 MCU Universe Tracker

<p align="center">
  <img src="public/assets/icons8-avengers.svg" alt="MCU Universe Tracker Logo" width="90" height="90" />
</p>

<p align="center">
  <strong>A modern, zero-build Marvel Cinematic Universe and Legacy Marvel tracker.</strong><br>
  Track every film and essential television series across the Multiverse with live stats, runtime calculations, instant search, JSON backup, and seamless Google Cloud synchronization.
</p>

<p align="center">
  <a href="https://mcu-tracker-4cfc3.web.app/"><img src="https://img.shields.io/badge/Live%20Demo-Firebase%20Hosting-e23636?style=for-the-badge&logo=firebase&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Vanilla%20JS-Zero%20Build-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="Vanilla JS" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-Dark_Mode-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Cloud%20Firestore-Synced-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firestore" />
  <img src="https://img.shields.io/badge/PWA-Offline%20Ready-4285F4?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA" />
</p>

---

## 🌟 Highlights & Features

- **🎞️ Complete 86-Title Universe Catalogue (70 Movies/Specials + 16 Essential Series Entries):**
  - **The Infinity Saga** (Phases 1–3: 23 movies + 6 series seasons interleaved in chronological watch order, including *The Defenders*)
  - **The Legacy Era — Foundations of the Multiverse** (24 films across *Blade* (1998), Raimi/Webb *Spider-Man* series, Sony *Venom* trilogy, classic *Fantastic Four*, and the Fox *X-Men* universe)
  - **The Multiverse Saga** (Phases 4–6: 18 movies/specials + 10 series entries interleaved across the Post-Blip timeline through the Multiverse climax)
  - **Future Releases** (5 announced future titles including *Black Panther 3*, *Armor Wars*, *Blade*, and upcoming mutant films)
  - **Chronological Interleaving:** Multi-season series (*Daredevil*, *The Punisher*, *Daredevil: Born Again*) are split into distinct season cards placed exactly where they occur in the timeline, with *Loki* (Seasons 1–2) unified as a complete 12-episode arc in Phase 4.
- **🗂️ Media Type Tab Navigation & Dynamically Scoped Statistics:**
  - Dedicated tabs for **All (86)**, **Movies (70)**, **Series (16)**, and **My Lists** with persistent selection stored in `localStorage`.
  - Progress bar, completion percentage, and watch-time runtime calculations dynamically scope to the active tab, curated guide, or custom list.
  - Smart container hiding: When the **Series** or **My Lists** tab is active, phases or sagas without matching titles are cleanly and automatically hidden.
- **🔖 Built-In Curated Guides & Custom Watchlists ("My Lists"):**
  - **3 Built-In Curated Guides (`window.mcuPresets`):** Jump straight into *Infinity Saga Essentials* (18 titles), *Street-Level & Defenders* (11 titles), or *Multiverse & X-Men Saga* (20 titles) with 1-click **Save Editable Copy** cloning into your editable lists.
  - **Single Source of Truth:** Create, rename, and delete named custom watchlists referencing official catalog titles so watched states stay 100% synchronized globally.
  - **Bulk Picker & Quick Card Bookmark:** Manage lists effortlessly via the searchable **Edit Titles** modal or via the quick-bookmark icon on every card.
  - **Chronological Ordering & Scoped Stats:** Guides and custom lists preserve canonical MCU chronology, support live search (`/`) & status filters, and compute scoped completion percentages and watch time.
- **⚡ Instant Live Search & Status Filtering:**
  - Real-time instant title and year search with **`/` keyboard shortcut** to quick-focus and `Escape` to clear.
  - Quick watch-status pills (**All Status**, **Unwatched**, **Watched**).
  - Clean animated empty state with a single-click **Reset Filters** button when no titles match.
- **💾 Complete Data Management & Backup Modal:**
  - **Export JSON Backup (v2):** Download both your watch progress and custom lists to a timestamped JSON file (`mcu-tracker-backup-YYYY-MM-DD.json`).
  - **Import JSON Backup:** Non-destructively merges both v2 (`{ version: 2, progress, lists }`) and legacy v1 backups into local and cloud data.
  - **Independent Double-Confirmation Resets:** Separate 2-step safety resets for Watch Progress and Custom Lists with 4-second safety timers.
- **📱 Progressive Web App (PWA) & Offline Shell:**
  - Full PWA support with `manifest.json` and standalone app display.
  - Service Worker (`sw.js`) provides offline caching for app shell and assets using cache-first for images and network-first for core code.
  - **Explicit Cloud Bypass:** Service Worker strictly never intercepts Firebase Auth, Cloud Firestore, or Google API network requests.
- **📊 Real-Time Watch Progress & Runtime Calculator:**
  - Interactive visual cards with custom checkmark overlays and Marvel-red active borders.
  - Phase-by-phase / group-by-group counters (`X / Y Watched`).
  - Total watch-time calculator (`Xh Ym watched of Zh Zm`) automatically excluding unreleased ("TBD") titles.
- **☁️ Cloud Sync with Non-Destructive Guest Merge:**
  - Works immediately offline or as a guest using `localStorage`.
  - 1-Click **Google Sign-In** via Firebase Authentication (`signInWithPopup`).
  - **Smart Merge Algorithm:** Signing in merges your local guest progress with existing cloud data (movies marked in either source remain checked; your progress is never wiped).
- **🚀 Zero-Build Architecture & Performance:**
  - Single-page application requiring **zero npm build steps, compilers, or bundlers**.
  - Local, high-performance WebP posters with `loading="lazy"`, explicit dimensions to prevent Cumulative Layout Shift (CLS), and immutable HTTP caching headers.
  - **Image Resilience:** Native SVG fallback handles unreleased titles or missing posters without layout shifts or network errors.

---

## 🧱 Project Architecture & File Tree

```text
MCU-Tracker/
├── .firebase/                      # Firebase CLI runtime cache
├── .firebaserc                     # Active Firebase project alias (mcu-tracker-4cfc3)
├── .gitignore                      # Git ignore file for logs, cache, and secrets
├── firebase.json                   # Hosting headers, caching rules, and Firestore configuration
├── firestore.rules                 # Cloud Firestore security rules
├── public/                         # Production assets deployed to Firebase Hosting
│   ├── 404.html                    # Dark-themed Marvel 404 page ("Lost in the Multiverse")
│   ├── index.html                  # Single-Page Application (HTML + Tailwind + Firebase)
│   ├── manifest.json               # Progressive Web App (PWA) web manifest
│   ├── sw.js                       # Service Worker for offline shell and image caching
│   ├── robots.txt                  # Search engine crawler instructions pointing to sitemap
│   ├── sitemap.xml                 # XML sitemap with canonical domain and lastmod timestamps
│   ├── assets/
│   │   └── icons8-avengers.svg     # Avengers SVG favicon & PWA app icon
│   ├── images/
│   │   ├── *.webp                  # 80 optimized local WebP posters (<80KB each)
│   │   └── placeholder.svg         # Self-contained offline SVG placeholder
│   └── js/
│       └── data.js                 # Master dataset for 86 Marvel titles (window.mcuData) + 3 Curated Guides (window.mcuPresets)
└── _backup/                        # Safe historical archive (preserves old datasets & original images)
    ├── index.root.old.html
    ├── mcuData.old.js
    └── images-original/
```

---

## 🗺️ Master Catalog Breakdown

```text
THE INFINITY SAGA (23 films + 6 series seasons)
  ├── Phase 1 — Avengers Assembled (6 films)
  ├── Phase 2 — Age of Miracles (6 films + Daredevil S1)
  └── Phase 3 — The Infinity War (11 films + Daredevil S2, The Defenders, Punisher S1, Daredevil S3, Punisher S2)

THE LEGACY ERA — FOUNDATIONS OF THE MULTIVERSE (24 films)
  ├── Classic Marvel (1 film: Blade 1998)
  ├── Spider-Man Series (5 films: Raimi Trilogy + The Amazing Spider-Man 1 & 2)
  ├── Venom Series (3 films: Venom Trilogy)
  ├── Fantastic Four (2 films: Story duology)
  └── X-Men Universe (13 films: X-Men, Wolverine Trilogy, Prequels, Deadpool 1 & 2, Logan, New Mutants)

THE MULTIVERSE SAGA (18 films/specials + 10 series entries)
  ├── Phase 4 — A New Universe (8 films/specials + WandaVision, The Falcon and the Winter Soldier, Loki Seasons 1–2, Hawkeye, Moon Knight, Ms. Marvel)
  ├── Phase 5 — The Multiverse Saga Begins (6 films + Agatha All Along, Daredevil: Born Again S1)
  └── Phase 6 — Climax of the Multiverse (4 films + Daredevil: Born Again S2, Vision Quest)

FUTURE FILMS — BEYOND THE MULTIVERSE (5 films)
  └── Upcoming Projects (Black Panther 3, Armor Wars, Blade, Shang-Chi 2, X-Men)
```

---

## ⚡ Tech Stack & Architecture

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Frontend Core** | Vanilla JavaScript (ES6+) | Native browser execution, Zero-Build, no bundlers |
| **Dataset** | `public/js/data.js` | Synchronous standalone master catalog (`window.mcuData`) |
| **Styling** | Tailwind CSS CDN | Custom Marvel theme extensions (`marvel: #e23636`, `darkbg: #0f0f13`, `cardbg: #1a1a24`) |
| **Typography** | Google Fonts | [Inter](https://fonts.google.com/specimen/Inter) (`wght@400;500;700;900`) |
| **Icons** | Font Awesome Free 6.4.0 | SVG/Webfont CDN |
| **PWA & Offline** | Service Worker & Manifest | Standalone display, offline app shell cache, instant loads |
| **Auth & Database** | Google Firebase v10.12.2 | Modular SDK (`firebase-auth`, `firebase-firestore`) |
| **Hosting & CDN** | Firebase Hosting | HTTP/2, global SSL, immutable asset caching headers |
| **Assets** | WebP & Vector SVG | Optimized WebP posters and zero-dependency SVG fallbacks |

---

## 🔒 Security & Data Model

### Cloud Firestore & LocalStorage Schema
Guest data is persisted locally in `localStorage` under `'mcu_tracker_progress'` (watched map), `'mcu_tracker_lists'` (custom watchlists array), `'mcu_tracker_media_tab'`, and `'mcu_tracker_active_list'`. When signed in, data syncs to the `users` collection keyed by Firebase Auth `UID`:

```json
// Collection: users/{userId}
{
  "progress": {
    "im1": true,
    "ih": false,
    "s_dd_s1": true,
    "s_wv": true,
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

### Security Rules (`firestore.rules`)
```javascript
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

---

## 🛠️ How to Run Locally

Because this project is zero-build, no `npm install` or compilation step is required.

### Option 1: Python Static Server (Quickest)
```powershell
python -m http.server 5000 --directory public
```
Visit `http://localhost:5000` in your browser.

### Option 2: Node.js Serve
```powershell
npx serve public
```

### Option 3: Firebase Local Emulator
To test both Firebase Hosting and Firestore security rules locally:
```powershell
firebase emulators:start
```

---

## 🚀 Deployment

To deploy updates to Firebase Hosting and update Firestore rules:

```powershell
firebase deploy --only hosting,firestore:rules
```

Or deploy hosting only:
```powershell
firebase deploy --only hosting
```

---

## 💡 Configuration Guide

- **Live Canonical Domain:** Defined in [`public/index.html`](public/index.html) under the `SITE_DOMAIN` meta and script constant (`https://mcu-tracker-4cfc3.web.app/`).
- **Firebase Credentials:** Configured directly in the ES module script in [`public/index.html`](public/index.html).
- **Offline & Service Worker:** Cache versioning is defined in [`public/sw.js`](public/sw.js) via `CACHE_NAME`.
- **PWA Configuration:** Web app manifest metadata and icons are configured in [`public/manifest.json`](public/manifest.json).

---

## 📄 License

This project is open-source and intended for educational and personal entertainment purposes. All movie and series titles, character names, and poster artworks are trademarks and copyright of Marvel Studios, Sony Pictures, 20th Century Studios, and their respective owners.
