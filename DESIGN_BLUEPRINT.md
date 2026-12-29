# Cadence — AI-Driven Personal Study & Focus Dashboard
## Complete UI/UX Design Blueprint & Component Specification

**Target Audience:** University students (undergraduate & graduate) juggling multi-course workloads, lecture notes, labs, exams, and group projects.  
**Design Philosophy:** Calm academic focus. Reduce cognitive load through generous whitespace, progressive disclosure for AI outputs, high-contrast scannable data cards, and accessible light/dark modes built for both daytime library work and late-night study sessions.

---

## 1. User Persona & Information Architecture Map

### 1.1 Primary User Persona

| Attribute | Detail |
| :--- | :--- |
| **Name / Profile** | **Abhi** — 21, 3rd-year Computer Science & Cognitive Science double major |
| **Study Context** | Switches between laptop (14" MacBook Pro at library/dorm) and tablet/phone (commute review). Uses Canvas LMS, PDF slide decks, Notion, and Google Calendar. |
| **Weekly Load** | 5 courses (18 credits), ~12 lecture PDFs/readings per week, 2 lab assignments, 1 part-time TA role (8 hrs/wk). |
| **Core Frustrations** | 1. **Scattered deadlines:** Assignments live across syllabi PDFs, Canvas, and Slack — easy to miss weighted deliverables.<br>2. **Passive re-reading:** 60-slide decks take hours to condense before midterms.<br>3. **Fragmented focus:** Generic Pomodoro apps don't link time spent back to specific courses or upcoming deadlines.<br>4. **Guilt-driven analytics:** Cluttered dashboards trigger overwhelm rather than showing clear next steps. |
| **Jobs to Be Done (JTBD)** | - *"When a professor uploads a long slide deck, I want an instant structured summary with key concepts and exam cues so I can review in 5 minutes instead of 45."*<br>- *"When deadlines pile up, I want them automatically extracted, weighted, and prioritized by urgency so I always know what to work on next."*<br>- *"When I start a focus block, I want it tied to a real course/task so my study analytics automatically reflect my actual progress."* |
| **Key Accessibility Needs** | Late-night low-glare dark mode (no pure `#000000` halation), full keyboard navigation (`Space` to toggle timer, `Cmd+K` quick jump), clear non-color-only urgency cues (icons + labels + color). |
| **Success Metrics** | Time-to-start-focus `< 5s` from login; 85%+ of missed-deadline stress eliminated; weekly active session streak ≥ 5 days. |

> **Secondary Persona (Edge-case validation):** **Daniel Okafor**, 2nd-year Pre-Med / Biology student. Relies heavily on dense terminology summaries, visual exam countdowns, and spaced-repetition cues on mobile. Ensures cards wrap gracefully for long scientific terms and mobile-first summary review works smoothly.

---

### 1.2 Information Architecture (IA) Map

```mermaid
flowchart TD
    Root["Cadence Web App"] --> Shell["Persistent App Shell"]
    Shell --> TopBar["Top Context Bar\n(Greeting, Global Search Cmd+K, Auto-Sync Status, Theme Toggle, Profile)"]
    Shell --> SideNav["Collapsible Sidebar Navigation"]

    SideNav --> Dash["Dashboard / Overview (/)"]
    SideNav --> Courses["Courses & Syllabi (/courses)"]
    SideNav --> Summaries["AI Summaries Library (/summaries)"]
    SideNav --> Deadlines["Deadline Tracker (/deadlines)"]
    SideNav --> Focus["Focus Room / Timer (/focus)"]
    SideNav --> Analytics["Study Analytics (/analytics)"]
    SideNav --> Settings["Settings & Integrations (/settings)"]

    Dash --> KPI["KPI Ribbon\n(Focus Today, Study Streak, Pending Due, AI Summaries)"]
    Dash --> Bento["Main 12-Col Bento Grid"]
    Bento --> TimerCard["Focus Timer Card (Pomodoro)\n(Mode Tabs, Ring, Task Link, Controls)"]
    Bento --> AICard["AI Study Summaries Card\n(Recent Digests, Expandable Key Points, Generate CTA)"]
    Bento --> DeadlineCard["Automated Deadline Tracker\n(Filter Tabs, Urgency Badges, Checkboxes, LMS Sync)"]
    Bento --> VizRow["Data Visualization Cards\n(Weekly Focus Bar Chart, Course Allocation Donut)"]

    Courses --> CourseDetail["Course Hub (/courses/:id)\n(Syllabus Parser, Readings, Linked Notes)"]
    Summaries --> SummaryView["Full Summary Viewer\n(TL;DR, Key Terms, Flashcards, Quiz Prompt, Source Link)"]
    Summaries --> UploadModal["Generate Summary Flow\n(Upload PDF / Paste Link / Select Deck)"]
    Deadlines --> CalendarView["Timeline / Calendar Toggle"]
    Focus --> ZenMode["Distraction-Free Fullscreen Mode\n(Optional Ambient Audio, Hide Chrome)"]
    Settings --> Integrations["LMS & Calendar Sync\n(Canvas, Blackboard, Google Calendar)"]
```

### 1.3 Primary Navigation Rules & User Flows

- **Flat 1-level sidebar** (6 primary routes + 1 settings footer item) keeps mental mapping instant.
- **Persistent global action:** `Cmd/Ctrl + K` command palette jumps between courses, triggers `"New AI Summary"`, or starts a 25-minute Pomodoro.
- **Core Loop (Dashboard → Focus → Outcome):**
  1. Student lands on **Dashboard** → sees highest-priority overdue/due-soon item and today's focus goal.
  2. Clicks **Focus** icon on a deadline (or presses `Space` in the Pomodoro widget) → timer auto-binds to that course & task.
  3. On session end → gentle visual + optional audio alert prompts `"Log 25m to CS 301"` and increments Weekly Focus Chart & Streak automatically.
  4. Clicks **Generate Summary** → drops PDF or picks synced Canvas slide deck → skeleton loader displays → structured summary card appears with TL;DR, Key Concepts, Exam Signals, and 1-click **Copy / Export to Flashcards**.

---

## 2. Color Palette & Typography Scale

### 2.1 Accessible Light & Dark Mode Design Tokens

All foreground/background pairs were verified mathematically against **WCAG 2.1** contrast standards (`AA ≥ 4.5:1` for normal text, `AAA ≥ 7.0:1` for enhanced text, `AA-UI ≥ 3.0:1` for interactive control borders and focus rings).

- **Light Mode Surface Philosophy:** Soft cool off-white canvas (`#F8FAFC`) paired with crisp white cards (`#FFFFFF`) and hairline borders (`#E2E8F0`) to prevent harsh glare.
- **Dark Mode Surface Philosophy:** Deep slate-navy (`#0B0F19`) instead of pure `#000000` to avoid OLED halation and eye fatigue. Elevation is expressed via **tonal steps** (`#0B0F19` → `#131826` → `#1B2235`) and hairline borders (`#283247`), not drop shadows.

#### Core Surface, Text & Brand Tokens

| Token (CSS Var) | Light Mode | Dark Mode | Purpose | Verified Contrast (Light / Dark) |
| :--- | :--- | :--- | :--- | :--- |
| `--bg-canvas` | `#F8FAFC` | `#0B0F19` | App viewport background | Base canvas |
| `--bg-surface` | `#FFFFFF` | `#131826` | Primary Bento cards, sidebar, header | Elevation 1 |
| `--bg-elevated` | `#F1F5F9` | `#1B2235` | Hover rows, active chips, modals | Elevation 2 |
| `--bg-inset` | `#EEF2F6` | `#0E1320` | Segmented controls, input wells | Recessed |
| `--border-subtle` | `#E2E8F0` | `#283247` | Decorative card dividers & hairlines | Subtle (structural) |
| `--border-control` | `#7E8CA0` | `#64748B` | Input outlines, checkboxes, toggles | **3.42:1** / **3.72:1** (AA-UI) |
| `--text-primary` | `#0F172A` | `#F1F5F9` | Headings, KPI figures, body lead | **17.85:1** / **16.16:1** (AAA) |
| `--text-secondary` | `#475569` | `#94A3B8` | Supporting copy, table labels | **7.58:1** / **6.90:1** (AAA / AA) |
| `--text-muted` | `#59677B` | `#8B9BB4` | Timestamps, meta captions, footnotes | **5.75:1** / **6.28:1** (AA) |
| `--brand-primary` | `#4338CA` | `#818CF8` | Active links, chart highlight, focus ring | **7.90:1** / **5.93:1** on surface (AAA / AA) |
| `--brand-btn-bg` | `#4338CA` | `#4F46E5` | Primary solid CTA fill (`#FFFFFF` label) | **7.90:1** / **6.29:1** (AAA / AA) |
| `--brand-btn-hover` | `#3730A3` | `#4338CA` | Primary CTA hover fill (`#FFFFFF` label) | **9.93:1** / **7.90:1** (AAA) |
| `--brand-soft-bg` | `#EEF2FF` | `#1E2447` | Selected nav pill, subtle active tint | Tint surface |
| `--focus-ring` | `#4F46E5` | `#818CF8` | `:focus-visible` 2px outline (+2px offset) | **6.29:1** / **5.93:1** (AA) |

#### Semantic & Feature Accent Tokens

| Semantic Role | Light (Text / Tint / Solid) | Dark (Text / Tint / Solid) | Contrast (Text on Tint) | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **AI Intelligence** | `#6D28D9` / `#F5F3FF` / `#6D28D9` | `#C4B5FD` / `#1F1733` / `#7C3AED` | **6.48:1** (AA) / **9.26:1** (AAA) | AI summary badges, generate button (`#FFFFFF` text: **7.10:1** / **5.70:1**), sparkle icons |
| **Focus / Pomodoro** | `#C2410C` / `#FFF7ED` / `#EA580C` | `#FDBA74` / `#2B180E` / `#FB923C` | **4.88:1** (AA) / **10.04:1** (AAA) | Active focus timer ring, session dots, deep-work indicators |
| **Success / On Track** | `#047857` / `#ECFDF5` / `#10B981` | `#6EE7B7` / `#0B251C` / `#34D399` | **5.21:1** (AA) / **10.63:1** (AAA) | Completed tasks, Break mode ring, positive streak deltas |
| **Warning / Due Soon** | `#B45309` / `#FFFBEB` / `#D97706` | `#FCD34D` / `#291E0B` / `#FBBF24` | **4.84:1** (AA) / **11.34:1** (AAA) | Deadlines due within 48h, sync pending |
| **Danger / Overdue** | `#BE123C` / `#FFF1F2` / `#E11D48` | `#FDA4AF` / `#2D1119` / `#FB7185` | **5.72:1** (AA) / **9.21:1** (AAA) | Overdue assignments, destructive actions |

#### Categorical Course Palette (Data Visualization & Tags)
Consistent across charts, deadline pills, and timer badges so students memorize courses spatially:
- **CS 301 (Algorithms):** Indigo (`#4F46E5` light / `#818CF8` dark)
- **COG 210 (Cognitive Science):** Teal (`#0D9488` light / `#2DD4BF` dark)
- **STAT 305 (Probability):** Violet (`#7C3AED` light / `#A78BFA` dark)
- **HIST 142 (Modern History):** Amber (`#D97706` light / `#FBBF24` dark)
- **BIO 108 (Neurobiology):** Rose (`#E11D48` light / `#FB7185` dark)

> **Color-Blind Safety Rule:** Never communicate urgency or chart identity with color alone. Pair every status badge with a distinct icon (`!`, clock, check) + text label, and pair chart segments with direct hover tooltips and tabular legends.

---

### 2.2 Typography Scale

**Font Pairing:**
- **Display / Headings:** `Plus Jakarta Sans` (Geometric warmth, crisp academic-modern personality)
- **UI & Body:** `Inter` (High x-height, optical legibility at 12–14px, native `cv02/cv03/cv04` support)
- **Numeric / Timer / Code:** `JetBrains Mono` with `font-variant-numeric: tabular-nums` so Pomodoro countdowns and KPIs never jitter horizontally.

| Style Token | Font Family | Size (px / rem) | Weight | Line Height | Letter Spacing | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `timer-display` | `JetBrains Mono` | `44px / 2.75rem` | `600` (SemiBold) | `1.05` | `-0.03em` | Pomodoro circular ring countdown (`tabular-nums`) |
| `page-title` | `Plus Jakarta Sans` | `26px / 1.625rem` | `700` (Bold) | `1.20` | `-0.025em` | Greeting / route H1 |
| `kpi-value` | `Plus Jakarta Sans` | `28px / 1.75rem` | `700` (Bold) | `1.15` | `-0.03em` | KPI card headline numbers (`tabular-nums`) |
| `section-title` | `Plus Jakarta Sans` | `17px / 1.0625rem` | `600` (SemiBold) | `1.30` | `-0.015em` | Bento card headers (e.g., *Focus Timer*) |
| `card-title` | `Inter` | `14px / 0.875rem` | `600` (SemiBold) | `1.40` | `-0.005em` | AI summary titles, deadline item titles |
| `body-default` | `Inter` | `14px / 0.875rem` | `400` (Regular) | `1.55` | `0` | AI summary paragraphs, general copy |
| `body-compact` | `Inter` | `13px / 0.8125rem` | `500` (Medium) | `1.45` | `0` | Nav links, filter tabs, chart labels |
| `badge-label` | `Inter` | `11.5px / 0.71875rem` | `600` (SemiBold) | `1.10` | `0.01em` | Status pills, course tags, delta badges |
| `overline` | `Inter` | `11px / 0.6875rem` | `600` (SemiBold) | `1.20` | `0.06em` | Uppercase sidebar group headers, KPI labels |

---

### 2.3 Spacing, Radius, Elevation & Motion Tokens

- **Spacing Scale (4px base grid):** `4`, `8`, `12`, `16`, `20`, `24`, `32`, `40`, `48` px.
  - Bento Grid Gap: `20px` (desktop), `16px` (tablet/mobile).
  - Card Internal Padding: `20px` (`24px` for hero timer card).
- **Border Radius:**
  - Cards / Modals: `16px` (`rounded-2xl`)
  - Nested sub-cards / inputs / buttons: `10px` (`rounded-[10px]`)
  - Segmented tabs / chips: `8px` (`rounded-lg`)
  - Status badges / avatars / dots: `9999px` (`rounded-full`)
- **Elevation:**
  - **Light Mode:** `shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04), 0 1px 3px rgba(15, 23, 42, 0.03)` + `1px solid #E2E8F0`.
  - **Dark Mode:** `shadow-none` + `1px solid #283247` + tonal fill separation.
- **Motion:**
  - Micro-interactions: `150ms cubic-bezier(0.2, 0, 0, 1)`.
  - Ring progress sweep & drawers: `300ms cubic-bezier(0.22, 1, 0.36, 1)`.
  - Respect `@media (prefers-reduced-motion: reduce)` by swapping animated transitions for instant state updates.

---

## 3. Figma Layout Structure & Component Specification

### 3.1 Figma File Organization (Pages)

```text
Cadence — Design System & App.fig
├── 00 Cover & Changelog
├── 01 Foundations & Variables   (Color Primitives, Light/Dark Semantic Modes, Type Styles, Grids, Spacing)
├── 02 Core Components           (Buttons, Inputs, Badges, Tabs, Checkboxes, Tooltips, Skeletons, Avatars)
├── 03 Feature Modules           (Timer Widget, AI Summary Card, Deadline Row, KPI Card, Charts)
├── 04 Screens — Desktop (1440)  (Dashboard Default, Dark Mode, Empty State, Loading, Focus Zen Mode)
├── 05 Screens — Tablet & Mobile (1024px 8-col, 390px 4-col w/ Drawer Nav)
├── 06 Prototype Flows           (Start Focus Flow, Generate AI Summary Flow, Complete Deadline Flow)
└── 99 Engineering Handoff       (Redlines, ARIA specs, Token JSON export)
```

### 3.2 Figma Variables Collections

1. **`_Primitives`** *(hidden from publishing)*: `slate/50..950`, `indigo/50..900`, `violet/50..900`, `amber/50..900`, `emerald/50..900`, `rose/50..900`, `orange/50..900`.
2. **`Semantic / Color`** *(2 Modes: `Light`, `Dark`)*: Aliases `_Primitives` directly to `bg/canvas`, `bg/surface`, `bg/elevated`, `border/subtle`, `border/control`, `text/primary`, `text/secondary`, `text/muted`, `brand/*`, `ai/*`, `focus/*`, `status/*`.
3. **`Layout / Spacing & Radius`** *(3 Modes: `Desktop`, `Tablet`, `Mobile`)*: `grid/gutter` (`20`, `16`, `16`), `page/padding-x` (`32`, `24`, `16`), `card/padding` (`20`, `20`, `16`).

---

### 3.3 Auto Layout Frame Hierarchy (`Desktop / Dashboard — 1440×900`)

```text
Desktop / Dashboard [Frame: 1440 × Hug, Auto Layout: Horizontal, Gap: 0, Fill: bg/canvas]
├── Sidebar [Instance: Nav/Sidebar, Width: 248 Fixed, Height: Fill, Auto Layout: Vertical, Pad: 20/16, Gap: 24, Fill: bg/surface, Right Border: 1px border/subtle]
│   ├── Brand/Header [Auto Layout: Horizontal, Gap: 10, Align: Center]
│   │   ├── Logo/Mark [32 × 32 Fixed, Radius: 10]
│   │   └── Brand/Title [Text: Hug, "Cadence"]
│   ├── Nav/Group/Main [Auto Layout: Vertical, Width: Fill, Gap: 4]
│   │   └── Nav/Item × 6 [Width: Fill, Height: 40 Fixed, Pad: 0/12, Gap: 10, Radius: 10]
│   ├── Nav/Group/Courses [Auto Layout: Vertical, Width: Fill, Gap: 4]
│   │   ├── Overline Label ["MY COURSES"]
│   │   └── Course/Chip × 4 [Dot 8px + Name + Count badge]
│   └── Sidebar/Footer [Auto Layout: Vertical, Width: Fill, Push to bottom, Gap: 12]
│       ├── Sync/StatusCard [Auto Layout: Vertical, Pad: 12, Radius: 12, Fill: bg/elevated]
│       └── Nav/Item [Settings]
│
└── App/Main [Auto Layout: Vertical, Width: Fill (1192px), Height: Hug, Gap: 0]
    ├── TopBar [Height: 68 Fixed, Width: Fill, Auto Layout: Horizontal, Space-between, Pad: 0/32, Fill: bg/surface (85% blur), Bottom Border: 1px border/subtle]
    │   ├── Search/Trigger [Width: 340 Fixed, Height: 38, Pad: 0/12, Radius: 10, Border: border/control, "Search courses, notes..." + Cmd+K badge]
    │   └── TopBar/Actions [Auto Layout: Horizontal, Gap: 10, Align: Center]
    │       ├── Button/Primary/AI ["+ AI Summary", Height: 36, Pad: 0/14]
    │       ├── Toggle/Theme [Icon Button: 36 × 36, Sun/Moon]
    │       ├── Button/Notifications [Icon Button: 36 × 36 w/ badge dot]
    │       └── Avatar/Profile [36 × 36 Circle]
    │
    └── Content/Container [Auto Layout: Vertical, Width: Fill (Max 1280px centered), Pad: 28/32/40, Gap: 20]
        ├── Page/Header [Auto Layout: Horizontal, Space-between, Align: End, Width: Fill]
        │   ├── Heading/Stack [Gap: 4: H1 Greeting + Date & Next-exam subtitle]
        │   └── Quick/Controls [Semester Pill + Sync Button]
        │
        ├── KPI/Row [Auto Layout: Horizontal, Width: Fill, Gap: 16] (12 cols = 4 × 3 cols)
        │   ├── Card/KPI ("Focus Today")     [Width: Fill, Pad: 18/20, Radius: 16]
        │   ├── Card/KPI ("Study Streak")    [Width: Fill, Pad: 18/20, Radius: 16]
        │   ├── Card/KPI ("Pending Due")     [Width: Fill, Pad: 18/20, Radius: 16]
        │   └── Card/KPI ("AI Summaries")    [Width: Fill, Pad: 18/20, Radius: 16]
        │
        ├── Bento/PrimaryRow [Auto Layout: Horizontal, Width: Fill, Gap: 20, Align: Stretch]
        │   ├── Column/Left (7 cols, ~58% Width Fill-weight 7) [Auto Layout: Vertical, Gap: 20]
        │   │   ├── Card/AI-Summaries [Width: Fill, Pad: 20, Gap: 16, Radius: 16]
        │   │   │   ├── Card/Header [Icon + Title + "Generate" ghost button]
        │   │   │   └── Summary/List [Auto Layout: Vertical, Gap: 10]
        │   │   │       └── Item/SummaryCard × 3 [Expandable: Header + Key Takeaways + Footer Actions]
        │   │   └── Card/Deadlines [Width: Fill, Pad: 20, Gap: 16, Radius: 16]
        │   │       ├── Card/Header [Title + LMS Sync Pill]
        │   │       ├── Tabs/Filter ["All", "Due Soon", "Overdue", "Done"]
        │   │       └── Deadline/List [Auto Layout: Vertical, Gap: 8]
        │   │           └── Item/DeadlineRow × 5 [Checkbox + Course Pill + Title/Due + Urgency Badge + Focus Trigger]
        │   │
        │   └── Column/Right (5 cols, ~42% Width Fill-weight 5) [Auto Layout: Vertical, Gap: 20]
        │       ├── Card/Pomodoro [Width: Fill, Pad: 24, Gap: 20, Radius: 16, Align: Center]
        │       │   ├── Segmented/ModeTabs ["Focus 25m", "Short 5m", "Long 15m"]
        │       │   ├── Timer/Ring [216 × 216 Fixed SVG Frame + Center Stack: MM:SS + Active Phase Label]
        │       │   ├── Task/ContextPill [Bound course dot + editable task label]
        │       │   ├── Timer/Controls [Reset Icon + Primary Play/Pause Pill + Skip Icon]
        │       │   └── Session/Indicator [4 cycle dots + "Session 2 of 4 · Space to toggle"]
        │       └── Card/CourseAllocation [Width: Fill, Pad: 20, Gap: 16, Radius: 16]
        │           ├── Card/Header [Title + "This week"]
        │           └── Chart/Body [Auto Layout: Horizontal, Gap: 20, Align: Center]
        │               ├── Donut/SVG [140 × 140 Fixed + Center total hours]
        │               └── Legend/Stack [Auto Layout: Vertical, Width: Fill, Gap: 10]
        │
        └── Bento/BottomRow [Auto Layout: Horizontal, Width: Fill, Gap: 20]
            └── Card/WeeklyFocusChart [Width: Fill, Pad: 20, Gap: 16, Radius: 16]
                ├── Card/Header [Title + Goal indicator pill + Total hrs delta]
                └── BarChart/Canvas [Height: 190 Fixed, Goal Dashed Line, 7 Day Columns w/ Hover Tooltips]
```

**Responsive Breakpoint Rules:**
- **Desktop (`≥ 1280px`):** Fixed 248px sidebar + 4-col KPI row + 7/5 Bento split.
- **Tablet (`768px – 1279px`):** Collapsible overlay sidebar + 2×2 KPI grid + single-column vertical Bento stack (Timer promoted above AI Summaries).
- **Mobile (`≤ 767px`):** Off-canvas hamburger drawer + compact TopBar (`Search` icon only) + 2×2 KPI grid + stacked single-column cards (`16px` gutter).

---

### 3.4 Component Specification & Variant Matrix

| Component Name | Variants & Properties | Interactive States | Accessibility & Behavior Specs |
| :--- | :--- | :--- | :--- |
| **`Button`** | `style`: Primary, AI, Secondary, Ghost, Danger<br>`size`: sm (32px), md (38px), lg (44px)<br>`iconOnly`: bool | Default, Hover, Focus-Visible, Active, Disabled, Loading (spinner swaps label width safely) | Minimum hit target `36×36px` (`44×44px` on touch). `focus-visible:ring-2` offset `2px`. |
| **`Card / KPI`** | `trend`: Up, Down, Neutral<br>`accent`: Brand, Focus, Danger, AI | Default, Hover (border tint shift), Loading (shimmer block) | Label in `overline`, numeric in `tabular-nums`, explicit text delta (`+18% vs last wk`). |
| **`Widget / Pomodoro`** | `phase`: Focus, ShortBreak, LongBreak<br>`running`: bool | Idle, Running (pulsing dot + sweeping SVG stroke), Paused, Completed | Wrap readout in `aria-live="off"` during countdown ticks; announce phase transitions via `aria-live="polite"`. Keyboard `Space` toggles when not typing in inputs. |
| **`Card / AI Summary`** | `expanded`: bool<br>`sourceType`: PDF, Slides, Reading | Collapsed, Expanded (accordion reveal), Generating (skeleton pulse), Error (retry CTA) | Button uses `aria-expanded` & `aria-controls`. Show reading time saved & confidence/source page count for transparency. |
| **`Row / Deadline`** | `urgency`: Overdue, DueSoon, OnTrack, Done<br>`source`: Canvas, Syllabus, Manual | Default, Hover (reveals quick Focus button), Checked (strikethrough + muted), Focus-Within | Real `<input type="checkbox">` inside `<label>` with `border-control` (`≥3:1`). Urgency pill pairs icon + text. |
| **`Chart / Weekly Bar`** | `period`: Week, Month<br>`activeDay`: Mon–Sun | Default, Bar Hover/Focus (tooltip shows exact hrs + sessions + delta vs goal) | Provide an accessible screen-reader summary `<table>` or `aria-label` per bar button so keyboard users can inspect daily values. |
| **`Badge / Status`** | `tone`: Neutral, Brand, AI, Focus, Success, Warning, Danger<br>`dot`: bool | Static (or dismissible chip variant) | `padding: 2px 8px`, `rounded-full`, contrast always `≥4.5:1`. |
| **`Modal / AI Generator`** | `tab`: UploadPDF, PasteText, CourseDeck<br>`status`: Idle, Processing, Done | Open (focus trapped), Drag-over active, Processing, Error | ESC closes, restores focus to trigger button, `role="dialog" aria-modal="true"`. |

---

## 4. Key Edge-Case & Empty States

1. **First-time Student (No Syllabus Synced):** Replace Deadline rows with a friendly onboarding card offering *"Connect Canvas LMS"* or *"Upload Syllabus PDF"* + 1-click sample data toggle.
2. **AI Summary Generating:** Preserve card height to avoid layout shift (CLS = 0); animate subtle gradient shimmer bars with status copy *"Distilling 48 lecture slides into key concepts…"* and a `Cancel` action.
3. **Timer Completed:** Stop ring at 100%, switch accent smoothly to `Success` emerald, display inline confirmation pill (`"Focus block saved to CS 301 · Start 5m break?"`).
4. **Overdue Escalation:** Sort overdue items to top with soft `Danger` tint border (`#FDA4AF` / `#BE123C`), never jarring flashing animations.
