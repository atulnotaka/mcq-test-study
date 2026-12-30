# MCQ Test Study — CA Foundation Evaluator

A mobile-first, single-file MCQ practice & evaluation web app (and Android WebView OTA target) built for **CA Foundation** students, featuring variable-length timed tests, up to 5 concurrent saved sessions, instant scoring & review, and optional Google Sheets cloud sync.

[![Live App](https://img.shields.io/badge/Live%20App-GitHub%20Pages-4f6cff?style=for-the-badge)](https://atulnotaka.github.io/mcq-test-study/)
[![Version](https://img.shields.io/badge/Version-v5.0-2ecc7d?style=for-the-badge)](https://atulnotaka.github.io/mcq-test-study/version.json)
[![Download APK](https://img.shields.io/badge/Download-Android%20APK-3b56e6?style=for-the-badge)](https://github.com/atulnotaka/mcq-test-study/releases/latest)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-ff6b84?style=for-the-badge)](LICENSE)
[![Questions](https://img.shields.io/badge/Question%20Bank-1%2C375%20MCQs-ffb340?style=for-the-badge)](#question-bank-1375-mcqs)

> **Open Live App:** [https://atulnotaka.github.io/mcq-test-study/](https://atulnotaka.github.io/mcq-test-study/)

---

## Key Features

### Mobile-First Home & Multi-Session Workflow
- **Home-First Boot:** Always opens cleanly on the **Home** screen (never drops you unexpectedly into an old test).
- **Up to 5 Concurrent Pending Tests:** Pause and resume up to **5 independent tests** (`ca_fnd_pending_sessions_v2`), each preserving its own questions, option shuffle order, answers, `★ SURE` flags, notes, timer, layout mode, and marking scheme.
- **Dedicated Mobile Tabs:** Clean 3-tab bottom navigation (**Home** for Pending Tests + `+` FAB, **History** for completed test scores/filters, **Settings** for preferences & updates).
- **Floating `+` Action Button:** Quick bottom-right `+` button opens a mobile-native bottom sheet to configure and launch a new test.

### 3-Step New Test Builder
1. **Select Exam:** **CA** (*Chartered Accountancy — Foundation*, Active), alongside upcoming exam placeholders (**CS**, **CMA**, **CUET**, **Other MCQs** marked *Coming Soon*).
2. **Select Subject:** **Quantitative Aptitude** (Paper 3) or **Business Economics** (Paper 4).
3. **Select Paper & Options:**
   - Choose any individual MTP/PYQ paper, **Random PYQs (All 5 Terms)**, or **Random All Papers (incl. MTPs)**.
   - **Variable Question Counts:** `10`, `20`, `25`, `50`, or `All` (full paper).
   - **Order & Layout:** `Shuffled` or `Sequential`, `One by One` or `All at Once`.
   - **Marking Scheme:** Customizable `+` Correct (default `+1`) and `−` Wrong (default `−0.25`).
   - **Timer Modes:** `Stopwatch` (count up) or countdown limits (`15m`, `30m`, `60m`, `120m` with auto-submit and `≤ 60s` warning).

### Focused Test Experience & Review
- **Uncluttered Single-Row Topbar:** Back-to-Home (auto-saves to pending), truncated paper title, live timer pill, Pause button, Question Navigator (`⊞`), and Overflow menu (`⋮`).
- **Scannable Info Pills:** Clear paper & marking badges (`25 Qs` · `+1 Correct` · `−0.25 Wrong`).
- **Question Navigator:** Interactive grid tracking **Answered**, **Unanswered**, **Flagged (`★ Sure`)**, **Current**, and post-submit **Correct / Wrong / Skipped** states.
- **Question Notes & Flags:** Toggle `★ SURE` and per-question notes (`N` shortcut on desktop) — persisted across reloads and cloud sync.
- **Instant Results & Review:** Animated score summary, accuracy `%`, `All / Correct / Wrong / Skipped` filters, answer comparison banners, JSON backup export/import, and printable answer sheet report.

### Settings, Cloud Sync & OTA Updates
- **Settings Sheet:** Dark / Light theme toggle (`mcq_theme`), default marking/layout preferences, `.json` session backup loader, and one-tap **OTA Update Check** (`version.json`).
- **Google Sheets Cloud Sync:** Sync pending tests and test history across devices using a personal **Sync ID + PIN** backed by Google Apps Script.
- **Android WebView / APK Ready:** Supports `AndroidBridge` hooks (`httpRequest`, `hapticTap`, `saveFile`, `printHtml`, `checkOtaUpdate`, `reloadApp`) and Android back-button navigation (`__handleAndroidBack`).

---

## Question Bank (1,375 MCQs)

### Quantitative Aptitude (Paper 3 — 675 Questions)
| Paper Key | Paper Label | Questions |
|---|---|---:|
| `dec26_s1` | Dec 2026 MTP Series 1 | 100 |
| `dec26_s2` | Dec 2026 MTP Series 2 | 100 |
| `sep26_pyq` | Sep 2026 PYQ | 100 |
| `may26_pyq` | May 2026 PYQ | 100 |
| `jan26_pyq` | Jan 2026 PYQ | 100 |
| `sep25_pyq` | Sep 2025 PYQ | 100 |
| `may25_pyq` | May 2025 PYQ | 75 |

### Business Economics (Paper 4 — 700 Questions)
| Paper Key | Paper Label | Questions |
|---|---|---:|
| `dec26_s1` | Dec 2026 MTP Series 1 | 100 |
| `dec26_s2` | Dec 2026 MTP Series 2 | 100 |
| `sep26_pyq` | Sep 2026 PYQ | 100 |
| `may26_pyq` | May 2026 PYQ | 100 |
| `jan26_pyq` | Jan 2026 PYQ | 100 |
| `sep25_pyq` | Sep 2025 PYQ | 100 |
| `may25_pyq` | May 2025 PYQ | 100 |

---

## Repository Structure

```text
mcq-test-study/
├── index.html     # Self-contained HTML/CSS/JS application + embedded question bank (v3.8)
├── version.json   # OTA update manifest consumed by web & Android WebView clients
└── README.md      # Project documentation
```

---

## Running Locally or Self-Hosting

Because the entire app is self-contained in [`index.html`](index.html) with zero build steps or external runtime dependencies:

1. Clone the repository:
   ```bash
   git clone https://github.com/atulnotaka/mcq-test-study.git
   ```
2. Open `index.html` directly in any modern browser, or serve it with any static HTTP server / GitHub Pages.

### Optional: Google Sheets Cloud Sync Setup
1. Create a Google Sheet and open **Extensions → Apps Script**.
2. Deploy the Apps Script Web App with **Execute as: Me** and **Who has access: Anyone**.
3. Open **Settings → Cloud Sync → Configure** in the app, paste your Web App URL, and choose any **Sync ID** and **PIN**.

---

## Version History

- **v5.0:** Branded Q+checkmark SVG logo & 650ms splash screen, polished Welcome/Auth sheet with show/hide password toggle, green-to-indigo gradient Pause sheet, PW+Duolingo Home Streak/Accuracy strip & tactile buttons, and crisp SVG bottom navigation icons.
- **v4.8:** Minimum 8-character password requirement across Sign Up, Sign In, and Cloud Sync.
- **v4.7:** Seamless Sign In / Create Account fallback via `pull`/`push` for older Apps Script deployments.
- **v4.0:** Added account onboarding (unique email & password — any 4+ letters/digits) with Guest mode caution (history & marks not saved without an account).
- **v3.9:** Added anonymous install/active-user ping (`Installs` sheet) + official GitHub Release APK distribution.
- **v3.8:** Fixed mobile bottom-sheet sizing in Android WebView using percentage (`%`) layout + `display: block`.
- **v3.2–v3.7:** Android WebView hit-testing, fixed-overlay, and single-scrollbar sheet compatibility fixes.
- **v3.1:** 3-step Exam (`CA` + `CS/CMA/CUET/Other MCQs` Coming Soon) → Subject → Paper selector; separated mobile Home and History tabs.
- **v3.0:** Home-first UX, up to 5 pending tests, variable question counts (`10/20/25/50/All`), bottom-right `+` FAB, uncluttered single-row test topbar, Dark/Light mode in Settings, and clean marking pills.
- **v2.1:** Full-size mobile Sync & Pause popups, safe-area padding, Android GAS POST redirect & storage fixes.
- **v2.0:** Responsive phone & desktop layout, Game Pause, Pending Test persistence, and Google Sheets Sync.

---

## License

**All Rights Reserved** — Copyright (c) 2026 Atul Notaka. See [LICENSE](LICENSE) for full terms. Personal use only; copying, modifying, merging, publishing, or redistributing any part of this project is prohibited without written permission.
