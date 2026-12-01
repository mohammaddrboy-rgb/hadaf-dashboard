# Hadaf Dashboard: Architecture & Design Blueprint

This document describes how the **Hadaf Dashboard** is built: its structure, data format, server, sync, security model, design system, UI patterns and conventions. Use it as the starting template for a new dashboard, such as one for **money exchange offices (sarafi) in Afghanistan**, that should look, feel and work the same way.

Section 13 maps Hadaf's ideas to a money exchange business.

---

## 1. What Hadaf is

- An **internal management dashboard** for a language academy with several branches. It covers classes, students, staff and payroll, daily expenses, other income, books, reports, tax reports, shareholders and assets.
- **RTL-first, Dari by default**, with a one-click **English** mode (LTR, Latin digits).
- **Afghan Solar Hijri calendar** (Hamal…Hut) everywhere in the UI. Dates are stored as Gregorian ISO strings.
- **Money in AFN**, shown with Persian digits and thousands separators (`۱۲۰,۰۰۰ افغانی`).
- Works on **PC and phones**. Phones get a bottom tab bar, and wide tables turn into cards.
- **Works offline.** Every browser keeps a local copy. When the server is reachable, all devices share one database through a small Node.js sync server.
- **Role-based**: shareholder, branch manager, online manager, teacher (with an optional academic-manager permission), employee and student. Each sees only the menus and data their role allows.

### Design philosophy

1. **No build step, no framework.** Plain HTML + CSS + classic `<script>` files. Deployment means copying files.
2. **No runtime dependencies on the server.** `server/server.js` uses only Node's standard library.
3. **Self-hosted assets.** The font and the animation library are in the repo. The only CDN dependency is SheetJS for Excel export.
4. **One JSON document is the whole database.** It's simple to back up, restore, sync and merge.
5. **The server enforces security.** The client hides menus, but the server decides which data each role receives and which writes it accepts.
6. **Never lose a user's edit.** Saves are debounced and retried, and a three-way merge handles conflicts between devices.

---

## 2. Tech stack

| Layer | Choice |
|---|---|
| Markup | One `index.html` with every page (`<section class="view">`) |
| Styles | One `css/app.css` design system with CSS custom properties (tokens) and light/dark themes |
| Logic | Vanilla JS in classic scripts that share global scope (`db`, `save()`, `esc()` …) |
| Animation | GSAP 3 (`vendor/gsap.min.js`). Optional: the app works without it and respects `prefers-reduced-motion` |
| Charts | A hand-written SVG line chart (`js/charts.js`). No chart library |
| Excel export | SheetJS `xlsx@0.18.5` from cdnjs |
| Font | Vazirmatn variable font (SIL OFL), self-hosted as Arabic and Latin `woff2` subsets |
| Server | Node.js `http` module, JSON files on disk, behind nginx with HTTPS |
| Process manager | systemd |

---

## 3. File structure

```
hadaf-dashboard/
├── index.html              # whole app shell: sidebar, header, every view, login gate, modals
├── css/app.css             # design system (tokens, components, responsive, print, RTL/LTR)
├── fonts/                  # Vazirmatn woff2 (arabic + latin subsets) + OFL licence
├── vendor/gsap.min.js      # animation library (+ licence)
├── assets/logo.png         # logo (also favicon)
├── js/
│   ├── i18n.js             # language switch + translation engine (loaded in <head>)
│   ├── i18n-en.js          # English dictionary: Dari phrase -> English
│   ├── seed.js             # initial sample data (window.HADAF_SEED), no passwords
│   ├── charts.js           # SVG line chart component + dashboard home widgets
│   ├── branch-scope.js     # branches + per-manager visibility rules (shared by browser AND server)
│   ├── app.js              # core: storage, helpers, calendar, roles, login, navigation, modals, all CRUD pages
│   ├── discount-codes.js   # feature module
│   ├── updates.js          # feature modules: my income, assets, tax report, printing
│   ├── updates2.js         # feature modules: salary advances, staff discipline, student self-view, login notices
│   ├── sync.js             # client sync layer (login token, pull/push, three-way merge)
│   └── ui.js               # motion & interaction layer (wraps app.js functions; optional)
├── server/
│   ├── server.js           # sync + auth API
│   └── staff-admin.js      # CLI to add staff / reset passwords directly on the server
├── README.md               # overview, local run, roles, security, deployment
└── DEPLOY.md               # step-by-step deploy notes per release (newest first)
```

### Script load order (it matters)

```html
<head>
  <link rel="stylesheet" href="css/app.css?v=4.7">
  <script> /* inline: apply saved theme before paint (no flash) */ </script>
  <script src="js/i18n.js?v=1.1"></script>          <!-- before body: sets dir/lang, no Dari flash -->
</head>
<body>
  … all markup …
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
  <script src="vendor/gsap.min.js?v=3.15.0"></script>
  <script src="js/seed.js?v=2.1"></script>
  <script src="js/charts.js?v=1.1"></script>
  <script src="js/branch-scope.js?v=1.3"></script>
  <script src="js/app.js?v=6.0"></script>            <!-- core: defines db, save, helpers -->
  <script src="js/discount-codes.js?v=1.1"></script> <!-- feature modules use app.js globals -->
  <script src="js/updates.js?v=2.4"></script>
  <script src="js/updates2.js?v=2.8"></script>
  <script src="js/sync.js?v=2.1"></script>           <!-- needs db/save/renderAll -->
  <script src="js/ui.js?v=1.2"></script>             <!-- last: wraps switchView/openModal etc. -->
</body>
```

**Cache busting:** every local asset URL has `?v=X.Y`. Bump the version of any file you change in a release so phones don't keep running old code.

---

## 4. Data model

### 4.1 One document

The whole database is **one JS object, `db`**, serialized as JSON:

- in the browser: `localStorage['hadaf_dashboard_v1']`
- on the server: `HADAF_DATA_DIR/db.json` (plus `meta.json` = `{version, updatedAt}` and `sessions.json`)

Top-level keys are either **collections** (arrays of records) or **settings** (objects or scalars):

```js
db = {
  // collections (arrays of records, each with a unique `id`)
  classes: [], students: [] /* enrollments */, studentProfiles: [], teachers: [] /* all personnel */,
  shareholders: [], expenses: [], donations: [] /* other income */, bookPurchases: [],
  seminars: [], projects: [], meetings: [], attendance: [], teacherAttendance: [],
  teacherAdvances: [], advanceRequests: [], discountCodes: [], assets: [], classCategories: [],
  activityLog: [],

  // settings
  referralSettings: { referrerDiscount: 5, refereeDiscount: 10 },
  discountCodeSettings: { defaultDiscount: 10, defaultCommission: 5 },
  teacherTaxPercent: 5,

  // one-time migration flags (so migrations never run twice)
  discountCodesSeeded: true, academicAssignment: 1, …
}
```

### 4.2 Record conventions

- Every record has **`id`**, made by `uid()` = `Date.now().toString(36) + random(5)`. The server rejects ids containing `< > " ' \` & \\` or whitespace, so ids can't break out of HTML or inline JS.
- **Dates** are stored as Gregorian `YYYY-MM-DD` strings in **local time** (never `toISOString()`, which converts to UTC and shifts the date). They're converted to Solar Hijri only for display.
- **Money** is stored as plain integers in AFN. It's formatted only for display.
- **References** are ids (`classId`, `teacherId`, `profileId`). Look-ups go through cached helpers (`recordById`, `teacherName`, `className`).
- **Human-readable codes** sit beside ids: student `S{jy}{mm}{seq4}` (e.g. `S14050500012`), and personnel `T…/M…/E…/OM…` by role. The sequence is per prefix (`nextSeqForPrefix`). The server fixes duplicate codes that two devices create at the same time.
- **Branch / unit** is a plain string field (`branch: 'شعبه مرکزی'`), validated against the `BRANCHES` list.
- Example record (expense):

```js
{ id: 'lq2x9a1b3c', branch: 'شعبه مرکزی', category: 'اجارهٔ شعبه', amount: 25000, date: '2026-11-21', note: '' }
```

### 4.3 Making data robust

- At startup **and** after every server load, `migrateLegacyData()` guarantees that every collection is an array and every settings object exists, and fills in fields added in later versions. It is wrapped in `try/catch`, so **a bad local cache can never stop the app from loading**. This rule came from a real outage.
- Collections are listed in **one place** and re-checked after every load. A missing list once broke the attendance page.
- **Activity log**: every create, edit, delete, login and logout calls `logAction(action, entityType, label)`. It records `{id, ts, role, actor, action, entityType, label}`, newest first, capped at 800 entries.
- **Backup/restore**: Settings → download `db` as `hadaf-dashboard-YYYY-MM-DD.json`, or restore from such a file.

---

## 5. Server (`server/server.js`)

Node stdlib only. It listens on `127.0.0.1:8791`, and nginx proxies `/api/` to it.

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | `{ok, version}` |
| `GET /api/directory` | **Public.** Names only (`{shareholders:[{id,name}], teachers:[{id,name,role}]}`) for the login dropdowns |
| `POST /api/login` | `{role, id \| code, password}` → `{token, role, actorId, actorName}`. Returns 401, 429 (throttled) or 409 (server empty) |
| `POST /api/logout` | Ends the session for the Bearer token |
| `GET /api/db?since=N` | The **role-filtered view** of the data, or `{unchanged:true}` if the version is still N |
| `PUT /api/db` | `{baseVersion, force?, data}` → `{version}`, or **409 `{conflict, version, data}`** if `baseVersion` is stale |

**Key server rules:**

- **Sessions:** 32-byte random hex tokens kept in `sessions.json`, valid for 30 days. A session also ends as soon as its person is removed or their role changes.
- **Passwords** are compared with SHA-256 + `timingSafeEqual`. The data is stored in plain JSON on the server, so protect the data folder. A new project should **hash passwords** (scrypt/argon2) instead.
- **Login throttling:** after 20 failures per IP, or 10 per account, within 15 minutes → 429. It needs nginx to send `X-Real-IP`.
- **Per-role views (`viewFor`):** shareholders get everything. Everyone else gets passwords replaced with `__hidden__`. Managers get only their branch (`branch-scope.js`). Students get a trimmed, read-only copy marked `__view: 'student'`.
- **Write protection (`protectOnWrite`):** non-shareholders can't change passwords, shareholder records, assets or special permission flags. The server copies those back from its stored data. When a manager saves, `Scope.mergeWrite` keeps everything outside their branch exactly as it was.
- **Writes are atomic:** write to `file.tmp-PID`, then `rename`. Each successful write bumps `meta.version`.
- **Seeding:** while the server has no data, the first upload is accepted without login. After that, every call needs a token.
- **Max body** 30 MB (photos are stored as data-URLs; images are resized to at most 800 px on upload).
- **One-time server migrations** run at startup (`migrateStoredData`) and are guarded by flags in the data.

---

## 6. Client sync (`js/sync.js`)

- **Token** in `sessionStorage` (`hadaf_token`). Data in `localStorage`.
- Every local change calls `save()` → `persistLocal()` + `scheduleServerPush()` (500 ms debounce) → `renderAll()`.
- The device remembers its **base**: the last copy it got from or saved to the server, with its version. Every push sends `baseVersion`.
- On **409**: a **three-way merge** (`base → mine`, `base → theirs`), record by record (keyed by `id`) and field by field. If two people edit different things, both changes are kept. Only the same field of the same record is decided in favour of the device saving last. The activity logs are merged and re-sorted by time.
- **Poll every 10 s** while the tab is visible (`GET /api/db?since=version`). A pull never overwrites edits that haven't reached the server yet, and it waits while a form or modal is open.
- If a save fails, it **retries every 5 s**. A "dirty" flag in `localStorage` survives reloads.
- A **status badge** in the header shows: synced ✓ / saving… / local mode (offline) / waiting for login / error (server refused).
- **Offline login fallback:** if no server answers, login is checked against the local copy. This is useful for local testing with `python3 -m http.server`.
- Shareholder-only tools: "force upload this device's copy" and "refresh from server".

> For a money exchange product, where balances must never be wrong, keep this design for **settings and master data**. For **transactions**, consider append-only records (never edited in place, only reversed) or a real database with server-side transactions. See §13.

---

## 7. Auth, roles and scoping

### Roles

| Role (login tab) | Sees |
|---|---|
| Shareholder (`سهامدار`) | Everything, including passwords, assets, tax report and activity log |
| Branch manager (`مدیریت`) | Everything except shareholders, assets, tax report and activity log, **limited to their branch** |
| Online manager (`مدیر آنلاین`) | Like a branch manager, but limited to the "Online" unit |
| Teacher (`مدرس`) | Own classes, attendance, own income. With `academicManager: true` also all classes and staff attendance |
| Employee (`کارمند`) | Front desk: classes, students, events, books, discount codes |
| Student | Only their own profile, read-only (logs in with a code + password) |

- **Login screen** ("access gate"): role tabs → choose your name from a dropdown (from `/api/directory`) → password. Students type their code instead. There are per-tab error banners, a show/hide password toggle, a theme toggle and a language toggle. The background is an animated canvas, and login-page notices act as a small Dari changelog.
- **Client side:** `navAllowed(view)` decides menu visibility for each role. `applyRoleVisibility()` hides nav buttons and empty nav groups and sets the role chip ("Role · Name").
- **Shared rule module:** `js/branch-scope.js` is a UMD module used by **both** the browser and the server. It defines `BRANCHES`, which record is in which branch (`classInScope`, `Ctx.visible`), `scopeView` (trim data for a manager) and `mergeWrite` (keep out-of-scope data on save). **Writing the rules once and running them on both sides** is a key pattern to reuse.
- A manager without an assigned branch sees no branch data, and a banner explains why.

---

## 8. Design system (`css/app.css`)

**Identity:** royal violet + gold, taken from the logo. Dark theme is the default. Light theme is a separate set of tokens, not an automatic inversion. Layout uses **logical properties** (`margin-inline-start`, `inset-inline-end`), so the same CSS works in RTL and LTR.

### 8.1 Shared tokens

```css
--font: 'Vazirmatn', system-ui, -apple-system, 'Segoe UI', Tahoma, sans-serif;
--radius-xs: 6px; --radius-sm: 10px; --radius: 14px; --radius-lg: 20px; --radius-xl: 28px; --radius-pill: 999px;
--sidebar-w: 268px; --sidebar-w-collapsed: 76px; --header-h: 72px; --content-max: 1480px;
--ease-out: cubic-bezier(0.16, 1, 0.3, 1); --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
--dur-1: 120ms; --dur-2: 220ms; --dur-3: 360ms;
--fs-xs: 11px; --fs-sm: 12.5px; --fs-base: 14px; --fs-md: 15px; --fs-lg: 18px; --fs-xl: 24px; --fs-2xl: 32px;
--fs-hero: clamp(34px, 4.2vw, 52px);
```

### 8.2 Colour tokens

| Token | Dark (default) | Light |
|---|---|---|
| `--bg` / `--bg-2` | `#0d0918` / `#120d22` | `#f6f4fc` / `#efebfa` |
| `--panel` / `-2` / `-3` | `#161127` / `#1d1733` / `#261e42` | `#ffffff` / `#f5f2fc` / `#ece6fa` |
| `--panel-glass` | `rgba(22,17,39,.72)` | `rgba(255,255,255,.78)` |
| `--border` / `-soft` / `-strong` | white @ 8% / 5% / 14% | `rgba(40,20,90,…)` 10% / 6% / 18% |
| `--text` / `-dim` / `-faint` | `#f4f1fb` / `#b8afd3` / `#8d85aa` | `#1a1330` / `#564e72` / `#767092` |
| `--brand` / `-strong` / `-soft` | `#9b6bff` / `#7c4dff` / `#c9b4ff` | `#6a3ee8` / `#5a2fd6` / `#5530cf` |
| `--brand-grad` | `135deg #8a5cff → #6b3bf0 → #5226c9` | `135deg #7b4dff → #6236e6 → #4a22c2` |
| `--gold` / `-soft` | `#f5b82e` / `#f7c85a` | `#c78a00` / `#a86b00` |
| `--income` (+`-bg`) | `#45d990` | `#0c7a41` |
| `--cost` (+`-bg`) | `#ff8080` | `#c42f2f` |
| `--info` (+`-bg`) | `#8fc1ff` | `#1f5fb8` |
| `--warn` (+`-bg`) | `#fab219` | `#8a5a00` |
| `--series-1/2/3` (charts) | `#3987e5` / `#d95926` / `#199e70` | `#2a78d6` / `#eb6834` / `#1baf7a` |
| `--grid` / `--axis` | `#2a2344` / `#3a325a` | `#ebe7f5` / `#d3cde6` |

Also: `--glow-a/b` (soft radial background glows), `--elev-1/2/3` (shadows), `--scrim` (modal backdrop) and `--focus` (3px brand focus ring).

**Rules:** status colours always come **with an icon or label** (never colour alone). Chart series colours are never used for text. Every token is defined in both themes.

### 8.3 Theme & language switching

- Theme: `<html data-theme="dark|light">`, saved in `localStorage.hadaf_theme`. An inline `<head>` script applies it before first paint, falling back to `prefers-color-scheme`.
- Language: `localStorage.hadaf_lang = 'en'` → `<html lang="en" dir="ltr" class="lang-en">`, then reload. Helper classes `.only-fa` / `.only-en`.

### 8.4 Layout (app shell)

```
┌───────────────────────────────────────────────────────────┐
│ Sidebar (right in RTL)    │ Header: title + subtitle      │
│  brand (logo + name)      │   search (Ctrl K) · EN/دری ·  │
│  nav groups:              │   theme · role chip+sync dot  │
│   General / Education /   │   · logout                    │
│   HR / Finance / Admin    ├───────────────────────────────┤
│  (sliding active          │ branch notice (managers)      │
│   indicator)              │ <section class="view active"> │
│  footer: user card,       │   topbar (export + "+ New")   │
│   logout, collapse        │   panel → filterbar → table   │
└───────────────────────────────────────────────────────────┘
Phones: sidebar becomes a slide-in drawer with a backdrop; bottom tab bar
(4 most important allowed pages + "Menu").
```

- **Navigation:** each page is a `<section class="view" id="view-{name}">`. A nav button has `class="navbtn" data-view="{name}"` with an inline SVG icon and `.nav-label`. `switchView(name)` toggles `.active`, sets the header title and subtitle from `VIEW_TITLES[name]`, and updates `#name` in the URL (history push), so the browser back button works and closes modals first.
- **Rendering:** `VIEW_RENDERERS = { view: ['renderFn', …] }`. After `save()` only the **visible** page re-renders. Other pages are marked stale and re-render when opened. This keeps the app fast with thousands of records.

### 8.5 Components (CSS classes)

| Group | Classes |
|---|---|
| Shell | `.app`, `.sidebar`, `.brand`, `.nav-group(-title)`, `.navbtn`, `.nav-indicator`, `.sidebar-foot`, `.app-header`, `.role-chip`, `.sync-dot`, `.avatar`, `.branch-notice`, `.tabbar`, `.mobile-nav-backdrop`, `.skip-link` |
| Buttons | `.btn` (brand gradient), `.btn.ghost`, `.btn.secondary`, `.btn.small`, `.icon-btn`, `.theme-toggle-btn`, `.search-trigger` |
| Containers | `.panel` + `.panel-head` (h2 with inline icon + `.sub` + action button), `.topbar`, `.sectiontitle` |
| Stat tiles | `.cards` > `.card` (label · big number `.num` · `.delta` up/down · `.sparkline`), `.meter` |
| Dashboard home | `.dash-greeting`, `.quick-actions`, `.hero` (`.hero-eyebrow`, `.hero-figure`, `.hero-sub`, `.hero-split`), `.dash-grid`, `.dash-stack`, `.attention-list`, `.collect`, `.dash-tables` |
| Tables | `.table-scroll` > `table`, `.row-actions` (edit/delete), `.empty` (empty-state text), `.pagination` (+`.pagination-info`) |
| Tags / chips | `.tag` + `income` / `cost` / `info` / `warn` (status pills), `.badge`, `.code-badge`, `.chip(.active)` filter chips inside `.filterbar` |
| Forms | `.field` (label + input), `.field-row` (2-column grid), `.money-input`, `.calc-box` (live calculation summary), `.hint`, `.upload-box`, `.pw-input-wrap` + `.pw-toggle-btn` |
| Modal | `.overlay` > `.modal(.wide)` with `h3` title … `.modal-actions` (Cancel ghost + Save). The second layer is `.class-picker-overlay` (popup table picker) |
| Charts | `.viz`, `.viz-toolbar`, `.viz-legend`, `.viz-tooltip`, `.viz-table` (table view of the same data) |
| Misc | `.progress-outer/.progress-inner`, `.log-item`, `.task-row`, `.export-bar`, `.cmdk*` (command palette), `.access-gate`, `.gate-*` (login) |

### 8.6 Responsive rules

- Breakpoints: `1680`, `1600`, `1280`, `1100`, `900` (sidebar → drawer, tab bar appears), `640/600` (phones).
- `@media (pointer: coarse)` → bigger touch targets.
- **Responsive tables:** `ui.js` adds `data-label="<column name>"` to every cell. On phones, tables with 5 or more columns (`table.rt`) show **each row as a card** with labels. The actions cell stays visible. `.keep-table` opts out (e.g. attendance grid).
- `@media print` hides the shell. `prefers-reduced-motion` turns animation off. `forced-colors` is supported.

### 8.7 Motion (`js/ui.js`, optional layer)

Count-up numbers (`data-count` + `data-fmt="afn|num|int"`), view entrance fade/slide, a sliding sidebar indicator, chart line draw-in, subtle hero parallax and the animated login canvas. Everything is wrapped so the app works without GSAP.

### 8.8 Charts (`js/charts.js`)

House rules: **one y-axis, 2px lines, a legend for every multi-series chart, sparse direct labels at line ends, a crosshair + tooltip for mouse, touch and keyboard, and a table-view twin** so no value is only reachable by hovering. Axis labels use short money (`۱۲۰ هزار`, `1.2M`). The dashboard shows a 6-month income vs. cost trend by Solar Hijri month.

### 8.9 Icons

Inline SVG, 24×24 viewBox, `fill="none"`, `stroke-width="2"`, `stroke="currentColor"`, `aria-hidden="true"`. Feather/Lucide style, no icon font.

---

## 9. UI patterns (how every page is built)

### 9.1 A standard CRUD page

```html
<section class="view" id="view-expenses">
  <div class="topbar" style="justify-content:flex-end;">
    <div class="export-bar" id="export-expenses"></div>       <!-- timeframe select + "Excel export" -->
    <button type="button" class="btn" onclick="openExpenseModal()">+ هزینه جدید</button>
  </div>
  <div class="panel">
    <div class="filterbar" id="expenses-filters"> chips… </div>
    <input id="expenses-search" placeholder="جست‌وجو…" oninput="debounced(…)">
    <div class="table-scroll"><table><thead>…</thead><tbody id="expenses-table"></tbody></table></div>
    <div class="empty" id="expenses-empty" style="display:none;">هنوز … ثبت نشده.</div>
    <div class="pagination" id="expenses-pagination"></div>
  </div>
</section>
```

Each feature has the same set of functions:

```js
function renderExpenses()      { /* filter → search → paginateList('expenses', list) → rows HTML via esc() */ }
function openExpenseModal(id)  { openModal(`<h3>…</h3> <div class="field-row">…</div> … <div class="modal-actions">…</div>`); }
function saveExpense(id)       { const rec = {id: id||uid(), …}; /* replace or unshift */ logAction(id?'ویرایش':'ایجاد', 'هزینه', label); closeModal(); save(); }
function deleteExpense(id)     { if(!confirm('… حذف شود؟')) return; db.expenses = db.expenses.filter(x=>x.id!==id); logAction('حذف', …); save(); }
function expensesToRows(list)  { return list.map(e => ({ 'شعبه': e.branch, 'مبلغ (افغانی)': e.amount, 'تاریخ': toJalali(e.date), … })); }
```

- New records go to the **top** (`unshift`). Lists are shown newest first.
- **Pagination:** `PAGE_SIZE = 20`, state per list in `paginationState[key]`, "‹ Previous · Page X of Y · Next ›".
- **Search inputs** are debounced (`debounced(key, fn)`).
- **Filter chips** for branch or status. **Timeframe filters** (`TIMEFRAMES`): all, today, this week (from Saturday), this month, last month, this season, this half-year, this year, all in Solar Hijri terms (`getRange`, `filterByDate`).

### 9.2 Forms

- Money fields: `class="money-input" oninput="formatMoneyInput(this)"` adds thousands separators while typing. Read them back with `moneyNum(id)`, which accepts **Persian (۰-۹) and Arabic-Indic (٠-٩) digits** and strips `, ٬ ،`.
- Dates: `jalaliPicker(idPrefix, isoDate)` = three selects (day · month name · year ±5), read with `jalaliPickerValue(idPrefix)`, which clamps the day to the month's length (handles the 30 Hut leap day).
- Live calculation box (`.calc-box`) for totals and discounts while typing.
- A popup **picker table** (searchable, with an option to show finished items) instead of a long `<select>` when choosing from many records.
- Photos: `readImageAsDataURL`, resized to at most 800 px before storing.

### 9.3 Dashboard home

Greeting + today's Solar Hijri date + quick actions → **hero** (main figure for the current month, with change vs. last month) → **stat tiles** → 6-month trend chart + "needs attention" list + collection meter → tables of latest items, each with "View all".

### 9.4 Command palette

`Ctrl/⌘ + K`: jump to any page the role allows, or run quick actions ("New registration", "New expense", "Toggle theme", "Log out").

### 9.5 Excel export & printing

- Each list has `xToRows(list)` → objects with Dari column headers → `downloadWorkbookFromRows({sheetName: rows}, 'hadaf-name')` → `hadaf-name-YYYY-MM-DD.xlsx`. Headers and cells are translated when the UI is in English. A full report exports several sheets at once.
- **Printing** opens a new window with its own clean HTML. Print settings are **saved per device** in `localStorage`: paper size (80 mm thermal roll, A4, A5, A3, Letter, Legal) and orientation. Receipts are designed for an **80 mm thermal printer** (72 mm printable).

---

## 10. Language & localisation

### 10.1 Dari ↔ English (`js/i18n.js`)

- The app is **written in Dari only**. English is a **translation layer**, not a second copy of the UI.
- `js/i18n-en.js` is a dictionary `{ 'Dari phrase': 'English' }`. Patterns are supported: `'{0} شاگرد': '{0} students'`.
- When English is on, the engine translates text nodes, placeholders, titles, `alert/confirm/prompt`, print windows and Excel rows. A `MutationObserver` translates content as it is rendered. Unknown long strings are split at separators (`· ، : ( ) /`) and translated piece by piece. User-typed text (names, notes) is left as is.
- Lookups normalise digits, Arabic `ي/ك` → Persian `ی/ک`, and punctuation. `window.__i18nMissing` lists untranslated strings for checking coverage.
- Elements marked `data-no-tr` are skipped.

### 10.2 Numbers, money, dates

```js
numFmt(120000)  // '۱۲۰,۰۰۰'  (Latin digits in English)
afn(120000)     // '۱۲۰,۰۰۰ افغانی' | '120,000 AFN'
toJalali('2026-11-21') // '۳۰ عقرب ۱۴۰۵'
faDigits(12)    // '۱۲'
```

- Afghan month names: حمل، ثور، جوزا، سرطان، اسد، سنبله، میزان، عقرب، قوس، جدی، دلو، حوت (English: Hamal, Sawr, Jawza, Saratan, Asad, Sunbula, Mizan, Aqrab, Qaws, Jadi, Dalw, Hut).
- Seasons: بهار، تابستان، پاییز، زمستان. **The week starts on Saturday**, and Friday is the day off.
- Conversion: `g2jParts(iso) → [jy, jm, jd]`, `j2gISO(jy, jm, jd) → iso` (pure arithmetic, no library).
- `dateToISO(new Date())` builds the date from local components. **Never use `toISOString()`** for dates, because Afghanistan is UTC+4:30 and the date would shift back a day.

---

## 11. Security checklist (as applied in Hadaf)

- Every stored value rendered through `innerHTML` goes through **`esc()`**. Values inside inline `onclick="f('…')"` go through **`escJs()`**.
- The server validates record ids, so they can't inject HTML or JS.
- The server enforces data visibility and write permissions. The client only hides menus.
- Passwords are never sent to non-shareholders (`__hidden__` placeholder). Passwords are generated as unique random strings and shown **once**.
- Login throttling, HTTPS only, `Cache-Control: no-store` on API responses.
- Known limitation, documented in the README: non-manager staff receive most data. A money exchange app should **trim data per role on the server for every role**.

---

## 12. Deployment & operations

**Local:**

```bash
PORT=8080 HADAF_DATA_DIR=./data STATIC_DIR=. node server/server.js
```

**Production:** nginx serves static files and proxies `/api/` → `127.0.0.1:8791`. systemd keeps the Node process alive.

```nginx
server {
    listen 443 ssl;
    server_name hadaf.example.com;
    root /var/www/hadaf;
    index index.html;
    client_max_body_size 30m;
    location /api/ {
        proxy_pass http://127.0.0.1:8791;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Authorization $http_authorization;
    }
    location / { try_files $uri $uri/ /index.html; }
}
```

```ini
# /etc/systemd/system/hadaf-sync.service
[Service]
Environment=PORT=8791 HADAF_DATA_DIR=/var/www/hadaf-data
ExecStart=/usr/bin/node /var/www/hadaf/server/server.js
Restart=always
```

- **Back up `HADAF_DATA_DIR` regularly** (`db.json`, `meta.json`, `sessions.json`).
- `server/staff-admin.js`: a CLI on the server to add a staff member or reset a password without the UI.
- **DEPLOY.md** has one section per release, newest first: *what changes for users → steps → check it works → rollback*. Always back up the data before deploying.
- Workflow: every change is a PR with a clear "What changes" description and a matching DEPLOY.md section, and asset versions (`?v=`) are bumped.

---

## 13. Adapting this blueprint to a Money Exchange (Sarafi) dashboard

### 13.1 What to keep unchanged

- The stack (no build, vanilla JS, Node stdlib server, nginx, systemd), file layout and load order.
- The **design system**: tokens, components, light/dark, RTL-first, Vazirmatn, responsive tables-as-cards, tab bar, command palette, motion layer. Change only `--brand*`, `--gold*` and the logo to the new brand. Keep `--income` (green) and `--cost` (red); they map naturally to buy/sell or in/out.
- Dari-first + English layer, Solar Hijri calendar, Persian digits, `moneyNum` accepting all digit sets.
- Shared rule module for browser and server (`branch-scope.js` → e.g. `office-scope.js` for exchange offices/branches).
- Role-filtered server views, write protection, activity log, backups, Excel export, thermal receipt printing (very common in sarafi offices).

### 13.2 What to change

| Hadaf concept | Sarafi equivalent |
|---|---|
| Branches (شعبه) | Exchange offices / counters (and partner sarafis in other cities or countries) |
| Shareholders | Owners / partners (profit share) |
| Branch manager | Office manager |
| Teacher / employee | Cashier (صراف/تحویلدار), accountant |
| Student profile | **Customer** (مشتری) with ID/Tazkira photo, phone, KYC fields |
| Classes / enrollments | **Accounts / ledgers** per customer per currency |
| Tuition paid / remaining | **Balances** (receivable / payable, `طلب / بدهی`) per currency |
| Expenses / other income | Office expenses, **commission income**, exchange profit |
| Discount codes | Commission rates / special customer rates |
| Single currency `afn()` | **Multi-currency** formatter `money(amount, 'USD'|'AFN'|'PKR'|'IRR'|'EUR'|'AED'|'SAR'…)` |

### 13.3 New features a sarafi dashboard needs

- **Currencies & daily rates:** a rates table (buy/sell per currency, by date and time), a rate history chart and a "today's rate board" for the counter (large font, printable).
- **Exchange transaction:** customer (or walk-in), from currency → to currency, amount, rate, commission, profit (vs. the cost rate), cashier, office, printable receipt.
- **Hawala / transfers (حواله):** sender, receiver, destination office or partner, amount + currency, fee, **hawala code**, status (pending → paid → cancelled), who paid it out and when, receiver ID check.
- **Cash drawers (صندوق) per currency per office:** opening balance, ins, outs, expected vs. counted closing balance, daily close.
- **Customer ledgers:** statement per customer per currency, running balance, printable and exportable statement.
- **Partner sarafi accounts:** inter-office balances (who owes whom) and settlements.
- **Reports:** daily turnover per currency, profit per currency and office, open hawalas, cash position, top customers. Timeframes reuse `TIMEFRAMES`.
- **Compliance:** customer ID documents, transaction limits, a large-transaction flag and a full audit trail (the activity log, never trimmed for financial actions).

### 13.4 Data rules that matter more for money

- Store amounts as **integers in the smallest unit** (or as decimal strings) together with the **currency code**. Never mix currencies in one number field.
- Store the **rate used** on every transaction, never look it up later.
- Make financial records **append-only**: a mistake is fixed with a **reversal** record, not an edit or delete. Keep `createdBy`, `createdAt`, `officeId` on each record.
- Hadaf's whole-document sync with last-writer-wins per field is fine for settings. **Balances must be computed from transactions**, not stored as editable numbers, so a merge can never corrupt them. For heavy use, consider moving transactions to SQLite (still a single file, easy to back up) with server-side validation.
- Hash passwords (scrypt), and trim data per role on the server for **every** role.

### 13.5 Suggested starting page list

Dashboard · Rate board · Exchange (buy/sell) · Hawala (send / pay out) · Customers · Customer ledgers · Partner sarafis · Cash drawers & daily close · Expenses · Reports · Staff · Owners · Activity log · Settings (currencies, offices, receipt printer, backup).

---

## 14. Conventions summary (checklist for the new project)

- [ ] `index.html` with `lang="fa" dir="rtl" data-theme="dark"`, a theme script in `<head>`, and `i18n.js` in `<head>`
- [ ] `css/app.css` with the tokens from §8 (both themes) and logical properties only
- [ ] Self-hosted Vazirmatn (Arabic + Latin subsets, `font-display: swap`, preload the Arabic file)
- [ ] One `db` object, the collections list in one place, a `migrate…()` wrapped in try/catch
- [ ] `save()` = persist locally + schedule server push + re-render the active view
- [ ] `uid()`, `esc()`, `escJs()`, `numFmt()`, `money()`, `toLatinDigits()`, `moneyNum()`, `dateToISO()`, `toJalali()`, `jalaliPicker()`
- [ ] Every page: `render…`, `open…Modal`, `save…`, `delete…`, `…ToRows`, with `logAction` on each change
- [ ] `VIEW_TITLES`, `VIEW_RENDERERS`, `navAllowed()`, hash routing, back button closes the modal
- [ ] Server: health, directory, login, logout, `GET/PUT db` with version + 409 conflict, per-role view, protect-on-write, atomic writes, throttling
- [ ] Shared scope module used by both browser and server
- [ ] Pagination 20, debounced search, filter chips, timeframe filters, Excel export, thermal receipt printing
- [ ] Responsive tables → cards on phones, bottom tab bar, `Ctrl+K` palette
- [ ] `?v=` cache-busting on every asset, README + DEPLOY.md per release
