---
name: ameyo-dash
description: How the Ameyo Agent Performance Dashboard (this repo) is built and how to change it. Use for any work in this repo, such as updating team lead or agent type mappings, changing the Google Sheet sources, adding or changing table columns, summary cards, charts, trends, modals or exports, fixing the nightly snapshot, adding history days, or debugging wrong numbers.
---

# Ameyo Agent Performance Dashboard

This is a static, build-free web dashboard for Ambak's call-centre agents, who use the Ameyo dialer. It reads two Google Sheets that are published as CSV: a **productivity** report and a **break/session** report. It shows per-agent staffed, ready, talk, idle and break time, filtered by campaign, team lead, agent type and employee. A Vercel serverless function saves an end-of-day snapshot of both sheets into `history/` each night. The Past data and Trends views read those snapshots.

- **Hosting:** Vercel. Pushing to `main` on `github.com/Dhruv-Pahwa/Ameyo_Dash` deploys it. Nothing gets built: the files are served as they are.
- **Stack:** plain HTML, CSS and JS with global functions and no modules or bundler. Chart.js 4.4.1 loads from a CDN. The only server code is `api/snapshot.js`, which runs on Node in Vercel.
- **Tooling on the owner's machine:** Windows, Git Bash and PowerShell, with Python. **Node is not installed**, so you can't run JS locally to test it. Check changes by reading the diff, by using Python on the data, or by opening `index.html` in a browser. `history/` only loads over http, not `file://`, so serve the folder locally with `python -m http.server`.

## File map

| File | What it holds | Change it when… |
|---|---|---|
| `index.html` | All the markup: header, source bar (Live / Past / Trends / Upload), upload modal, filters bar, export bar, summary cards, Table/Charts tabs, chart canvases, trends section, main `#dataTable` with its hard-coded `<thead>`, break section, and the modals (break timeline, agent trend, talk, staffed). Scripts load at the bottom in this order: `teamleads.js`, Chart.js CDN, `app.js`, `charts.js`, `trends.js`. | You add a column, card, button, modal or chart canvas. |
| `style.css` | All styles. Colours are CSS variables in `:root`. Dark theme overrides start around line 1000 under `[data-theme="dark"]`, and dark mode uses true black. The theme toggle saves to `localStorage.theme`. | Any visual change. Add a `[data-theme="dark"]` rule for every new coloured element. |
| `teamleads.js` | `TEAM_LEAD_RAW` maps an agent's email to their team lead's email, one tab-separated pair per line, and becomes `TEAM_LEAD_BY_USER`. `teamLeadName(email)` turns `ajay.kumar1@ambak.com` into "Ajay Kumar" by removing the digits. `AGENT_TYPE_RAW` maps an agent's email to `Direct` or `DDA`, becomes `AGENT_TYPE_BY_USER`, and is read by `agentTypeFor()`. | **Most common task:** reorgs, new joiners, leavers and Direct/DDA changes. |
| `app.js` | Core app: sheet URLs, `state`, loading and the 5-minute auto-refresh, CSV parsing, break summarising, merging rows per agent, filters, summary cards, main table, break table, modals, uploads and CSV/Excel export. | Data logic, table, filters, exports, modals or uploads. |
| `charts.js` | Table/Charts tab switch (`applyMainTab`), `CHART_COLORS`, `readySecs()` (staffed minus break), and `renderCharts()`. That draws the top and bottom 10 for ready, break and talk, plus break reasons, auto on/off, a histogram and per-lead charts. | Charts on the Live or Past view. |
| `trends.js` | Loads `history/index.json` and all saved days (`history/<date>.csv` and `history/<date>-breaks.csv`) in bounded batches (`HISTORY_CONCURRENCY`). Handles the Past data picker (`setHistoryDate`, `histDay`), Trends (`TREND_METRICS`, `dayStats`, range presets, trend charts, daily table, per-agent sparklines) and the agent trend modal. | Trends, Past data or history loading. |
| `api/snapshot.js` | Vercel function `/api/snapshot`. It is protected by `SNAPSHOT_SECRET` (`?key=` or `Authorization: Bearer`). It downloads both sheets and picks the most common date in the break sheet's `Ready Start Time` (in IST). Through the GitHub API, with `GITHUB_TOKEN`, it commits `history/<date>.csv`, `history/<date>-breaks.csv` and an updated `history/index.json` as one commit named `Snapshot <date>`. It skips days earlier than `FIRST_DAY` (2026-11-06) and skips the save if nothing changed. | Snapshot logic, sheet URLs, history format. |
| `vercel.json` | Only sets `maxDuration: 30` for the snapshot function. **There is no cron in this repo.** The nightly 11 PM IST trigger is set up outside it, probably an external cron service calling the URL with the key. | Function config. |
| `history/` | `index.json` (`{"dates":[…]}`, sorted) plus a pair of CSVs per day, each 0.1–3 MB. The snapshot function writes these. | Normally never edit by hand. To add a missing day, add both CSVs **and** the date to `index.json`. |
| `favicon.svg` | Headset icon, which the header logo also uses. | Branding. |
| `data.js`, `build_data.py`, `build_data.ps1` | **Old and unused.** `index.html` no longer loads `data.js` (October bundled sample data). | Ignore them. Delete only if the user asks. |

## Data model and flow

### Sources (keep them in sync in two places)
The sheet export URLs are set in **both** `app.js` (lines 1–2: `SHEET_CSV_URL`, `BREAK_SHEET_URL`) **and** `api/snapshot.js` (`PROD_URL`, `BREAK_URL`). If the user gives you new sheets, update all four and turn a share link into `https://docs.google.com/spreadsheets/d/<ID>/export?format=csv`. The sheets have to be shared as "anyone with the link".

### Productivity sheet (Ameyo "Agent Productivity" report)
This has one row per agent per campaign. Its columns include `Process Name, Campaign Name, User Name, User ID, Total Staffed Duration, Total Ready Duration, Total Break Duration, Total Idle Time, Total Service Time, Total Talk Time in Interval, Total ACW Duration in Interval, Auto Call-On Duration, Auto Call-Off Duration, Manual Calls Talk Time, Total Ring Time, Total Preview Time, Total Customer Hold Duration, …`. Durations are `HH:MM:SS`. Rows with `Process Name == "Campaign Summary"` or an empty `User Name` are dropped in `extractAgentRows`.

### Break/session sheet (Ameyo "Session/Break" report)
This has one row per ready segment × break × auto-call window. Its columns are `User ID, Username, Session ID, Login Time, Logout Time, Campaign Name, Ready Start Time, Ready End Time, Break End Time, Break Reason, Ready Duration, Break Duration, Auto Call-On Start/End Time, Auto Call-Off End Time, Auto Call-On/Off Duration`. Timestamps are **`D/M/YYYY HH:MM:SS`**, day first, and are parsed by `parseSheetTime`, which works in UTC. Rows repeat, so `summarizeBreaks` removes duplicates by ready segment and keeps the longest break for each segment. It builds per-agent `{user, userId, lead, type, total, reasons{reason:{secs,count}}, breaks[], timeline[]}` plus totals per reason.

If the productivity input only has a `Username` column and no `User Name` column, `extractAgentRows` treats it as a session report and works out productivity rows with `summarizeSessionRows`. In that case talk time is zero.

### Key identifiers
- Agents are joined across both sheets and the mappings by **lower-cased email (`User ID`)**, not by display name. Mapping lookups use `.trim().toLowerCase()`, so case in `teamleads.js` does not matter.
- `mergeAndRender` adds `_tl` (lead email), `_type` (Direct/DDA/'') and `_date` to every row.
- `mergeByAgent` combines one agent's campaign rows into one row. **Talk-type fields are added up** across campaigns. **Session fields** (staffed, ready, auto on/off, break) **use the maximum**, because Ameyo repeats them on every campaign row. Derived fields:
  - `Talk Time in Auto Dial` = total talk − manual talk
  - `Total Idle Time` = ready − service time
  - `readySecs` in charts and trends = staffed − break

### Views (`state.view`)
- `live`: current sheets, re-fetched every 5 minutes (`SHEET_REFRESH_MS`). When `state.histDate` is set, the same view shows a saved history day ("Past data").
- `trends`: aggregates across saved days (`trends.js`).
- `upload`: CSVs the user drag-drops or picks. Files are grouped into days by the date in the file name (`fileDateLabel`). A file counts as a break file if its header contains `Break Reason`.
- `breakData()` returns the break summary for whichever view is active. `backfillMissingBreakAgents` adds stand-in "Unspecified" break agents for people who have break time in the productivity sheet but no session rows.

### Filters
These are campaign multiselect, team lead multiselect (`state.leads.main` / `.break`), agent type select (`''`, `Direct`, `DDA`, `none`), the employee tag input (`state.selectedEmployees`), and the date multiselect. Date filtering only applies to bundled multi-date data, so in practice it's mostly hidden. `applyFilters()` → `mergeByAgent` → `renderSummary` + `renderTable` + `applyMainTab`.

## Common tasks — where and how

### 1. Update team leads or agent types (most frequent)
The user usually pastes a two-column list (`agent@ambak.com<TAB>lead@ambak.com`), often the whole roster.
1. **Full roster pasted:** replace everything between ``const TEAM_LEAD_RAW = ` `` and the closing `` `; `` with the paste. Keep the file's existing line endings. Don't edit by hand: write the paste to a scratch file and splice it in with a short Python script.
2. **Before writing**, compare the old and new mappings by building dicts keyed on the lower-cased agent email in Python. Report what moved (old lead → new lead), what was added and what was removed. Point out risky cases, for example an agent removed from `TEAM_LEAD_RAW` who is still in `AGENT_TYPE_RAW`, because they will show "—" as their lead.
3. **A few changes:** edit only those lines. Later duplicate lines override earlier ones, but don't add duplicates on purpose.
4. Agent type changes go in `AGENT_TYPE_RAW`, with values `Direct` or `DDA` exactly. CSS badges `.type-direct` and `.type-dda` depend on the lower-cased value, so a new type needs new CSS in light and dark themes.
5. Team lead names come from the email automatically. If two leads would get the same name, the dropdown adds their email to tell them apart.
6. Commit message style: `Update team lead mapping: <summary>`, or `Reorg: move X pod to Y` with a body listing who moved.

### 2. Point at new Google Sheets
Update the URLs in `app.js` and `api/snapshot.js`, as described above. If the new sheet's columns differ, check `extractAgentRows`, `summarizeBreaks` and `dataDay()` in the snapshot. `dataDay` needs a `Ready Start Time` column.

### 3. Add or change a column in the main table
You need to touch **every one** of these, or the columns fall out of line:
- `index.html`: add a `<th class="th-sortable" onclick="sortTable(N)">` in `#dataTable thead`, before `#dateColumnHeader`.
- `app.js` `renderTable()`: add the `<td>` in the same position.
- `app.js` `sortTable()`: `colMap` indexes, plus the `isTime` range (`colIdx >= 3 && colIdx <= 11`). Moving columns changes the index numbers.
- `app.js` `mergeByAgent`: add the field to `TALK` (summed) or `SESSION` (max) if it comes from the sheet, or work it out at the end.
- Exports: `exportColumnGroups`, `exportRowValues`, the row array in `exportCSV`, and the `<td>` list in `exportExcel`. All four must match.
- `style.css`: the frozen Agent Name column depends on its position, `td:nth-child(3)` in `#dataTable` and `nth-child(2)` in `#breakSection` (around lines 636–642 and 1065–1083). If you add a column **before** Agent Name, update those selectors.

### 4. Summary cards
The markup is in `index.html` `#summaryCards`, with ids like `cardX` (average) and `cardSumX` (total). Fill them in `renderSummary()` with `avgTime(field)` or `sumTime(field)`, and add the id to the zero-reset list at the top of that function.

### 5. Charts
- **Live/Past charts:** add a `<canvas id="chX">` inside a `.chart-box` in `index.html` `#chartsSection`, then draw it in `charts.js` `renderCharts()` with `drawChart(id, config)`, which destroys and re-creates the chart. Use `agentBar` for top-N agent bars. Take colours from `CHART_COLORS` and text and grid colours from `themeColors()`, so dark mode works.
- **Trends:** add a metric to `TREND_METRICS` (`label, kind: 'dur'|'pct', goodUp, color, agent: row => value, day: stats => value`) and add the matching field in `dayStats()`. Per-agent sparklines use `AGENT_TREND_METRICS`.

### 6. Modals
The break timeline is `openBreakAgent`, talk by campaign is `openTalkDetail`, the staffed breakdown is `openStaffedDetail`, and the agent trend is `openAgentTrend`. Each has fixed markup in `index.html` (`.modal-backdrop` + `.open` class). Escape closes the first three (keydown handler in `app.js`), so add any new modal's close function there too.

### 7. History / snapshot problems
- A missing day in Past data or Trends usually means the snapshot didn't run, the sheet held a different date, or the date isn't in `history/index.json`. Fix it by adding the date to `index.json`, plus the CSVs if they're missing. Keep `index.json` on one line with the dates sorted.
- The snapshot needs the Vercel env vars `SNAPSHOT_SECRET` and `GITHUB_TOKEN`, with optional `GITHUB_REPO` and `GITHUB_BRANCH`. You can't see or change these from the repo, so ask the user.
- Snapshot commits land on `main` remotely each night. **Always `git pull` before you commit**, or your push will be rejected.

### 8. Wrong numbers
Check in this order:
1. Is the agent's email in the mappings, compared in lower case?
2. Did `mergeByAgent` add up a field that should have taken the maximum, or the other way round?
3. Was the break sheet's day-first date read as month-first?
4. Did duplicate session rows inflate a total? See `seenBreaks` and the segment keys.
5. Do the CSV values contain commas? `parseCSV` is a naive split on commas and skips short rows, so quoted commas break it.

Use Python on a `history/` CSV to reproduce the problem.

## Conventions
- **No code comments.** A past commit stripped them all, so don't add any.
- Code style is 2-space indent, single quotes, global functions and `document.getElementById`, with no frameworks. Escape user-visible strings with `escapeHTML()`. Durations go through `timeToSeconds` / `durToSec` and `secToDur` / `secondsToTime`.
- UI text: short and sentence case. Card labels are UPPERCASE.
- Every visual change needs a dark-theme check.
- Commits: imperative, specific subject lines, such as "Add staffed duration breakdown modal; fix Idle Time merge bug". Commit straight to `main` and push only when the user asks, since a push deploys to production through Vercel.
- `Snapshot YYYY-MM-DD` commits are automated. Don't write commits with that name by hand.
- Agents and leads are real employees. Don't paste roster data or emails into outside services.

## Quick sanity checklist before you finish
- [ ] `git pull` done and the diff contains only what you meant to change.
- [ ] If you changed columns: the header, row, sort map and all four export spots line up.
- [ ] If you changed sheets: the URLs in `app.js` and `api/snapshot.js` match.
- [ ] If you changed mappings: you reported the old → new comparison to the user.
- [ ] New styling has a dark-theme rule.
- [ ] Tell the user what you couldn't verify. Node isn't available, so the JS hasn't been run unless you served the page and checked it in a browser.
