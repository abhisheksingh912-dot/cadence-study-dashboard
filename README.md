<div align="center">

# Cadence

**AI-Driven Personal Study & Focus Dashboard for University Students**

A calm, accessible, zero-mock-data study workspace and complete UI/UX design blueprint featuring a customizable Pomodoro focus timer, client-side lecture note summarizer, automated deadline prioritization, and live course analytics.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![WCAG 2.1 AA/AAA](https://img.shields.io/badge/WCAG_2.1-AA%2FAAA-10B981?style=flat-square)
![Dark & Light Mode](https://img.shields.io/badge/Theme-Light_%26_Dark-4F46E5?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/Runtime-Zero_Build_Needed-6D28D9?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=flat-square)

</div>

---

## Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/dashboard-overview.png" alt="Cadence Study Dashboard empty state in dark mode" width="100%" />
      <br /><sub><b>Dashboard Overview</b> — Zero preloaded data, synced to your own inputs</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/pomodoro-customize.png" alt="Customizable Pomodoro Focus Timer panel" width="100%" />
      <br /><sub><b>Customizable Focus Timer</b> — Presets, durations, cycle count, auto-start &amp; chime</sub>
    </td>
  </tr>
</table>

---

## Key Features

- **Customizable Pomodoro Focus Timer**
  - Configure **Focus** (`1–180m`), **Short Break** (`1–60m`), **Long Break** (`1–90m`), and **Sessions per Cycle** (`2–8`).
  - One-click presets: **Classic 25/5**, **Deep 50/10**, and **Sprint 15/3**.
  - Optional **Auto-start next phase**, built-in **Web Audio completion chime**, task binding, circular SVG progress ring, and `Space` keyboard shortcut.
- **Client-Side Note Summarizer**
  - Paste lecture notes or attach `.txt` / `.md` files to extract a structured **TL;DR** and key takeaways directly in the browser — with real reading-time-saved calculations and 1-click copy.
- **Automated Deadline Tracker & Priority Banner**
  - Add assignments, quizzes, and exams with due dates and grade weights. Urgency badges (`Overdue`, `Due Soon`, `On Track`, `Done`) and a **Next up** recommendation banner update dynamically against today's clock.
- **Live Data Visualization Cards**
  - **4-Stat KPI Ribbon:** Focus Today, Study Streak, Pending Due, and Study Summaries (`tabular-nums`).
  - **Course Allocation Donut Chart:** Interactive weekly time breakdown per course (mouse + keyboard accessible).
  - **Weekly Focus Activity Bar Chart:** Current Mon–Sun hours vs. your customizable daily goal line with hover/focus tooltips.
- **User-Synced & Privacy-First (`localStorage`)**
  - Starts completely clean with zero fake data. Everything persists automatically in your browser, with **Export / Import JSON** backups and a 2-click **Clear All Data** option inside **Settings & Sync**.
- **Accessible Light & Dark Modes**
  - Mathematically verified **WCAG 2.1 AA/AAA** contrast across every text/surface pair and interactive control border (`≥ 3:1`), `prefers-color-scheme` detection, `prefers-reduced-motion` support, semantic landmarks, and `aria-live` status updates.

---

## Complete UI/UX Design Blueprint Included

See **[`DESIGN_BLUEPRINT.md`](./DESIGN_BLUEPRINT.md)** for the full specification:
- **User Personas & Jobs-to-be-Done (JTBD)**
- **Information Architecture (IA) Map** (Mermaid flowchart & core user loops)
- **Accessible Light & Dark Color Tokens** + **Typography Scale** (`Plus Jakarta Sans`, `Inter`, `JetBrains Mono`)
- **Figma File Structure, Variable Collections & Auto Layout Frame Hierarchy** (`1440×900` desktop + responsive tablet/mobile rules)
- **Component Variant Matrix & Edge-Case / Empty States**

---

## Verified Accessibility Snapshot

| Token Pair | Light Mode | Dark Mode | WCAG 2.1 Level |
| :--- | :---: | :---: | :---: |
| Primary text on surface | `17.85:1` | `16.16:1` | **AAA** |
| Secondary text on surface | `7.58:1` | `6.90:1` | **AAA / AA** |
| Muted text on surface | `5.75:1` | `6.28:1` | **AA** |
| Primary CTA (`#FFFFFF` text) | `7.90:1` | `6.29:1` | **AAA / AA** |
| Control border on surface | `3.42:1` | `3.72:1` | **AA-UI** |
| Status badges (text on tint) | `4.84:1–6.48:1` | `9.21:1–11.34:1` | **AA / AAA** |

---

## Quick Start

No build step or package installation is required.

```bash
git clone https://github.com/abhisheksingh912-dot/cadence-study-dashboard.git
cd cadence-study-dashboard
python3 -m http.server 8000
```

Then open **http://127.0.0.1:8000** in your browser — or simply open `index.html` directly (keep `tokens.css` in the same directory).

---

## Project Structure

```text
cadence-study-dashboard/
├── index.html             # Standalone interactive dashboard (HTML5 + Tailwind CSS + Vanilla JS)
├── tokens.css             # Reusable WCAG-verified light & dark CSS custom properties
├── DESIGN_BLUEPRINT.md    # Complete UX personas, IA map, Figma Auto Layout & component specs
├── docs/
│   └── screenshots/       # Preview captures used in this README
├── LICENSE                # MIT License
└── .gitignore
```

---

## License

Released under the [MIT License](./LICENSE).
