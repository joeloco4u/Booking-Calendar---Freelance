# Developer Guide — Freelance Latam Pool Booking Calendar

This guide is written for a developer who has never seen this repository. Every technical claim below comes from the current repository contents (`src/`, `google_apps_script.js`, configs, and git history). Anything that cannot be verified from the repo (Google Sheet layout, Apps Script deployment settings, Vercel project settings) is explicitly flagged **VERIFY MANUALLY**.

---

## 1. Project Overview

### What the app does
A small weekend pool/facility booking system for Freelance Latam:

- **Public users ("Freelancers")** browse a marketing landing page, open a monthly calendar, pick an available weekend slot, and submit a booking request with their name, phone, email, optional extras (grill, dominoes, ping-pong), and rule/policy acceptance.
- **Admins ("Office Managers")** log in at `/admin` with a shared password, review pending requests, approve/reject bookings, reschedule approved bookings, and lock/unlock days or individual slots for maintenance with an optional custom reason.

### Who uses it
- **Public booking users**: employees/freelancers reserving the pool. Route `/` and `/booking`.
- **Admins**: office managers reviewing and managing requests. Route `/admin` (no link from the public landing page; access by direct URL or the email CTA link).
- **Automated email recipients**:
  - The requester receives an email on booking submission (if a valid-looking email was supplied) and on approval.
  - Office manager emails are read from the Google Sheet and receive an HTML notification on every new booking.

### Supported languages
- **EN and ES** via `src/i18n.ts` (`translations.es`, `translations.en`).
- Default language is **`'en'`** (`src/App.tsx:109`), toggled in the header/landing page; not persisted.
- **Inconsistency:** many UI strings, alerts, and all backend emails are Spanish-only or hardcoded English (e.g., `"Admin Dashboard"` at `AdminDashboard.tsx:153`, `"Optional reason"` at `AdminCalendar.tsx:304`, `"Backend error: ..."` alerts, Spanish backend messages). English mode is therefore partial.

### Key features
| Feature | Where it lives | Notes |
|---|---|---|
| Landing page (marketing/rules/pricing/FAQ) | `src/components/LandingPage.tsx` | Static content from `i18n.ts` |
| Monthly availability calendar | `src/components/Calendar.tsx` | Only Fri/Sat/Sun selectable; weekday/past disabled |
| Booking request form | `src/components/ReservationForm.tsx` | Two steps: slot/policy preview, then details; extras; phone/email validation |
| Booking submission | `POST { action: "book" }` | Writes row, sends user + manager emails |
| Admin login | `src/components/AdminDashboard.tsx`, `api.ts:71` | Password validated against `"Admin Config"` sheet, stored in `sessionStorage` as `adminToken` |
| Approve / reject | `AdminBookings.tsx`, `AdminCalendar.tsx` | Approve writes fee + emails user; reject clears the slot |
| Cancel / release | `AdminBookings.tsx` | Clears the slot (`cancel` action); backend also has unused `clear` |
| Reschedule | `ReschedulePanel` in `AdminBookings.tsx` | Moves booking to an Available row in any month; optional +$10 penalty |
| Lock/unlock day or slot | `AdminCalendar.tsx` | Writes `MANTENIMIENTO` in name column and custom reason in note column |
| Dashboard KPIs / Freelancers view | `AdminDashboard.tsx`, `AdminUsers.tsx` | Computed client-side from current month rows |
| Settings (fee/rules) | `AdminSettings.tsx` | **Unreachable from navigation** and in-memory only (see §3/§9) |

Fixed business facts in the code:
- Slots: `"9 am a 6 pm"` (displayed 9:00 AM – 5:30 PM) and `"7 pm a 3 am"` (displayed 7:00 PM – 3:00 AM) (`src/utils/schedule.ts:3-6`).
- Availability: Friday night only, Saturday both, Sunday day only (`src/utils/schedule.ts:17-28`).
- Default fee `$60` USD; late-reschedule penalty `+$10`; cancellation/no-show penalty `$10` (hardcoded in multiple places; see §7).

---

## 2. Architecture & Data Flow

### High-level architecture
```mermaid
flowchart LR
    U[Public user browser] -->|GET /booking| FE[React + TypeScript + Vite SPA<br/>hosted on Vercel]
    A[Admin browser] -->|GET /admin| FE
    FE -->|src/services/api.ts<br/>fetch GET ?mes=... / POST JSON body| GAS[Google Apps Script Web App<br/>(/exec)]
    GAS -->|SpreadsheetApp| SH[(Google Sheet<br/>monthly tabs + Admin Config tab)]
    GAS -->|MailApp.sendEmail| MAIL[Email: requester & office managers]
    GAS -.->|ContentService JSON, HTTP 200| FE
```

- **Frontend**: React 19 + TypeScript + Vite 8, Tailwind CSS v4, `react-router-dom` v7. No backend server in the repo; all data access goes through `src/services/api.ts`.
- **Backend**: a single Google Apps Script file, `google_apps_script.js`, deployed as a Web App under `/exec`. It is bound to a Google Spreadsheet and reads/writes sheet tabs directly.
- **Database**: Google Sheets. One tab per month named like `Enero - 2026`, plus an `"Admin Config"` tab.
- **Routing**: `BrowserRouter` with `/`, `/booking`, `/admin`; unknown routes redirect to `/` (`src/App.tsx:352`). `vercel.json` rewrites all paths to `/index.html` for SPA deep links.

### Frontend data flow, caching, refresh
- Central state lives in `AppContent` (`src/App.tsx:107-356`): `viewDate`, `monthData`, `isLoading`, `error`, and an in-memory `cache` keyed by `currentMonthStr` (`"Enero - 2026"`, always Spanish month names, `src/App.tsx:17-20,128`).
- Fetch path:
  - `fetchMonthData(mes)` → `GET {GAS_URL}?mes=<encodeURIComponent(mes)>` (`src/services/api.ts:37-47`).
  - `doGet` reads columns A–G rows 2..lastRow and returns computed rows (`google_apps_script.js:88-143`).
- On month change (`useEffect`, `src/App.tsx:145-178`):
  - If the month is cached, use cached data immediately and **do not refetch**.
  - Otherwise fetch, set loading, and on success store into `monthData` and `cache`.
  - On failure, `monthData` is cleared to `[]` and `error` becomes `true`; the error banner is shown.
- `refreshData()` (`src/App.tsx:130-143`) forces a fetch for `currentMonthStr`, updates `monthData` and the cache. It is passed to:
  - `ReservationForm` after successful submission.
  - Admin actions after mutations (`onRefresh`), and the admin retry button on `ErrorBanner`.
- Mutations in the admin screens are **optimistic**: `AdminBookings` and `AdminCalendar` update `monthData` immediately via `onMonthDataChange`, then call the API, then call `onRefresh()` in both success and failure paths (`AdminBookings.tsx:231-309`, `AdminCalendar.tsx:100-184`).
- The public booking view and admin view share the same `monthData`, `viewDate`, and fetch state. `AdminBookings` reschedule panel fetches other months directly with `fetchMonthData` and bypasses the cache (`AdminBookings.tsx:79-100`).
- **Cache caveats**: cached months never expire or background-revalidate; optimistic updates change `monthData` but not `cache` (`onMonthDataChange` is `setMonthData` only); other users' changes are invisible until a forced refresh/remount. See §9.

### Critical frontend/backend mismatch
`doGet` returns `{ data: results }` with **no `success` field** (`google_apps_script.js:139`), while `fetchMonthData` throws whenever `!json.success` (`src/services/api.ts:40`). Since `json.success` is `undefined`, `!json.success` is `true` → **every successful `doGet` response is treated as an error** in the committed code. This is likely a deployment/code drift bug; fix or verify production before relying on the UI. Details in §9.

---

## 3. Repository Structure

```
.
├── google_apps_script.js        # Entire backend: doGet, doPost actions, email, sheet logic
├── index.html                   # Vite HTML entry, title, logo favicon
├── package.json                 # Scripts + deps (React 19, Vite 8, Tailwind 4, oxlint)
├── vercel.json                  # SPA rewrite: all routes -> /index.html
├── vite.config.ts               # react() + tailwindcss() plugins only
├── tsconfig.json                # Project references (app + node)
├── tsconfig.app.json            # TS config for src/ (no "strict": true; noUnused* on)
├── tsconfig.node.json           # TS config for vite.config.ts
├── .oxlintrc.json               # oxlint plugins React/TS/oxc + two rules
├── .gitignore                   # ignores node_modules, dist, .env, .env.local, etc.
├── README.md                    # Generic Vite template README (not app documentation)
├── public/
│   └── FlatamLogo.png
└── src/
    ├── main.tsx                 # React root (StrictMode)
    ├── App.tsx                  # Routes, shared state, month fetching/cache, admin gating
    ├── index.css                # Tailwind import, theme tokens, animations, utility classes
    ├── i18n.ts                  # ES + EN translation object (typed from `es`)
    ├── services/
    │   └── api.ts               # GAS URL, fetchWithTimeout, all API wrappers/types
    ├── utils/
    │   ├── date.ts              # cleanDate (unused), extractDay, formatDisplayDate
    │   └── schedule.ts          # SLOT values, getDayType, getAvailableSchedules
    ├── components/
    │   ├── LandingPage.tsx      # Public marketing page (header/hero/rules/included/how/pricing/FAQ/CTA/footer)
    │   ├── FacilityLanding.tsx  # Small hero above the booking calendar (used by BookingView)
    │   ├── Calendar.tsx         # Reusable month grid (public + admin modes via `admin` prop)
    │   ├── ReservationForm.tsx  # 2-step booking form + slot occupancy checks
    │   ├── Layout.tsx           # Header + scrollable main wrapper
    │   ├── Header.tsx           # Public/admin header, language toggle, mobile drawer
    │   ├── ErrorBanner.tsx      # Generic server error + optional retry
    │   ├── AdminDashboard.tsx   # Login gate, KPIs, month nav, embeds AdminBookings
    │   ├── AdminBookings.tsx    # Pending/Approved lists, detail modal, reject modal, reschedule panel
    │   ├── AdminCalendar.tsx    # Admin month calendar, day sheet, approve/reject, lock/unlock, reason input
    │   ├── AdminUsers.tsx       # Client aggregation for current month
    │   └── AdminSettings.tsx    # Fee/rules/schedule settings UI — unreachable via nav
    └── images/                  # Pool photos used in LandingPage/ReservationForm
```

### Dead / unreachable / suspicious files & exports
- **`AdminSettings.tsx` is not reachable through navigation** in the current code. `AdminSection` includes `'settings'` (`Header.tsx:18`), and `App.tsx:339-347` renders `AdminSettings` in the final `else` branch, but `ADMIN_NAV` only lists `dashboard`, `bookings`, `calendar`, `users` (`Header.tsx:32-37`). No code calls `onNavigate('settings')`. Its fee/rules edits are local state only and are lost on reload.
- **`cleanDate`** in `src/utils/date.ts:1` is exported but never imported anywhere.
- **Backend `clear` action** exists in `google_apps_script.js:368` (same as `cancel`) and is listed in `PROTECTED_ACTIONS`, but no wrapper in `api.ts` calls it.
- **`MonthDataRow.status`** includes `'Rejected'` (`api.ts:34`), but the backend never emits `Rejected` (reject clears the row to `Available`).
- **`/admin` is only reachable by direct URL** from the public site: there is no admin link in `LandingPage`/`Header` for public users; the manager email CTA links to a hardcoded Vercel `/admin` URL (`google_apps_script.js:298`).
- `AdminDashboard` embeds `AdminBookings` (`AdminDashboard.tsx:217-230`), and the same component is also rendered directly under the `bookings` nav section (`App.tsx:309-322`) — duplicated view surface, not dead.
- `README.md` is the default Vite React template; it does not describe this app. `.env` exists locally but is gitignored; only `VITE_GAS_URL` is defined (see §8).
- `AdminBookings` imports `Loader2`, `CalendarClock`, etc.; all imported components are used. Lint warnings are listed in §9.

---

## 4. Google Sheets Schema & Configuration

All sheet names and layouts are **conventions in `google_apps_script.js`**, not migrations or validation. **VERIFY MANUALLY** against the real spreadsheet.

### Monthly booking tabs (`Enero - 2026`, `Febrero - 2026`, …)
- Tab name format generated by the frontend: `${MONTH_NAMES_ES[month]} - ${year}` (`src/App.tsx:17-20,128`; repeated in `AdminBookings.tsx:37-50`). Month names are Spanish, separator is `" - "` (space-hyphen-space), e.g. `Septiembre - 2026`. Sheet lookup is exact (`getSheetByName`), so a name mismatch returns no data / "Sheet not found".
- Row 1 is treated as headers and skipped (`getRange(2, ...)`). Rows 2..`getLastRow()` are data; one row is assumed to represent one fixed date + schedule slot. `rowIndex` returned to the client is the **1-based sheet row number**.
- `doGet` requests 7 columns starting at A (`getRange(2, 1, lastRow - 1, 7)`, `google_apps_script.js:100`) but only uses A–F; G (`row[6]`) is read and discarded.

| Col | 0-based `row[i]` | doGet field | Read by | Written by |
|---|---|---|---|---|
| A | 0 | `name` | doGet; approve reads for email; reschedule copies; lock conflict check | `book` writes name; `reject`/`cancel`/`clear` clear; `lock` writes `MANTENIMIENTO`; `unlock` clears; `reschedule` clears old / writes new |
| B | 1 | `date` | doGet; approve reads for email; lock/unlock `dateMatches`; reschedule leaves as pre-populated | **Never written by any action** (pre-populated slot date) |
| C | 2 | `fee` | doGet; approve writes; reschedule reads/copies/penalizes | `book` clears; `approve` writes `payload.fee \|\| 60`; `reject`/`cancel`/`clear`/`lock`/`unlock` clear; `reschedule` clears old / writes new |
| D | 3 | `schedule` | doGet; approve reads for email; lock filters rows by schedule | **Never written by any action** (pre-populated slot schedule) |
| E | 4 | `note` | doGet; reschedule reads/copies | `book` writes extras string; `reject`/`cancel`/`clear`/`lock`/`unlock` clear; `lock` writes reason; `reschedule` moves note and appends penalty text |
| F | 5 | `conciliado` (in doGet) / contact (in other actions) | doGet checks for reconciled flag; approve extracts `Correo:` email; reschedule copies | `book` writes contact string `"Tel: <phone> \| Correo: <email>"`; `reject`/`cancel`/`clear`/`lock`/`unlock` write `false`; `reschedule` copies to new row |
| G | 6 | — (fetched, ignored) | — | Never written |

**Column F is overloaded (schema collision — verify manually):**
- `doGet` treats F as a reconciled/paid boolean (`row[5]` named `conciliado`; values `true` / `"TRUE"` / `"VERDADERO"`), `approve` reads F as `contacto` and extracts the email, `book` writes contact info into F (`google_apps_script.js:187-193`), and `reject`/`cancel` clear F to `false` with the comment "Uncheck conciliado". The code cannot simultaneously mean "checkbox reconciled" and "contact info"; the live sheet layout must be verified. Also because `book` writes contact into F, `reject`/`cancel` wipe the stored contact.

**Background colors** (`#fff2cc` approved, `#fde68a` locked, `null` cleared) are written for visual feedback only; the backend never reads cell colors.

**Fixed slot assumptions**: rows B (date) and D (schedule) are pre-existing constants. The frontend matches a selected slot to a row by day-of-month (`extractDay(row.date)`) and normalized schedule (`lowercase`, remove whitespace) comparing against `"9 am a 6 pm"` / `"7 pm a 3 am"` (`ReservationForm.tsx:147-155`). If the sheet schedule text differs (e.g., `"Turno día"`), no row matches and the user cannot submit. **VERIFY MANUALLY** that D values equal the option values in `src/utils/schedule.ts:3-6` (case/spacing-insensitive).

### Date format assumptions
- `doGet` returns `date ? date.toString() : ''` (`google_apps_script.js:132`), so a Sheets native `Date` becomes a locale string; the frontend parses with `new Date(raw)` or a `D/M/YYYY` fallback (`src/utils/date.ts:25-50`).
- Lock/unlock matches rows using `dateMatches(storedDate, "YYYY-MM-DD")` (`google_apps_script.js:14-44`), which handles native `Date` objects or text containing a day number and English/Spanish month name/number. Actual stored date format is **VERIFY MANUALLY**.
- `AdminBookings.formatDisplayDate` assumes `D/M/YYYY` regex first, then `new Date(raw)` (`src/utils/date.ts:38-50`).

### `"Admin Config"` tab
Two unrelated layouts are read from the same tab:

1. **Admin credentials** (`isValidAdmin`, `google_apps_script.js:65-77`):
   - Row 1 is treated as headers (`i` starts at 1).
   - **Column B** (`data[i][1]`) rows 2+ are compared as strings to the submitted login password / `adminToken`.
   - Column A is not actually used despite the stale comment "Column A = Username, Column B = Password" and the comment referencing an `"Admins"` sheet (no sheet named `"Admins"` is used anywhere; git history shows previous sheet names `"Admins"` / `"Contacto Admin"`).
   - No requirement that only one row matches; any row's column B value is accepted. Plaintext passwords are stored in the sheet.
2. **Office manager notification emails** (`google_apps_script.js:248-264`):
   - Reads range **`C2:D2`** (row 2, columns C and D), concatenates the two cells as text, and extracts all emails via regex.
   - Assumes row 2 contains manager emails in C2 and/or D2; extra rows/other columns are ignored.
   - Column A in row 2 is not used.

### Status derivation (`doGet`, `google_apps_script.js:114-127`)
Evaluated in this exact order per row:
1. `Maintenance` — `isMaintenanceName(name)`: trimmed, uppercase name equals `MANTENIMIENTO` or `🔧 MANTENIMIENTO` (`MAINTENANCE_NAME = "MANTENIMIENTO"`).
2. `Approved` — `isReconciled` (F is boolean `true` or string `TRUE`/`VERDADERO`, case-insensitive) **OR** `hasFee` (C is not `""`, not `0`, not null).
3. `Available` — trimmed name is empty.
4. `Pending` — otherwise (non-empty name, no fee/reconciled).

Notes/gotchas:
- Because the `Approved` check precedes the `Available` check, a row with an empty name but a non-zero fee/reconciled value reports `Approved`, not `Available`.
- The `fee` returned for `Maintenance` rows is forced to `0`; otherwise `fee || 0` (`google_apps_script.js:134`).
- Returned row shape: `{ rowIndex, name, date, schedule, fee, note, status }` — **`email` and `phone` are never returned**, even though frontend types/components expect optional `email`/`phone` fields. The contact string in F is not parsed into them.
- `Rejected` is not produced; rejecting clears A/C/E/F and resets background so the row becomes `Available` again.

### Lock reasons mapping
`lock` (`google_apps_script.js:426-490`):
- Writes `MANTENIMIENTO` to **A**, `""` to **C**, `reason` (trimmed, default `"Mantenimiento"` if missing/blank) to **E** (note), `false` to **F**, yellow background. Date B and schedule D are untouched.
- Matched rows are found by `dateMatches(B, payload.date)` and, unless `schedule` is omitted/`'both'`/`''`, by exact trimmed string equality with **D**.
- Conflict detection: any matched row with non-empty name that is not maintenance is a conflict unless `force === true`. With `force`, it overwrites (cancels) those bookings.
- `unlock` clears A/C/E/F and background on matched rows (does not reset B/D); it also wipes the custom reason. It does not check whether rows were actually in Maintenance state.

---

## 5. API Contract (`src/services/api.ts` ↔ `google_apps_script.js`)

Base URL: `import.meta.env.VITE_GAS_URL` if set, otherwise a **hardcoded fallback `/exec` URL** in `src/services/api.ts:1-3` (placeholder: `https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec`). All requests go to the same `/exec` URL.

### Transport & Apps Script quirks
- **All `doPost`/`doGet` responses use HTTP 200**, including logical errors. Errors are returned in JSON as `{ "success": false, "error": "..." }` via `jsonResponse` + `ContentService` (`google_apps_script.js:49-53`). Always inspect the JSON body, not HTTP status.
- **JSON-first parsing**: Each wrapper calls `await res.json()`, then checks `!json.success` and throws `Error(json.error || ...)` (`api.ts:37-189`).
  - **Exception:** `verifyAdminPassword` only checks `if (!res.ok)` and returns `res.json()` (`api.ts:71-80`); the caller (`AdminDashboard.tsx:57-65`) checks `res.success`. It does not throw on a `{ success: false }` HTTP-200 body.
  - Other wrappers do not check `res.ok`; a non-JSON HTML error page will fail `res.json()` with a parse error.
- **`fetchWithTimeout`** (`api.ts:5-23`): wraps `fetch` with `AbortController`, default **`timeoutMs = 15000`** (15 seconds), and on abort throws Spanish message `"El servidor tardó demasiado en responder. Por favor, intenta de nuevo."`. No wrapper overrides the timeout.
- **CORS behavior**:
  - Requests are simple CORS requests: GET with no custom headers, and POST with a string body and **no manually set `Content-Type` header** (browser defaults to `text/plain;charset=UTF-8`). This avoids a CORS preflight; Apps Script reads `e.postData.contents` and parses JSON regardless of content type.
  - Apps Script `ContentService` responses automatically include permissive CORS headers and are served through a Google redirect (`script.googleusercontent.com`). The code never calls `setHeader`.
  - **Do not add manual `setHeader("Access-Control-Allow-Origin", "*")` on `TextOutput`**: `ContentService` already emits CORS headers, manual headers can produce duplicates or conflict with the redirect flow, and can break browser CORS checks. The current `google_apps_script.js` contains no `setHeader` calls — keep it that way.
- **Post body**: `doPost` runs `JSON.parse(e.postData.contents)` (`google_apps_script.js:150`). A malformed/missing body hits the outer `catch` and returns `{ success: false, error: ... }` with HTTP 200.
- **Auth guard**: after the `login` branch, `PROTECTED_ACTIONS = ['approve', 'reject', 'cancel', 'clear', 'reschedule', 'lock', 'unlock']` are checked with `isValidAdmin(payload.adminToken)` (`google_apps_script.js:164-167`). The token is the admin password itself, sent in the JSON body (not a header).

### Endpoint table

| Method / Action | Auth required | Request payload (`src/services/api.ts` wrapper) | Success response (HTTP 200) | Side effects |
|---|---|---|---|---|
| `GET` (doGet) | Public | Query `?mes=<TabName>` e.g. `Enero - 2026`; via `fetchMonthData(mes)` | `{ data: MonthDataRow[] }` — **no `success` field** (`google_apps_script.js:139`). Missing `mes` or missing sheet returns `{ data: [] }`; exceptions return `{ success: false, error }`. Row fields: `rowIndex, name, date, schedule, fee, note, status` | Reads sheet only |
| `POST` `login` | Public (consumes password) | `verifyAdminPassword(password)` → `{ action: "login", password }` | `{ success: true }` or `{ success: false, error: "Contraseña incorrecta" }` | Validates against `Admin Config` column B rows 2+; no sheet writes; no emails |
| `POST` `book` | Public | `submitBooking({ name, fee, row, mes, note, phone?, email?, date?, schedule? })` → `{ action: "book", ...payload }` | `{ success: true, message: "Booked", emailSent, emailError, receivedContact }` | Writes A=name, C=`""`, E=note, F=`"Tel: ... \| Correo: ..."` at `row`; resets background A:F. Sends requester email (if `email` contains `@`) with hardcoded `$60` text and rules; sends HTML email to managers from `Admin Config!C2:D2` (or fallback); email failures captured/silently ignored. Does **not** write B/D, does **not** check slot availability/occupancy, does **not** set fee |
| `POST` `approve` | `adminToken` | `approveBooking(row, mes, adminToken)` → `{ action: "approve", row, mes, adminToken }` (payload `fee` optional but not sent by frontend) | `{ success: true, message: "Approved" }` or missing row error | Sets background A:F `#fff2cc`; writes C = `payload.fee \|\| 60` (so frontend approvals use 60). Reads A/B/D/F; if F contains `Correo: <email>`, sends approval email to that address (errors swallowed) |
| `POST` `reject` | `adminToken` | `rejectBooking(row, mes, adminToken)` → `{ action: "reject", row, mes, adminToken }` | `{ success: true, message: "Rejected and slot cleared" }` | Clears A, C, E; writes F=`false`; resets background A:F. Row becomes `Available`. No email, no audit trail |
| `POST` `cancel` | `adminToken` | `cancelBooking(row, mes, adminToken)` → `{ action: "cancel", row, mes, adminToken }` | `{ success: true, message: "Booking cancelled and slot cleared" }` | Identical sheet effects to `reject` (clears A/C/E, F=`false`, background reset). No email |
| `POST` `clear` | `adminToken` | **No frontend wrapper**; backend alias of `cancel` | `{ success: true, message: "Booking cancelled and slot cleared" }` | Same as `cancel` |
| `POST` `reschedule` | `adminToken` | `rescheduleBooking(oldMes, oldRow, newMes, newRow, adminToken, applyPenalty?)` → `{ action: "reschedule", oldMes, oldRow, newMes, newRow, applyPenalty, adminToken }` | `{ success: true, message: "Rescheduled" }`; validation errors for missing fields / sheet not found | Reads old A/C/E/F; clears old A/C/E, F=`false`, background; parses old C fee, adds `$10` if `applyPenalty === true`, appends `Multa $10 (Reagendamiento tardío)` to note; writes new A/C/E/F (copies old contact/conciliado value); sets new row background `#fff2cc` if copied reconciled or fee non-zero, else clears. Does not check target occupied/maintenance, does not move B/D (assumes target slot row exists) |
| `POST` `lock` | `adminToken` | `lockDay(mes, date, adminToken, force?, schedule?, reason?)` → `{ action: "lock", mes, date, force: !!force, schedule, reason, adminToken }` | `{ success: true, message: "Day locked", rows: number[] }`; conflict `{ success: false, error: "Day has active bookings. Set force=true to cancel them.", conflicts: true }`; `"No slot rows found for this date"` | Matches rows by date (`YYYY-MM-DD`) and optional schedule; refuses if active non-maintenance bookings exist unless `force=true`; writes A=`MANTENIMIENTO`, C=`""`, E=reason (default `"Mantenimiento"`), F=`false`, `#fde68a` background for each matched row. No email |
| `POST` `unlock` | `adminToken` | `unlockDay(mes, date, adminToken, schedule?)` → `{ action: "unlock", mes, date, schedule, adminToken }` | `{ success: true, message: "Day unlocked", rows: number[] }`; validation/not-found errors | Matches rows by date/schedule; clears A/C/E, F=`false`, background. No check that the rows were locked; clears custom reason |
| `POST` any other | Public guard only applies to listed protected actions | `{ action: "..." }` | `{ success: false, error: "Unknown action" }` (after requiring `mes`/`oldMes` and an existing sheet) | None |

Request-shape notes:
- `book`, `approve`, `reject`, `cancel`, `lock`, `unlock` use `sheetName = payload.mes || payload.oldMes` (`google_apps_script.js:153`) and look up that tab before branching (`:169-173`). `reschedule` therefore also requires `oldMes` to exist.
- `book` writes only A/C/E/F; `date`/`schedule` in the payload are used only in email text. The frontend `fee` in `submitBooking` is ignored by the backend (it clears fee C).
- `lock`/`unlock` `schedule` is the exact sheet schedule string; frontend sends `undefined` when targeting both slots (`AdminCalendar.tsx:114,142`). `date` is formatted `YYYY-MM-DD` from the admin selection (`AdminCalendar.tsx:94-98`).
- `reschedule` client flow: `ReschedulePanel` fetches months, offers only rows with `status === 'Available' && date.trim() !== ''`, and lets admin tick the `+$10` penalty checkbox (`AdminBookings.tsx:79-100,159-180`). There is no date-based 7-day calculation in code.

---

## 6. Authentication & Security Model

### Login + `sessionStorage` flow
1. Admin navigates to `/admin`. `AppContent` reads `sessionStorage.getItem('adminToken')` into state on startup (`src/App.tsx:111`).
2. If empty, `AdminDashboard` renders a password form (`admin.loginTitle`, placeholder says "PIN"/"PIN" even though it is a password) and calls `verifyAdminPassword(password)`.
3. Backend `action: "login"` calls `isValidAdmin(password)` which scans `"Admin Config"` rows 2+, column B (`google_apps_script.js:155-160,65-82`).
4. On `{ success: true }`, frontend stores **the raw password** as `adminToken` via `onAuthed(password)` → `setAdminToken` + `sessionStorage.setItem('adminToken', token)` (`App.tsx:204-207`).
5. Every protected API call sends `adminToken` in the JSON body; backend re-validates it against the sheet on every request (`isValidAdmin(payload.adminToken)`).
6. Session persists for the browser tab/session (survives reload, cleared when the tab/session ends). **There is no logout/clear action anywhere**; the only way to drop it is clearing storage/closing the session. If the password is removed/changed in the sheet, existing `adminToken`s become invalid; admin actions then fail (errors are mostly swallowed and trigger refresh; see §9). Login UI is purely client-side gating; the server enforces auth on protected actions.

### Public vs. guarded endpoints
| Public | Guarded by `isValidAdmin` (`adminToken`) |
|---|---|
| `doGet` (read any month tab: names, dates, schedules, fees, notes, statuses) | `approve`, `reject`, `cancel`, `clear`, `reschedule`, `lock`, `unlock` |
| `login` (password check) | |
| `book` (creates/overwrites a row by `row` + `mes`) | |
| Unknown actions (not in protected list; fail with "Unknown action") | |

### Safeguards currently present
- Admin passwords are not embedded in the frontend bundle; validation happens server-side against the `"Admin Config"` sheet.
- Protected actions are re-validated server-side per request, not trusted from client state.
- Frontend input hygiene: phone is stripped to digits/space/`+`/`-`, max 15 chars, and validated with a regex; email validated with a basic regex; booking requires matching an existing row and accepting rules in UI (`ReservationForm.tsx:127-169`).
- Manager emails are extracted via regex from sheet text rather than hardcoded only.
- Email sending failures are caught so booking/approval does not fail if `MailApp` throws.
- `fetchWithTimeout` prevents indefinite spinner on network hang.
- `dateMatches`/`isMaintenanceName` are defensive against Date objects/localized strings.

### Gaps / risks (honest list)
- **No formula sanitization or server-side input validation.** `name`, `note`, and `contactInfo` are written directly via `Range.setValue` (`google_apps_script.js:182-193`). Strings beginning with formula characters (e.g. `=`) may be interpreted by Sheets; there is no escaping or `setNumberFormat`/leading-apostrophe guard. Frontend regexes are not mirrored server-side.
- **HTML/email injection**: user-controlled `name`, `note`, `schedule`, `dateStr` are concatenated unescaped into HTML email bodies (`google_apps_script.js:211-217,273-299`).
- **Hardcoded fallback admin credential**: if the `Admin Config` sheet is missing/renamed, `isValidAdmin` accepts a hardcoded fallback token literal (`google_apps_script.js:70`). Value is intentionally not reproduced here; remove/rotate it for production.
- **Hardcoded fallback manager emails**: if manager emails cannot be read from `Admin Config!C2:D2`, the backend sends notifications to hardcoded fallback addresses (`google_apps_script.js:270-272`); values redacted here.
- **Hardcoded fallback GAS URL** in `src/services/api.ts:2-3` (deployment URL, not an API key, but means changing deployments requires a frontend rebuild or updating that fallback).
- **Raw password as bearer token in `sessionStorage`**: exposed to any XSS; no expiry/rotation/logout; no rate limiting or lockout on `login`, so password guessing against the public endpoint is unthrottled. Passwords stored in plaintext in the sheet.
- **No CSRF/anti-spam controls**: `book` is public and unauthenticated; anyone with the GAS URL can spam bookings/emails or overwrite existing rows by guessing `row`/`mes`. GAS URL is visible in the frontend bundle.
- **No server-side authorization/scoping for `doGet`**: anyone can list all booking names, notes, and statuses for any month tab name.
- **No concurrency protection**: no `LockService`/transactions; two simultaneous `book` requests can overwrite or pass UI checks; `book` never verifies the target row is `Available`, `book` can overwrite `MANTENIMIENTO`/Approved rows.
- **Error leakage**: caught exceptions return `err.toString()` to the client; long/technical messages may expose internals.
- **No audit trail/soft delete**: reject/cancel clear data permanently (including stored contact in F); no record of who cancelled or why.
- **CORS is effectively open** (`*`) by GAS default; acceptable for a public form but not restricted to the Vercel origin.

---

## 7. Intentional Design Decisions & Trade-offs

The repo does not include an ADR or design doc; the following are inferred from the code and commit history (`git log --oneline -15` shows an incremental MVP history: adding admin auth, admin session persistence, Admin Config sheet, custom lock reasons, error surfacing/timeout). Treat rationale as "consistent with the current implementation", not a stated requirement.

1. **Google Sheets as a lightweight database**
   - Every month is a tab with pre-built rows (date + schedule). `rowIndex` is the primary key; there is no schema migration, ORM, or server process to maintain. Non-developers can inspect/edit data directly, and the Apps Script backend deploys without infrastructure.
   - Trade-offs visible in code: no transactions/locking, manual tab/row setup, column semantics by convention only, dual-use column F, whole-row reads (`getRange(2,1,lastRow-1,7)`) and many per-cell `getRange().setValue()` calls (slow-ish, not atomic), and status derived from cell contents rather than an explicit state machine.

2. **Hardcoded pricing, penalties, schedules, and rules**
   - Fee `$60`, late reschedule penalty `+$10`, cancellation/no-show `$10` / 7-day rule, slot values/hours, and booking rule lists all live in code/i18n (`App.tsx:112`, `AdminBookings.tsx:198`, `AdminCalendar.tsx:52`, `ReservationForm.tsx:104`, `google_apps_script.js:218,322,404-408`, `src/utils/schedule.ts`, `src/i18n.ts`, `DEFAULT_RULES` in `App.tsx:22-29`).
   - `AdminSettings.tsx` looks like a step toward configurability (fee, rules), but it is hidden from `ADMIN_NAV` and its state is not persisted to the backend/sheet; it resets on reload. The backend emails and approval fee also ignore frontend `fee` state.
   - Trade-off: simple and fast for an MVP; changing price/rules requires a code change + redeploy of two surfaces (GAS and frontend) and risks drift between duplicates (e.g., fee 60 appears in many files, rule lists duplicated in `DEFAULT_RULES` and `i18n.ts`).

3. **Admin configuration consolidated into one `"Admin Config"` tab**
   - Historical commits mention earlier `"Admins"` and `"Contacto Admin"` sheets (`04d56a5`, `7e30dc9`); commit `b630959` reads admin password and manager emails from `"Admin Config"`. Now `isValidAdmin` reads credentials from column B rows 2+ and manager notifications read emails from `C2:D2` of the same tab.
   - Trade-off: one place to edit users/emails without redeploying, but two incoherent layouts share one tab (column B vertical list vs. C2:D2 two-cell row), stale comments still reference `"Admins"`, and fallback credentials/emails remain in code for resilience. The exact layout must be verified manually.

4. **Fail-fast request timeout (15 s)**
   - Commit `fc15293` ("surface backend errors and add request timeout to prevent infinite spinner") added `fetchWithTimeout` with `AbortController` and default 15,000 ms (`api.ts:5-23`).
   - Trade-off: protects UX from hangs, but Apps Script cold starts + `MailApp.sendEmail` can exceed 15 s; aborting the client does not cancel the server execution, so a timeout can show an error while the booking/email still completes, and retrying may duplicate actions. Timeout error text is Spanish-only.

5. **Raw password reused as session token (`sessionStorage`)**
   - Commit `dedd5ad` persisted admin session and sent `adminToken` on protected actions. No JWT/session table exists; reusing the password avoids token storage/signing on Sheets and lets the team manage admins by editing a sheet, at the cost of plaintext token in browser storage, no revocation per session, and no logout.

6. **Reject = clear slot**
   - Commit `8bd62a2` ("reject clears slot, remove rejected status UI") intentionally removed a `Rejected` state so rejected slots immediately become bookable again. Trade-off: no history/audit of rejected requests; residual `'Rejected'` type in `api.ts:34` is dead.

7. **Review/approval workflow by email + sheet**
   - Bookings mark rows Pending (name present, no fee), approval writes fee C (which also flips derived status to Approved). Emails notify managers and users instead of an in-app notification system. Trade-off: status is implicit in cell values; manager link is hardcoded to a production Vercel URL.

---

## 8. Local Development & Deployment Workflow

### Prerequisites
- Node.js + npm (repo has `package-lock.json`; use `npm ci`/`npm install`). Versions in `package.json` are modern (React 19, Vite 8, TypeScript ~6.0.2, Tailwind 4, oxlint).
- A Google account with edit access to the target spreadsheet and Apps Script project (for backend changes).
- Vercel access for frontend deploys (for production changes).
- No tests exist; no test runner dependency is present.

### Environment variables
- Only variable name in the local `.env` (gitignored): **`VITE_GAS_URL`**.
- Value should be the deployed Apps Script Web App `/exec` URL (`https://script.google.com/macros/s/<DEPLOYMENT_ID>/exec`). Not a secret, but do not commit `.env`.
- If unset, `api.ts:1-3` falls back to a hardcoded `/exec` URL so local dev still calls production/whatever deployment is compiled in. There is no `.env.example`.

### Exact npm scripts (`package.json`)
| Command | What it runs | Notes |
|---|---|---|
| `npm run dev` | `vite` | Local dev server with HMR |
| `npm run build` | `tsc -b && vite build` | TypeScript project build then Vite production build to `dist/`. This is the only typecheck-like script |
| `npm run lint` | `oxlint` | Uses `.oxlintrc.json` (React + TS + oxc plugins). Currently passes with warnings (see §9) |
| `npm run preview` | `vite preview` | Serves the built `dist/` locally |

There is no separate `typecheck` script; run `npx tsc -b` (verified passing in the current repo) or `npm run build`.

### Frontend deployment (Vercel)
- Vercel builds the Vite app (`npm run build`, output `dist`) and serves it with `vercel.json` rewriting all paths to `/index.html` so `/booking` and `/admin` deep links work.
- Because `VITE_GAS_URL` is a build-time Vite env var, it must be set in Vercel Project Settings (or rely on the hardcoded fallback in `api.ts`) before building. **VERIFY MANUALLY** the Vercel project's framework preset/root/output settings and env vars; they are not fully described in the repo beyond `vercel.json`.
- Branch in this repo: `main` (origin/main). Pushing to GitHub triggers whatever Vercel Git integration is configured externally; not configured in repo.

### Backend deployment (Google Apps Script) — MANUAL
**Pushing to GitHub does NOT update the Apps Script backend.** There is no `clasp`/`appsscript.json`/CI in the repo. To deploy backend changes:
1. Open the Google Apps Script project bound to the spreadsheet (verify which project/script is live — **VERIFY MANUALLY**).
2. Replace the script contents with the updated `google_apps_script.js` (e.g., paste entire file).
3. Save, then **Deploy → Manage deployments → New deployment** (or edit an existing deployment and choose a new version). A normal "Save"/new version without updating the active deployment may not change the `/exec` URL behavior.
4. Deployment settings to verify manually: type **Web app**, execute as **Me** (the owner, needed to access the bound spreadsheet and send mail), access **Anyone** (public booking must work without Google login), and authorized scopes for `SpreadsheetApp` + `MailApp`. Re-authorize after changes if prompted.
5. If the deployment URL changes, update `VITE_GAS_URL` (Vercel env + local `.env`) **and/or** the hardcoded fallback at `src/services/api.ts:2-3`, then rebuild/redeploy the frontend.
6. Verify the new `/exec` deployment manually with a GET `?mes=...` and a test `login` POST. Remember the committed code's `doGet`/`fetchMonthData` mismatch (§9) must be resolved/verified first.

### Google Sheet / spreadsheet prerequisite (manual)
The repo does not create tabs or rows. Verify manually:
- Monthly tabs exist with exact Spanish names `"<Mes> - <YYYY>"` matching `App.tsx`/`AdminBookings.tsx`.
- Row 1 headers and rows 2+ contain one row per date + schedule slot; B dates parse correctly; D schedule strings match `src/utils/schedule.ts` values; F column layout matches the actual code's dual expectations or is fixed.
- `"Admin Config"` tab has admin passwords in column B rows 2+ (row 1 header) and manager emails in C2 and/or D2.
- Timezone/date formatting of the spreadsheet is consistent with the app's local date parsing (`new Date(...)`) to avoid off-by-one-day issues.

---

## 9. Known Issues, Technical Debt & Gotchas

### High-impact bugs / mismatches
1. **`doGet` vs `fetchMonthData` success mismatch (critical)**
   - `google_apps_script.js:139` returns `{ data: results }` (no `success: true`).
   - `src/services/api.ts:40` does `if (!json.success) throw new Error(json.error || 'Failed to fetch month data')`.
   - Result: every non-error month fetch is rejected and the UI shows the error banner with empty data. Fix either side (add `success: true` to `doGet`, or relax `fetchMonthData` check), then align error handling and redeploy both sides as needed. Verify production Apps Script actually matches the repo.
2. **Column F dual semantics (contact vs. reconciled flag)**
   - `book` writes contact string to F (`google_apps_script.js:193`); `doGet` treats F as `conciliado` boolean (`:114-115`); `approve` parses contact email from F (`:329-335`); `reject`/`cancel`/unlock set F to `false` and destroy contact (`:364,373,481`); `reschedule` copies old F to new F (`:395,413`). Status derivation and email extraction depend on whichever format is actually in the cell; reject/cancel erase contact data. Needs a disjoint column layout or explicit schema.
3. **`MonthDataRow.email`/`phone` never populated**
   - `doGet` response lacks `email`/`phone` (`google_apps_script.js:129-137`), yet `AdminBookings.tsx:453-455` and `AdminCalendar.tsx:379-381` display `row.email`, and `AdminUsers.tsx:33,34-40` groups clients by email. All email grouping/display is currently dead unless the backend starts returning parsed contact fields.
4. **`doGet` reads column G but discards it** (`getRange(..., 7)` at `:100`, `row[6]` never used); likely leftover or intended field.

### Logic / error-handling gaps
5. **Optimistic mutation race / silent failures**: `AdminBookings` and `AdminCalendar` optimistically remove/update rows, then catch all API errors and only call `onRefresh()`. If the server action failed and the refresh also fails (or is slow), the user sees wrong state or no explanation. `res.success === false` branches in `AdminBookings.tsx:250` and `AdminCalendar.tsx:117-120,144-147` are unreachable because the API wrappers throw on `!json.success`; server `conflicts: true` handling in `AdminCalendar` is therefore dead (conflict flow works only because the UI pre-detects `conflictingRows`).
6. **Reschedule validation gaps**: backend does not verify the target row is `Available`/not maintenance, does not verify old row occupied, does not check new date/schedule, and does not move email/contact properly (F collision). Frontend offers +$10 checkbox unconditionally (no 7-day calculation). `applyPenalty` with an old fee of `""` yields `finalFee = 10` (base 0 + 10). `rescheduleBooking` optimistic removal calls `onRefresh()` for the current month only; if moving to another month, the new month isn't refetched in cache.
7. **Booking overwrite/concurrency**: `book` never checks row status (`Available` vs `Pending`/`Approved`/`Maintenance`) or sheet membership; two tabs can double-book the same slot; a malicious/buggy client can overwrite any row by index. No `LockService`.
8. **Unlock is destructive/unguarded**: `unlock` clears matched rows regardless of whether they are `MANTENIMIENTO` (if called directly with a `mes`/`date`/`schedule`, it can wipe real bookings). UI only offers unlock when `targetRows.every(status === 'Maintenance')`, but the backend does not enforce that. Also `unlock` requires matching rows to exist, so an empty/misformatted date returns "No slot rows found".
9. **Lock/schedule/date fragility**: lock matching depends on exact normalized? Actually schedule match is exact trimmed string equality against D (`google_apps_script.js:444-447`), and dates via `dateMatches`; sheet schedule strings must exactly match values sent by admin UI (which come from sheet rows, so target `both` works; but slot-specific lock uses those strings). Date parsing fallbacks are heuristic; wrong sheet date format can cause lock to find no rows.
10. **DoGet missing sheet/missing `mes` returns `{ data: [] }`** (`google_apps_script.js:91,95`), indistinguishable from an empty month; combined with bug #1, frontend cannot distinguish.

### Cache/state issues
11. **Cache desync**: optimistic `onMonthDataChange` updates `monthData` state but not `cache` (`App.tsx:136,164` are the only cache writes). After a failed/partial action, navigating to a cached month and back may display stale pre-mutation data until `refreshData` succeeds. Cached months never expire/revalidate; multiple admins/users do not see each other's changes without reload/refresh.
12. **`refreshData` has no stale-request guard** (unlike the initial fetch `useEffect` with `isMounted` at `App.tsx:145-178`). If the month changes while a refresh request is in flight, the older response still calls `setMonthData(data)` unconditionally and writes its cache entry under the old month key (`App.tsx:130-143`), so old-month rows can temporarily appear in the new month's view. The booking/admin screens share one `viewDate` and cache.
13. **StrictMode double fetch in dev**: `main.tsx` wraps in `StrictMode`; effects run twice in development, causing duplicate GETs (not in prod).
14. **Admin login UI catches all errors with "PIN incorrecto"** (`AdminDashboard.tsx:66-67`), hiding timeout/network errors; and the backend error text is Spanish even in English UI.

### UI / i18n / dead code
15. **`AdminSettings.tsx` unreachable** (see §3). If re-enabled, fee/rules state still does not persist anywhere (no API action) and won't affect backend logic or emails.
16. **No logout / session clear**; `adminToken` remains in `sessionStorage` until tab session ends. Stale token yields failed actions with mostly swallowed errors.
17. **Hardcoded English/Spanish text despite i18n**: `"Admin Dashboard"` (`AdminDashboard.tsx:153`), `"Optional reason"` (`AdminCalendar.tsx:304`), alerts (`AdminBookings.tsx:251`, `AdminCalendar.tsx:122,145`), backend responses and all emails are Spanish. Default language is `'en'` (`App.tsx:109`) even though most app/domain copy/emails are Spanish. `Header.tsx:118` builds a subtitle with `title`/`subtitle` passed from `t.header`, so it changes per route.
18. **Hardcoded production link in GAS email**: `https://booking-calendar-freelance.vercel.app/admin` (`google_apps_script.js:298`); must be updated if the Vercel domain changes (**VERIFY MANUALLY** it matches the real deployment).
19. **`AdminDashboard` KPI/Users math ignores actual row fees**: projected revenue = `(approved+pending) * fee` (`AdminDashboard.tsx:112-114`); `AdminUsers` sums `fee` for each approved row (`AdminUsers.tsx:43-46`), ignoring `row.fee` (including reschedule penalties or per-row fees). `AdminUsers` `totalBookings` counts all rows including maintenance/available (`monthData.length`, line 55) and does not filter by current month semantics beyond `monthData` passed in.
20. **Fee duplication/drift**: default 60 in `App.tsx:112`, `AdminBookings.tsx:198`, `AdminCalendar.tsx:52`, `ReservationForm.tsx:104`, `google_apps_script.js:322`; booking email hardcodes `$60.00` (`:218`); i18n copy hardcodes `$60` and `$10`. Changing the price requires updates across many files; the email still says $60.
21. **ReservationForm quirks**: `matchedRow` finder uses only `extractDay(row.date) === selectedDate`, not month/year, but `monthData` is for the viewed month; if date strings lack month parsing or wrong month loaded, mismatch. Phone/email are required by `canSubmit`, though `submitBooking` types them optional. `onScheduleChange` effect clears schedule when occupied. `isSlotOccupied`/`isSlotMaintenance` normalize schedule but not month.
22. **Booking requires sheet rows already existing for the exact weekend date/slots**; calendar displays statuses only for days present in `monthData`; weekends with no rows appear selectable (no status) but form can't match a row and submit stays disabled.
23. **Rejected status leftover** in `api.ts:34`/i18n has no UI removal issue beyond dead type.
24. **`date.ts` helpers are inconsistent**: `cleanDate` unused; `extractDay`/`formatDisplayDate` handle `D/M/YYYY` and JS date strings differently; `formatDisplayDate` in `AdminBookings` differs from `ReservationForm.formatDisplayDate` (locale-based).
25. **`README.md` is the Vite template**, misleading for onboarding.
26. **No tests, no CI, no `typecheck` script, no schema validation, no error boundary, no loading timeout on email verification beyond 15s**.
27. **TypeScript config lacks `"strict": true`** in both `tsconfig.app.json` and `tsconfig.node.json`; `noUnusedLocals`/`noUnusedParameters` are enabled. `npx tsc -b` currently passes cleanly.
28. **Lint output (current, warnings only; `npm run lint` exits successfully)**:
    - `src/utils/date.ts:7,30,48` — unused catch parameter `e`.
    - `google_apps_script.js:78,265,308,352` — unused catch params (`e`/`err`).
    - `google_apps_script.js:88,148` — oxlint flags `doGet`/`doPost` as unused (Apps Script entry points invoked by runtime, not by code; ignore/false positive for this file).
    - `src/components/Calendar.tsx:71` — `useMemo` depends on `safeMonthData` recreated each render.
    - `src/components/LandingPage.tsx:37` — effect calls `setState` with no dependency array (`Collapse` size measurement).
    - `src/components/AdminBookings.tsx:81` — synchronous `setState` in effect.
    - `src/components/ReservationForm.tsx:221` — synchronous `setState` in effect.
    - `src/components/ReservationForm.tsx:155,218` — `useMemo`/`useEffect` deps on `safeData` recreated each render.

### Deployment gotchas
29. **GitHub push ≠ backend deploy**: `google_apps_script.js` is a manual copy into Apps Script; frontend and backend can drift (as seen with the `doGet` mismatch). Keep both in sync and record deployment IDs/URLs.
30. **No CORS preflight handling**: if a future change sets `Content-Type: application/json` or custom headers on `fetch`, GAS Web Apps cannot answer `OPTIONS` preflight and requests will fail in the browser. Keep requests "simple" (string body, no custom headers). Do not add `setHeader` to `ContentService` output.
31. **Timeout vs server completion**: 15 s client abort does not stop GAS execution; after a timeout, refresh data before retrying a mutation to avoid duplicates/overwrites.
32. **Mail quotas/permissions**: `MailApp` requires authorization and has daily quotas; errors are swallowed on the manager/approve emails and only reported as fields for the requester email in `book` (`emailSent`/`emailError` are not surfaced by `submitBooking`'s TypeScript return type/UI). **VERIFY MANUALLY** the sending account's `MailApp` authorization/quotas and that manager emails in `Admin Config` are correct.
33. **Hardcoded GAS URL fallback**: if `VITE_GAS_URL` isn't set at build time, production silently targets the fallback deployment URL in `api.ts:2-3`; confirm it points to the intended deployment.

---

## 10. Quick-Start Checklist for Making Your First Change

### Setup
1. `npm install` (or `npm ci`), then create/verify `.env` with `VITE_GAS_URL=<your Apps Script /exec URL>` (do not commit it).
2. `npm run lint`, `npx tsc -b`, `npm run build` to confirm baseline. Expect the lint warnings listed in §9 and note the `doGet`/`fetchMonthData` mismatch before assuming the app loads data.
3. Open the real spreadsheet and Apps Script project; verify tab names, columns A–G, `"Admin Config"` B/C/D layout, deployment URL, and "Anyone" access (**VERIFY MANUALLY**). Make a copy of the spreadsheet for safe testing.

### Adding a UI change
1. Find the component under `src/components/`; text lives in `src/i18n.ts` (add to both `es` and `en`; remember the `typeof es` typing forces the `en` shape to match).
2. Routes and shared month state live in `src/App.tsx`; admin navigation is in `Header.tsx` (`ADMIN_NAV`). If adding an admin section, add it to `AdminSection` and `ADMIN_NAV` (and reconsider the currently unreachable `AdminSettings` branch).
3. Keep optimistic-update patterns in mind: if adding a mutation UI, update state only after accounting for thrown API errors, or rely on `onRefresh` and show errors instead of swallowing them.
4. Check both languages and mobile drawer; verify date/schedule matching uses `src/utils/schedule.ts` values (`"9 am a 6 pm"`, `"7 pm a 3 am"`).

### Changing an API action
1. Add/modify wrapper in `src/services/api.ts` using `fetchWithTimeout`, parse JSON, check `json.success` (and align `verifyAdminPassword` style if touching login).
2. Modify `doPost` in `google_apps_script.js`: add action before the final unknown-action fallback; add to `PROTECTED_ACTIONS` (`:164`) if admin-only; remember it runs after the `sheetName`/sheet lookup for non-login actions and must return `jsonResponse(e, ...)` (HTTP 200 even on logical errors).
3. Update the contract table in this guide mentally (or in this doc) and test in a copy sheet. Use `MailApp` try/catch patterns if emailing.
4. **Deploy manually**: paste updated `google_apps_script.js` into Apps Script → Deploy → new deployment/version → verify `/exec`. Update `VITE_GAS_URL`/Vercel env and the fallback URL in `api.ts` if the deployment URL changes. Pushing to GitHub will not update the backend.

### Changing Sheet logic
1. First fix/agree on the F-column schema (contact vs. reconciled) and decide whether `email`/`phone` should be returned by `doGet`; check every consumer (`doGet`, `book`, `approve`, `reject`, `cancel`, `reschedule`, `lock`, `unlock`, `AdminBookings`, `AdminCalendar`, `AdminUsers`).
2. Ensure any new columns are included in `getRange(2, 1, lastRow - 1, N)` and indexed consistently (0-based array vs. 1-based `getRange(row, col)`), and update both read and write paths (including clear/reset paths).
3. Test on a copy spreadsheet with edge cases: empty rows, `MANTENIMIENTO` with custom reason, pending/approved rows, missing `Admin Config`, reschedule across months with/without penalty, lock conflicts and `force`.
4. Deploy the script manually and smoke-test `GET ?mes=...` plus each changed `doPost` action with a scratch admin token; confirm the frontend's error/success handling matches (remember HTTP 200 + `{ success: false }` and the existing `doGet` missing `success` field).

### Before handing off
- Run `npm run lint`, `npx tsc -b` / `npm run build`, and verify no new warnings/errors.
- Confirm both frontend deployment (Vercel) and backend deployment (Apps Script) correspond to the same commit/code state; record any production-only differences (especially if production `doGet` returns a field the repo does not).
- Remove/replace hardcoded fallback credentials/emails/URLs in production when possible, and avoid logging user PII/contact details in new code.
