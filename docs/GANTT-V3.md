# Gantt V3 (customer status book)

`gantt.html` is Gantt V3: one **book per customer**, holding that customer's projects. A project is either a
**Timeline** (task table + timeline, dashboard) or **Status only** (needed from the customer, done, next, stage gates).
The book is saved to the same Google Sheet as the NPD Tracker (the "Gantt" tab) and a copy stays in the browser.
Mockup and review: the "NPD Gantt V3 Rework" artifact.

## Saving (Sheet + this browser)
Editing a plan saves it to the tracker's spreadsheet, tab **Gantt**, through the same Apps Script bridge the
tracker already uses (`ganttRead` / `ganttWrite`). There is no second spreadsheet. The header rests on
"Saved to the Sheet". The customer Excel file (⋯ → Customer file) still exports and imports the whole book,
and that Open button still accepts a single-plan JSON file. `ganttSavePlanFile` still downloads the open plan.

What a row holds:

- **Project row.** Key = the project id (the same id V2 puts in `?project=`). Value = that project's plan JSON
  (`tasks`, header fields, `status`, `savedAt`, …). This is the shape already on the tab from the plans last
  updated around 23 Sep 2026, so those rows still open.
- **Book row.** Key = `book-` + the book id (`book-cust-nestle`, `book-default`). Value = a small index only:
  customer, meeting dates, project ids, and removals. The plans themselves stay in the project rows.
- **Overflow rows.** A plan that does not fit in one cell (Google's limit is 50,000 characters) is stored as a
  short manifest in the project row plus `projectId__p1`, `projectId__p2`, … The manifest is JSON
  (`kind: "gantt-parts"`). Older plans are a single cell and are left that way.

The browser copy is `localStorage` key `gantt3:book:<book id>`. It is written first. If the Sheet cannot be
reached, the plan stays there and the header says "Saved on this device". Opening the page again retries.
A failed save does not replace the plan with an empty chart.

First open on a device, when both copies exist:

- Per project, the newer `savedAt` wins. An empty "Untitled" plan does not replace a real plan, and a blank
  Sheet row does not wipe a plan that already has work.
- Projects only on this device are uploaded. Projects only on the Sheet are added. Nothing is deleted from
  either side just because the other side has not seen it yet.
- Removing a project from the customer file records a removal time. A newer edit of that project wins over
  the removal. Opening that project again from V2 brings it back.
- Customer name and meeting dates follow whichever side edited them later.
- A plan from before V3 (a project row, no book index) is pulled into the book the first time that project
  is opened, or when the general book is opened with no project id (the old `default` row). The row is not
  rewritten if the Sheet copy is the one kept.
- The page does not invent a new project while the Sheet could not be read. That avoids uploading a blank
  plan over a book that was simply offline.

The shared access key already in the page can write these Gantt rows as well as tracker data. Locking that
down is still open question 3.1. The key was not copied into any new file.

### What Adam does once
1. Merge this to `main` so GitHub Pages serves the new `gantt.html` and `gantt-cloud.js`.
2. Do **not** create a spreadsheet and do **not** deploy a new Apps Script URL. A read of the current web
   app already returns Gantt plans from the Gantt tab (`{exists, projectId, updatedAt, data}`).
3. Open a Gantt, edit one task, and confirm the header says "Saved to the Sheet". On another device, open
   the same project and confirm the edit is there.
4. Redeploy the bound script only if the header says "Sheet has no Gantt save yet" or a save never sticks.
   Extensions → Apps Script on **NPD Tracker Data Store** → paste the Gantt section from
   `docs/apps-script/Gantt.gs` into the existing script (do not replace the tracker's read/write) →
   Deploy → Manage deployments → the current web app → pencil → New version → Deploy.
   The URL and the access key stay the same. Before deploying, check that column A of the Gantt tab is the
   project id, B the updated time, and C the JSON. The sample matches that layout and will not touch the
   tracker tabs.

## Opening it from V2
V2's Timeline button opens `gantt.html?project=<V2 id>&name=<name>&code=<code>&customer=<customer>` in the same tab.

- The customer picks the book: `gantt3:book:cust-<customer as a slug>` (accents folded, so "Nestlé" → `cust-nestle`).
  No customer → the general `gantt3:book:default`. `?book=<id>` still overrides.
- The project id picks the project inside the book. If the book doesn't have it yet:
  - a plan the earlier Gantt saved on this device (`gantt:plan:<id>`) is brought in once, as it was, with a toast
    ("Brought in this project's plan from the earlier Gantt"); the old copy is left where it is;
  - otherwise it starts as a Timeline from the stage-gate template, like "＋ Project".
- "‹ Project" at the top left goes back to `v2/?project=<id>`; opened on its own it goes back to V2.
- The browser tab reads "Gantt · <project code>" (or "Gantt · NPD Tracker").

## Look
The Gantt wears V2's look and light / dark (same keys: `npd2-look`, `npd2-theme`), painted before first render.
`<style id="v2tokens">` is a copy of V2's look tokens (every look, light and dark); keep it in step when V2's looks
change. `<style id="v2look">` points the Gantt's old palette names (`--blue`, `--text-main`, `--bg-sb`, `--sv-*`,
the status page's `--st-*`) at V2's tokens and holds the new header, tabs and toolbar. Dark mode in the ⋯ menu
changes the same setting V2 uses; a change in another V2 tab is picked up live.
Customer outputs keep the TPAC look: the 1-page PDFs, PowerPoint pictures and print use their own fixed styles, and
Present mode shows the TPAC logo.

## Phase 1 (done)
- Header: "‹ Project", customer name with project count and next meeting (✎ edits both), save status, Edit /
  Present, Share, ⋯ (customer file, preview / export, table columns, NPD template, dark / less colour / greyscale).
- Slim project tabs: health dot, name, kind, open asks; × on hover; "＋ Project".
- One toolbar: Gantt / Dashboard, Plan / Actual (was Baseline / Actual), undo, redo, Today (scrolls to the today
  line), Weeks / Months (was a zoom %; remembered per device as `gantt3:scale`), Project settings.
- Phones: the header stacks and the toolbar shows icons; nothing scrolls sideways. The full phone layout comes later.

## Phase 2 (done): Gantt editor
- Task table, 36px rows, sentence-case header. Default columns: Status, Owner, Start, Finish, Length, Depends on.
  Segment, Milestone, Delay and Linkage are under ⋯ → Table columns. The table's Segment and Depends-on columns use
  their own keys (`gvSeg`, `gvPred`) so the preview / export keeps its own column choice. Plans saved before Phase 2
  get the new defaults once (`colVer: 2` in the plan).
- Status chips with a word and an icon: Not started, In progress, Running late, Late start, Done (V3's statuses 1–5).
  Set from the dates; click a chip to pick Auto or a status by hand (a pin marks a hand-set status). Chip text is
  mixed toward the look's text colour so it passes AA in every look.
- Owner: free text with an initials avatar. Dates read "23 Nov" ("4 Jan ’27" in another year) and open V2's
  calendar (arrow keys move, quick picks Today / Next Monday / +1 wk / +2 wks, or +1 wk / +2 wks / End of month /
  Same as start for a finish; Unpin for a pinned start). Depends on shows row numbers, names on hover.
- Fixed: the Task cell was pushed 58px over the Status column by an old style (relative + left:58px), which is why
  V3 showed status codes cut to "PD", "IP".
- Timeline: colours resolved from the look at draw time. Bars by segment from the look's palette (white or dark text,
  whichever reads), Done bars green, late work outlined red, milestones as diamonds, a red Today pill, month + week
  header, a tooltip on every bar, a 10px inset so a first-day milestone isn't cut. Legend under the plan.

## Phase 3 (done): customer status page and Present
- Status-only projects get a new on-screen page (`stScreenHTML`, `.sv2`); the 1-page status PDF (`statusPagerHTML`)
  and the timeline dashboard still use the older builders, so customer printouts don't change.
- Summary card: health chip (click to change), "Updated …" and "since the last meeting", 24px name, a summary for
  the customer, the 7 stage gates (click a gate to set it).
- Meetings and dates: last meeting, next meeting and decision needed by on the shared calendar, with "in 2 days";
  the decision date turns amber within 3 days and red when passed; target launch as text.
- Needed from <customer>: Decision / Info tag (click to switch), what's needed, who, asked date, due date on the
  calendar and a chip: "N days late", "Due Tue 3 Nov" (amber within 3 days) or "Open · waiting N days"; a count
  in the card header.
- What TPAC has done: everything, newest first. What TPAC will do next: owner avatar, date, the circle moves it to
  done. Other notes when there are any. New tags mark items added since the last meeting.
- Toolbar (status-only projects): Start a timeline, undo, redo, Start next cycle (after a meeting), Project settings.
- The date picker is shared (`gvDpShow`): tasks, meetings, asks and lists all use it.
- Present: the same page read-only, with the TPAC logo; no inputs or add buttons.

## Phase 4 (done): dashboard
- Same blocks and the same gauges as before (your choice), restyled in V2's look: cards, headers in sentence case,
  tile numbers, the health pill, stage-gate bars, remark fields, lists and milestones; the look's background shows
  through. Scoped to `#dashView`, so the 1-page PDF (`onePagerHTML`) is untouched.
- The top block (health, summary for the customer, meetings and dates) keeps its layout; only its look changed.
- "Coming up" replaces "Next steps": tasks that start or are due before the next meeting (the next 3 weeks when no
  meeting is set), with the date, "in 11 days", and starts / due.
- Focus and Key milestones show labelled status chips (Running late, Late start…) instead of a bare number.
- Stage-gate remarks are typed right in the gates table; read-only in Present.
- The timeline's legend and Today button hide on the Dashboard tab.
- The 1-page PDF's "Next steps" card became "Coming up" with the same rule and tasks as the screen (until the next
  meeting, else the next 3 weeks); the rest of the PDF is unchanged.

## Timeline header and Gantt display buttons
- The timeline always shows a year row above the months; month labels no longer carry the year.
- Settings > Gantt display (audit, Oct 2026): every button changes both the timeline on screen and the exported chart:
  Dep. Arrows, Critical Path, Cal. Week No., Today Marker, Grid: Weekly / 2-Week / 4-Week / Month. Variance adds a
  column to the export in Actual mode (greyed out in Baseline). Phase, Segment, Start Week, Duration, Predecessor,
  Year Row, Milestone and Delay left the panel: the export uses the table's columns and always shows the year.
- Critical path (`computeCriticalPath`) uses the same links as the scheduler: every predecessor with its delay and the
  gate rule (a gate waits for every task of the earlier gates); slack under about a day counts as critical. On screen
  it tints the row, marks its left edge and colours the arrows between critical tasks; the legend says "Critical path".

## Exported chart and fonts (Nov 2026)
- The exported chart (Preview, PNG, the chart in the PDFs; `renderGantt`) is drawn like the screen Gantt, in one fixed
  light style for everyone (V2 Glass colours): the TPAC logo header, "TIMELINE" and the customer / project / date /
  prepared-by strip stay on top; below them a light calendar header (year, months, calendar weeks, Today pill),
  sentence-case gate rows with count and dates, the table's columns (Status chip, Owner, Start, Finish, Length,
  Depends on; the same ones the table shows), rounded segment-coloured bars, arrows, critical rows, and a footer with
  the notes and a legend. Greyscale and Less colour (More menu) still apply; dark mode does not change the export.
- Export fonts: Geist and Geist Mono (the Glass look's fonts) for the chart image, the PDFs and the slide pictures,
  embedded in the chart image (`SVG_FONTS`). DM Sans, DM Mono, Tomorrow and Google Sans are gone; Excel stays Calibri.
  The in-app preview shows the export's own fonts. The old default note about bar colours now says "Bar colours show
  the segment (see the legend)".
- Gantt export (Nov 2026). The Export button (was "Share") is split into labelled sections: "Dashboard report"
  (1-page PDF, all projects PDF), "Dashboard slides for PowerPoint" (PNG) and "Gantt chart" → Preview and export.
  The preview's top bar says "Gantt chart · export preview" and has **Download Gantt PNG**, **Save Gantt as PDF** and
  Close (the floating close button is gone). Both always export the whole chart, whatever the zoom or scroll.
  - PNG (`gvExportPNG`): the full chart at 2x (kept under 16000 px), file `YYYYMMDD - <project> - Gantt.png`.
  - PDF (`exportPDF`): A4 landscape, fitted to the page width. A chart that is only a little too tall is shrunk onto
    one page; a longer one is split between rows (never leaving a gate heading alone at a page foot), with the
    title strip and calendar header repeated on every page, the notes and legend on the last, and "Page n of m".
    `renderGantt` records the row positions in `gvExportLayout` for this.
  - The Task column widens to fit the longest name (232–380 px); only longer names get "…". Owner initials skip
    brackets ("PJM (FN)" → "PJ"). Arrows to a task that starts before its predecessor ends now drop into the gap
    between rows and come back left, instead of doubling back over the bar.
- Milestone dates (Nov 2026): a milestone finishes the day it starts (Finish no longer shows the day before Start),
  in the table, export, PDFs and Excel. Picking a Finish date for a milestone moves the milestone. No finish date is
  ever before its start (plan and actual). A gate made only of milestones reads "11 Dec · milestone"; a gate
  shorter than a week shows days ("2 days") instead of "0 wks".
  - The preview card's bottom no longer shows the chart's square corner over the rounded card.
- Screen type like V2 (`#v2type`): card headings, panel titles and the date picker month use the look's heading font
  and weight; codes, dates and day counts use the look's mono font. The old V3 stylesheet's fixed fonts are removed.

## SOP master template (Nov 2026)
- File menu › **Start from SOP master**: replaces the open project's tasks with a template from the NPD Master Task List
  v0.8 (IML injection molding, EBM / ISBM / IBM, injection without artwork; options for the pilot mold and conditional
  tasks). Task codes are the master IDs, so an exported Excel can be matched back to the master list. Ctrl+Z undoes it.
  It saves through the normal save, so it reaches the Sheet like any other edit (big plans use the overflow rows).
- The timeline header stays pinned while you scroll the plan.
- The **#** column is the task's real number in the whole plan (the same number Depends on and its dropdown use),
  even when a gate is collapsed. Before, it counted only the rows on screen, so a collapsed gate made # and
  Depends on disagree. Deleting or moving a task renumbers both together.
- Start and Finish columns are wider so 2027 dates ("11 Jan ’27") are not cut off in the mono font.

## On-time rate (OTR) and the summary for the tracker
- Setting a task to **5 Complete** records the day it was marked (`doneOn`) and the plan's finish date at that moment
  (`planFin`). The task's side panel shows **Finished on** (today or earlier) next to the planned date, with
  "on time" or "late". Changing the status away from Complete clears both.
- **OTR** = tasks Complete on or before their planned finish ÷ tasks Complete (scored tasks only, like the gauges).
  A task completed before this existed uses the end of its Actual bar, else its planned finish (counts as on time).
  The planned finish is the one frozen at completion, so later plan edits don't change whether it was on time.
- The dashboard's Task overview has two more tiles: **On-time rate (OTR)** and **Finished on time** (n of m).
- After every save to the Sheet, and once a couple of seconds after a book opens, the Gantt updates one extra row on
  the Gantt tab, key `npd-summary`: `{kind:'gantt-summary', projects:{<V2 project id>: {kind, health (g/a/r, or
  hold), W, gate, otr, onTime, finished, name, customer, checked, at}}}`. `checked` is the day the plan was last
  opened (the tracker's "Gantt opened this week" checklist item). It reads the row, merges this book's projects in,
  and writes only when something changed, so books on other devices keep their entries. The tracker (V2) reads
  this one row for project cards and the weekly PDF. A timeline saved before OTR existed is marked `stale: true`
  until it is opened once. No Apps Script change is needed (it is an ordinary ganttRead / ganttWrite key).

## Segments (Dec 2026)
**Standard list** (`SEG_CLR`, in this order): Design, Artwork Development, Label Development, Pilot Mold Development, Commercial
Mold Development, Machine, Auxiliaries, Robot, EOAT. One colour each, the same on screen and in exports. People can still add
their own from a task's Segment list. Templates and new tasks use only these: a new task continues its gate's last segment
(`gvNewSeg`), and in the templates packing and shipping belong to the block they serve.
- Plans made earlier keep their old names. "Use the standard names in this plan" (Segment list or Project settings › Segments,
  shown only when there is something to change) turns Label and Artwork into their Development segment and Mold into Design,
  Pilot or Commercial by gate (`gvOldSegs`). It asks first and can be undone. Logistics, Assembly and Packaging have no standard
  name and stay.

**Segments button** (toolbar): a header in each gate wherever the segment changes (`gvSegGroups`), with fold, count, dates,
done / late and a bar on the chart.
- Tasks keep their order, numbers and links. A segment that comes back later in the gate says "part 2 of 5" and also shows the
  total for all its parts in that gate.
- On / off is remembered per device (`gantt3:segs`).
- Dragging a task among another segment's tasks, or onto its header, changes its segment. "+ Task" on a header adds one at the
  end of that part.
- The internal Preview / PNG / PDF follows the button. Due soon never shows segment headers.
- The customer timeline has its own switch (the same button in Customer view, or Project settings › Customer timeline), saved with
  the plan (`custView.segs`) and off by default. Its headers count only the tasks the customer sees, and show the name, status,
  dates and bar: no totals, "part 2 of 5" or late counts. A task without a segment comes under "Other tasks".

## Delays and fixed dates (Dec 2026)
- A task's Delay (`lag`, whole weeks after the tasks before it) shows in Depends on as "41 +2w". Its start date's calendar says
  how long it is and can remove it. The SOP template gives every T1, T2 and T3 trial at the moldmaker a 2-week delay after the
  review before it.
- A fixed (pinned) start is flagged only when it falls on an earlier calendar day than the task can start. The warning gives the
  reason, delay included, and the earliest start (`gvConfText`).

## Copy steps from another project (Dec 2026)
⋯ menu → **Copy steps from another project…** gives the open project its own copy of another plan's tasks (`cpOpen`, `cpApply`).
- The list holds this file's projects, the books on this device, and every timeline in the Sheet's `npd-summary` row. The
  plan is read from the Sheet when copying; a plan never opened since that row exists is not listed until opened once.
- Copied: tasks, gates, owners, lengths, lags, segments, Depends on, which gates and tasks the customer sees. Fresh: status,
  actual and fixed (pinned) dates. The chosen start date becomes the project's. Its own name, status lists, notes and
  phase deadlines stay. One undo step.
- A plan's row on the Sheet is keyed by project id, so the same id in two customer files is ONE plan. Opening a customer file
  (.xlsx) that belongs to another customer therefore gives its projects new ids (separate copies) and keeps the open file's
  customer name and meetings. Reopening a customer's own file keeps the ids.
- Removing a project from a file only drops its `npd-summary` entry when that entry belongs to the same customer.

## One plan, two views (Dec 2026)
The toolbar's **Internal | Customer** switch shows the same plan two ways, so dates are only kept once.
- **Internal**: the full plan. The Gantt always opens here.
- **Due soon** (a button in Internal, for the weekly check): only Late, This week, Next 2 weeks and Done this week, each by finish date, with the gate on
  every row. They are normal rows, so edits go into the plan.
- **Customer**: one bar per gate plus chosen tasks, drawn by the export chart (`gvDrawChart` with `custModel()`), so the
  screen is what the PDF / PNG shows. No owners, late flags, critical path or notes. Milestones are shown by
  default; the eye in the list (or the tick box in the task drawer, `task.cust`) shows or hides a task, and a gate can
  be hidden too. Phases hidden in Project settings stay out.
- Week columns in the customer chart are at least 22 px and every week is numbered (14 px on plans over 90 weeks). A long
  plan makes the chart wider: it scrolls sideways on screen and its PDF is A3 landscape instead of A4.
- Names are never cut in the customer chart: the Task column is 232 to 300 px and a longer name wraps (up to 3 lines, the
  row grows). While the calendar scrolls, the names stay in place (`.cv-pin`, the same drawing cropped; not on phones).
- Project settings > Customer timeline: **Exact dates** (default) or **Week numbers only** (bars snap to whole weeks).
- Links (`custLinks`): arrows plus a Depends on column, on by default; the same settings section can hide them. A link is
  followed back through the tasks the customer doesn't see to the nearest ones they do; gates link to gates. A link
  another one already implies is left out.
- **Sent dates**: saving the customer PDF or PNG keeps every date as sent (`custView.sent`). From then on the customer
  view shows those dates; if the plan moves, it lists what moved and the Customer button shows the count. "Update to
  current dates" switches to today's plan, which becomes the new sent dates at the next PDF / PNG. Undo never removes
  the sent dates; loading a template makes old ones not apply (`custView.plan`).
- Dates follow the plan, or the actual schedule when the project is in Actual mode.

## Depends on picker (Dec 2026)
440px wide, up to 520px tall, with a search by number or name. It opens at the ticked or nearest task. Phases hidden in
Project settings are not listed. A saved link to a hidden task is kept (the phase may come back); the table cell and
task details show the visible task it really waits for, the same rule the schedule uses (`predsShown`).

## Next phases
Later: phone layout.
