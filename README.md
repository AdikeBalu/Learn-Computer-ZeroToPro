# Zero-to-Pro Computer & Internet Learning Guide (Windows 11)

A **100% offline-capable Interactive Web App & Progressive Web App (PWA)** designed to take learners from **Absolute Zero (Pre-Beginner) to Pro** on Windows 11 and the modern internet—including India-specific digital workflows (**UPI, DigiLocker, IRCTC, UMANG, Aadhaar e-Sign/OTP, and the 1930 Cyber Crime Helpline**).

---

## Highlights & Features

- **102 Bite-Sized Micro-Lessons (A–G Structure):** Every lesson follows a consistent 7-part learning flow:
  - **A.** Learning Objectives
  - **B.** Plain-English Concept Explanation (+ Visual SVG Diagram)
  - **C.** Step-by-Step Practical Walkthrough
  - **D.** Real-World Example
  - **E.** Hands-On Practice Checklist
  - **F.** Common Mistakes & Quick Fixes
  - **G.** Auto-Graded Knowledge Check Quiz
- **17 Custom Zoomable SVG Diagrams:** Crisp, theme-aware vector diagrams (Windows Desktop, File Paths, Snap Layouts, Excel Grid, 3-2-1 Backup, CLI Syntax, LAN vs. WAN, Passkeys vs. Passwords, URL Anatomy, UPI PIN Rule, and more) with click-to-zoom lightbox and a dedicated **Visual Diagrams Gallery**.
- **5 Zero-Risk Interactive Practice Sandboxes:**
  1. **Mouse & Typing Lab** — Single-click, double-click, right-click (plus long-press on touch), drag & drop (plus tap-to-move), and home-row typing accuracy drill.
  2. **Safe Windows Terminal Simulator** — Practice `dir`, `cd`, `mkdir`, `ipconfig`, `ping`, `systeminfo`, and `winget` in a safe mock PowerShell window.
  3. **Offline Mock Web Form** — Practice required fields, date pickers, dropdowns, simulated file uploads, and validation errors.
  4. **Mock UPI & Card Checkout (₹0 Simulated)** — Learn HTTPS lock checks, domain verification, UPI PIN sending-only safety, and 3D-Secure OTP.
  5. **Line-by-Line Phishing & UPI Scam Detector** — Inspect 6 realistic SMS, Email, and UPI scam scenarios and tap individual red-flag lines for instant feedback.
- **4 Live Keyboard Shortcut Trainers (58+ Shortcuts):** Practice shortcuts directly on your keyboard (with an OS-key simulator button for keys like `Win + E` or `Alt + Tab`).
- **Mobile-First PWA Experience:**
  - Floating 5-tab mobile bottom dock (**Home, Lessons, Visuals, Labs, More**)
  - Home **SVG Progress Ring** dashboard with live lesson, shortcut, and scam-check KPIs
  - Touch **swipe left/right** navigation between lessons
  - Offline **Service Worker (`sw.js`)** + Web App Manifest (`manifest.json`) for 1-tap home-screen installation
- **Print-to-PDF & Accessibility:** Dark/Light theme, 4 font sizes (`A-` / `A+`), `/` instant global search, and dedicated print stylesheets for clean PDF cheat sheets.
- **100% Private & Local:** Zero external CDNs, zero tracking, zero backend servers. All progress is saved locally in your browser's `localStorage`.

---

## Curriculum Overview

| Section | Focus Area | Lessons | Extras |
| :--- | :--- | :---: | :--- |
| **Section 1: Beginner** | First-Time Setup, Safety Nets, Hardware, Windows 11 Basics, Mouse & Keyboard, Files & Folders | **25** | Mouse & Typing Lab, Shortcut Trainer, Final Project |
| **Section 2: Intermediate** | Snap Layouts, Smart File Search, OneDrive, Word/Excel/Google Docs, PC Maintenance | **20** | Shortcut Trainer, Final Project |
| **Section 3: Pro** | Windows Internals, PowerShell & `winget`, Networking & DNS, Passkeys & Backups, Automation | **20** | Safe Terminal Simulator, Shortcut Trainer, Final Project |
| **Section 4: Internet** | Browsers, Tabs & Downloads, **All 20 Everyday Internet Activities** (UPI, DigiLocker, IRCTC, Maps, Video Calls, Forms), Cyber Safety | **37** | Mock Form, Mock Checkout, Line-by-Line Phishing Lab, Final Project |
| **Reference & Print Pack** | Master Shortcut Sheet, 45-Term Glossary, Troubleshooting Guides, Printable Checklists, Free Apps | **5 Views** | 1-Click Print / Save as PDF |

---

## Project Structure

```text
├── index.html          # Self-contained PWA entry point (all 102 lessons, 17 SVGs, 5 labs)
├── manifest.json       # Web App Manifest for Android, iOS & Desktop installation
├── sw.js               # Service Worker for full offline caching
├── icons/
│   ├── icon-192.png    # App icon (192x192)
│   └── icon-512.png    # App icon (512x512, maskable)
└── README.md           # Project documentation
```

---

## Deploy & Install as a Mobile App (Free)

### Option 1: GitHub Pages (Recommended)
1. Push these files (`index.html`, `manifest.json`, `sw.js`, `icons/`) to the root of your GitHub repository.
2. Open your repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** (and **`/ (root)`**), and click **Save**.
4. Wait ~1 minute for your live `https://<username>.github.io/<repo-name>/` URL.
5. Open the URL on your phone:
   - **Android (Chrome / Edge):** Tap **📲 Install App** in the top bar (or **⋮ Menu → Install app**).
   - **iPhone / iPad (Safari):** Tap **Share (↑) → Add to Home Screen**.
6. Once opened once, the Service Worker caches everything so it works **100% offline in Airplane Mode**.

### Option 2: Run Locally
Double-click `index.html` for instant offline use, or run a local server to test the Service Worker:

```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080` in your browser.

---

## License

Built for open, practical digital literacy education. Feel free to fork, customize, and share with learners.
