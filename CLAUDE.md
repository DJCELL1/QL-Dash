# Queensland Production Dashboard

Dashboard over Business Central "Production Scheduler" exports for Criterion
Industries. FastAPI backend, SQLite storage, plain static frontend. It runs two
ways from the same code: locally on a Windows desktop watching the Downloads
folder, and hosted on Railway where exports arrive through an upload button.

## Layout

- `backend/` — `app.py` (FastAPI, ~37 routes), `db.py` (SQLite + schema),
  `ingest.py` (parses BC exports), `auth.py` (sessions), `watcher.py` (local
  folder watch)
- `frontend/` — `index.html` + `app.js` + `styles.css` (dashboard),
  `floor.html` + `floor.js` + `floor.css` (factory floor view), `assets/`
- `run.py` — launcher for both modes
- `Dockerfile`, `railway.json`, `DEPLOY.md` — hosting

## Running it

```bash
python run.py
```

With no environment variables set it binds loopback, watches `~/Downloads`,
uses `data/dashboard.db` and opens a browser. Setting `PORT` switches it to
host mode: binds `0.0.0.0`, no browser.

To exercise hosted behaviour locally:

```bash
PORT=8811 WATCH_FOLDER=off DASHBOARD_DB=/tmp/test.db \
  ADMIN_USER=you ADMIN_PASSWORD=whatever python run.py
```

`/api/status` is the healthcheck. With an empty database most `/api/*` routes
return 404 — that is the empty state, not a fault.

## Deployment — constraints that matter

Railway builds from the `Dockerfile` and reads `railway.json`. Pushing to
`main` redeploys automatically.

- **The `/data` volume is load-bearing.** `DASHBOARD_DB=/data/dashboard.db`,
  and a Railway volume must be mounted at exactly `/data`. Without it, every
  redeploy wipes the database — all history, all accounts, and the session
  secret. A trailing space in the mount path mounts it elsewhere silently.
- **Keep `numReplicas: 1`.** SQLite on a volume takes one writer. A second
  container corrupts it.
- Environment variables: `WATCH_FOLDER=off`, `DASHBOARD_DB`, `PORT` (baked into
  the Dockerfile); `ADMIN_USER` / `ADMIN_PASSWORD` seed the first account and
  must be set or the site is read-only for everyone; `SESSION_SECRET` is
  optional (otherwise generated once and stored in `app_settings`);
  `ADMIN_TOKEN` guards `/api/admin/restore`.

## Database

`init_db()` runs on every startup and must stay safe to re-run. The production
database lives on the volume and is never recreated, so **schema changes go in
`_add_missing_columns()` in `db.py`** — a `PRAGMA table_info` check plus
`ALTER TABLE ... ADD COLUMN` with a default. Adding a column to the `SCHEMA`
string alone does nothing to an existing database, because every table is
`CREATE TABLE IF NOT EXISTS`.

## Datasets and routing

`classify_dataset()` in `backend/ingest.py` maps an export's work centre group
onto one of three dataset keys. Those keys are **historical names and do not
match what they hold**:

| Group code | Dataset key | Shown as |
|---|---|---|
| `ALU-DOOR-Q`, `JOINERY…` | `joinery` | Aluminium doors (also Factory floor, Door schedule) |
| `PC-Q`, `SUB…` | `subcontractors` | Powdercoating |
| `CAVITIES-Q`, `CAVITIES-W` | `cavities` | Cavities schedule |

Queensland codes end `-Q`, WA's are the older prefixes; both are kept so one
deploy serves either site. Don't rename the keys to match the labels without
migrating stored snapshots, sub statuses and day plans along with them.

An unrecognised group falls through to a dataset named after itself, which no
tab reads. Nothing errors — the data simply never appears. A new work centre
group has to be added to `classify_dataset()`.

`_pro_totals()` defaults to the `joinery` dataset, so Factory floor and Door
schedule read the doors. Powdercoating is in house at Queensland: the board
shows no purchase-order tracking, and `PC-10-Q` is mapped to a display name in
`SUB_CONTRACTOR_NAMES` even though it isn't a contractor.

## Door stages

The aluminium door line runs three stages, in this order, and every door runs
all of them:

`picking` -> `machining` -> `build_wrap` (shown as Picking, Machining, Build/Wrap)

They are declared once in `STAGES` / `STAGE_LABELS` (`backend/app.py`) and
mirrored in `FACTORY_STAGES` / `STAGE_LABELS` (`frontend/app.js`) and
`floor.js`. Progress is one column per stage in `stage_progress`
(`<stage>_done`), registered in `STAGE_COLUMNS` in `db.py`. The first stage
anchors scheduling and the "remaining to start" figure; the last decides
whether a job counts as completed - both are read as `STAGES[0]` / `STAGES[-1]`
rather than by name, so reordering the tuple is enough.

The WA line's stages (`make`, `press`, `cnc`, `glazing`, `edge_strip`,
`finish`) are out of the flow, but their columns stay in the table and in
`STAGE_COLUMNS` so a database carrying that history still reads back. WA also
picked two optional stages per job from markers in the item description; that
branch is gone, and `_stages_for()` now returns the same three every time.

The line used to run five stages (`cut_to_size`, `machining`, `components`,
`build`, `wrap`). Their columns stay too. `_merge_door_stages()` in `db.py`
folded them in once, when `picking_done` was first added: Cut to size became
Picking; Components, Build and Wrap became Build/Wrap (progress from
`wrap_done`, bookings from Build's day, minutes and actual hours summed). Old
ticks logged under Build and Components were left as they were.

## The door board: one card per job

Cavities don't work this way. They book Prep and Make separately
(`buildCavityCells()`), one card per step on whatever day each is dragged to;
a Make that hasn't been dragged follows its Prep's day as a dashed card. (They
were briefly one card per job; `_fold_cavity_bookings()` folded old Make
bookings into Prep once then, flag `cavity_bookings_folded`, so Make bookings
from before that are gone.)

A door job is booked onto a day by Picking alone (`SCHEDULABLE_STAGES` takes
only the first door stage, and both cavity steps). `buildScheduleCells()` then lays its doors down
that day by how far each has got: still to pick in Picking, picked in
Machining, machined in Build/Wrap, and finished doors stay in Build/Wrap,
ticked. Each door shows once. A job split across days fills its earliest day
first, so the first doors booked count as the first ones done; dragging the
doors still in Picking on to tomorrow leaves the picked ones where they were.

Each day on the door and cavity boards has a **⇅ Due** button
(`wireDaySortButtons()`) that saves every step's orders in due-date order, soonest
first, as that day's running order (`/api/schedule/priorities`, the same order a
drag sets and the Factory floor follows); it asks first if the day already has
one. Cavity days now read that running order too, keyed by step (`cav_prep`,
`cav_make`), and powdercoat days by `pc_pick` / `pc_prep` / `pc_coat` /
`pc_pack`: there each SO group carries its position as a number and can be
dragged up or down inside its own step (`reorderPcsStep()`, saved to the same
`day_priorities`). Unranked orders follow by due date, and the Factory floor's
By day view works down the same order on every line.

A card is a piece of one booking at one stage. `applyCardMove()` moves the
whole booking when the card is all of it and splits that many doors off onto
the new day when it isn't. A card on a day that's gone by and isn't finished
draws red (`is-card-behind`) and stays there until someone drags it.

What a day has committed to, per PRO, is `cardsByCell.booked` (via
`bookedOn()`): the doors, and how many of that day's doors are past each stage.
Lane hours count every booked door at every stage, locked days record every
booked door at every stage, and the day score credits that day's own doors.
The Gantt and Efficiency treat a Picking booking as all three stages on that
day.

`_fold_door_bookings()` in `db.py` converted the old per-stage bookings once
(flag `door_bookings_folded` in `app_settings`): a job with only a later stage
booked kept that day as its Picking, and every other Machining or Build/Wrap
booking was removed. The `stage_offsets` planning setting is no longer read.

## The three floor lines

The Factory floor tab toggles between three lines, each with its own stages,
its own endpoint pair and its own columns in `stage_progress`:

| Line | Stages | Reads | Progress endpoint |
|---|---|---|---|
| Doors | the three above | `joinery` | `/api/factory/progress` |
| Cavities | `cav_prep`, `cav_make` | `cavities` | `/api/cavities/progress` |
| Powdercoating | `pc_pick`, `pc_prep`, `pc_coat`, `pc_pack` | `subcontractors` | `/api/powdercoat/progress` |

`floorLineConfig()` in `frontend/app.js` is where a line is described, and
`lineForStage()` maps a tick back to its line. All three enforce the same
ordering rule: a step can't run ahead of the one before it or drop below the
one after it.

The floor's "By day" view reads each line's own schedule: the door and cavity
boards, and for powdercoating `buildPowdercoatCells()`, which lays each job on
its `scheduled_date` with its units in the step the floor has reached
(`pcsPieces()`). Unfinished work from earlier days rolls into today. On
the powdercoat and door lines the Item column also shows each job's powder
colour (`floorItemHTML()`), swatch, name and code: a powdercoat job's from the
powdercoat board's jobs (`state.data.subBoard`), a door's from `/api/factory`,
which now matches the door export's own Colour Code / Colour Description
(first row of the PRO that has one, `_group_records()`) with the same
`colours.Matcher`. A door with no colour in BC shows none. The phone app does the same on its powdercoat
and door lines (`colourHTML()` / `colourStripe()` in `floor.js`, from
`/api/subcontractors` and the door rows): a swatch, name and code on each job card and a stripe
of the colour down the card's left edge.

On the powdercoat line both views also take ticks and a **Complete step** button
(`renderFactoryCompleteBar()`, `POST /api/work/complete-many`). Each ticked job
moves on one step: in All jobs the earliest step it hasn't finished, in By day
the bucket it was ticked in (`state.selectedSteps`, `PRO|stage`). The step is
set to what the step before it has done (the whole job on the first step), so
it never runs ahead and touches no other step; a job that can't move is listed
back, not refused. `canBulkComplete()` is the switch to offer it on other lines.

A powdercoat job whose sales order also has a door or cavity job is parts for
our own line, so it isn't packed for freight. `/api/powdercoat` marks it
`internal_for` (`_internal_sales_orders()`, matched on the SO, trimmed and
upper-cased), and the Factory floor tab (`internalBadgeHTML()`) and the phone
(`internalPill()`) show "Internal · Doors · no freight pack" beside the SO.

Note that powdercoat jobs are measured in both EA and LTHS. Per-row totals are
right, but the floor's aggregate "items" tile sums the two together, which the
subcontractor board deliberately avoids (see `fmtQtyTotals`).

## Powdercoat schedule and colours

Picking material (`pc_pick`) is powdercoating's first floor step, ahead of
Prep, Coat and Pack. When it was added, `pc_pick_done` was set from
`pc_prep_done`, and `_seed_pc_pick()` once carried the old hand-set statuses
across (flag `pc_pick_seeded`): Ready to coat and In powdercoating had their
material picked, Coated was picked, prepped and coated.

The Powdercoating tab opens on a **Day schedule** (`renderPcsSchedule()` in
`app.js`): Holding, then the working week, each day split into those four
floor steps, two weeks at once (`PCS_WINDOW_DAYS`, Prev/Next step a week), with
the same top scroll bar as the door and cavity boards (`#pcs-scroll-top`). A job's day is `sub_job_status.scheduled_date`, one day per job
with no splitting; dropping it sets only that. Which section its units sit in
comes from floor progress (`pcsPieces()`), the same way as the door board, with
finished units kept ticked in Pack and a gone-by day's unfinished work in red.
Holding is everything with no date that isn't finished, grouped by colour
batch (most jobs first) or by sales order (`pcsSoGroupsHTML()`, soonest due
first, the order's colours as small swatches and its Internal tag), or sorted by
ETA (`eta_date`, else due) or due date. A sales-order group drags onto a day
whole, like a colour batch. The older
status lanes, still set by hand, and the order list are the other two toggles.

Each day's sections group by sales order (`pcsSoGroupsHTML()`, the same as
Holding's "By sales order"): the head shows the SO, the first two words of the
client (`shortClient()`), its due date, and goes green with "done" when every
piece of it in that section is finished; clicking it opens the PROs. A job
posted in BC after being put on a day stays there finished: `/api/subcontractors`
adds it back from the last export that had it (`sub_jobs_on_a_day()`,
`posted: true`), and `_pro_totals()` does the same for `/api/powdercoat`, so its
units sit ticked in Pack. A posted job never comes back to Holding.

The date on every powdercoat card, group and Holding sort is the Shipment Date,
the day the order is due to the customer (`_delivery_due()` in `/api/subcontractors`),
falling back to the Operation Due Date only where BC left it blank, and
"overdue" counts from it. The door, cavity and floor boards already did this in
`_group_records()`; the Aluminium doors overview table still lists the Operation
Due Date.

Each card is filled with its powder colour (text light or dark by `inkOn()`),
with the client name (first two words) and SO at the top. Jobs gather by colour everywhere on that board, batched on the matched colour's
`key`: `col:<chart code>` however the job got there (name, alias or set by
hand), or `hex:<colour>` for one picked by eye. `backend/colours.py` resolves a
job's BC `colour_code` / `colour_description` to a swatch: a colour set by hand
(`powder_colours` table, keyed by `colour_key()`) first, then a code in the
library, then a library name found as whole words in the description, preferring
the brand and finish the description mentions. One-word names (White, Black) only
match a description that is just that name, and anything mentioning RAL is left
unmatched, because neither chart covers RAL.

Before any of that, `aliases` in `powder_colours.json` map the shop's own names
to a chart code by their set of words, so order doesn't matter: "Black Satin"
and "Satin Black" are Duralloy RapidCure Black (C/B Night Sky) Satin
`2609128S`, as are "Night Sky Satin" and "Satin Blk". Brand, range and filler
words (Finish, Colour, PC) are ignored and shorthand like BLK is spelt out
(`_ABBREV`, `_FILLER`); the finish is not ignored. An alias is looked for in
the description, the colour code column and the two together, because BC
sometimes puts the colour name in the code column. It steps aside when the
description names a different brand. Add new ones there.

The library is `backend/powder_colours.json`, 285 colours. 213 were built from
the Dulux Duralloy Solid Colour Range and Interpon D2525/D3020 Commercial
Collection PDFs by `tools/extract_powder_colours.py`: Interpon prints RGB
values; Duralloy only has picture swatches, sampled from the images, so they
read slightly lighter than the paint. The other 72 are Dulux Duratec (Zeus,
Eternity, Elements, Intensity) from Dulux's colour-list CSV, merged by
`tools/import_colour_csv.py`, hex as the CSV gives it. Each tool replaces only
the ranges it produces, so re-running one keeps the other's colours. A
description naming a range (Duratec, Zeus, Duralloy, D2525...) prefers that
range's version of a shared name like Monument.

Clicking a tile opens the colour finder (`openColourFinder()`): a search over
the whole library (`GET /api/powder-colours?library=1`) by code or name, every
word typed having to match, codes starting with it first, Enter taking the top
one. The pick is saved as a hand-set colour keyed on what BC calls it
(`match_code` / `match_name`), carrying the chart's name, code and hex, with
BC's wording kept in `powder_colours.bc_text`. A job BC gives no colour at all
is set on its own, keyed `PRO:<pro>` (`colours.job_key()`, `match_pro`), and
that beats everything else for that job. "Pick by eye" is the fallback
for a colour no chart has. Settings lists the hand-set ones, BC's name against
what it was set to, and removes them.

## Start and Stop: what's in production now

`work_sessions` records who pressed Start on a job at a step, and when. Open
rows (`ended_at` NULL) are what's being worked on now, served by
`GET /api/work/active`; `POST /api/work/start` and `/api/work/stop` take
`prod_order_no` and `stage`. Start is per person, so two people can be on one
job; pressing it twice doesn't open a second session. Stop ends your own, or
everyone's on that job and step when you had none (a supervisor clearing one
left running). `_stop_if_finished()` ends every session on a step when a
progress tick completes it, on all three lines. Closed rows keep the start and
end times for timing jobs later; nothing reports on them yet.

The phone app (`/floor`, switching between Doors, Cavities and Powdercoat) has
a **Done** button per step and no Start/Pause: scan the job card, press Done on
the step just finished. A job of more than one unit also gets a − n / total +
counter per step. Done and the counter both call `POST /api/work/set`, which
sets the step's count, brings any earlier step that's behind up to match (the
phone asks first) and refuses to go below what the next step already has.
**Undo** (`POST /api/work/undo`) takes a step back to before its last change,
found in the tick log as the latest rise that brought it to its current
figure; pressed again it goes back another. It won't undo past the next
step's count. So the phone only
moves progress along; Start and Pause, and so "In production now", come from
the Factory floor tab. `/api/work/active` also closes any session on a posted
job (one gone from the latest export after being booked) each time it's read. Part quantities are entered only on the Factory floor tab, whose stage
cells keep their number boxes.

Once you're on a step, its button is Pause (`POST /api/work/pause`, ending your
session with reason `paused`), and a paused step shows Resume, which is Start
again; this is on the Factory floor tab, and there is no Stop. A
step is paused while its latest session ended with Pause (`get_paused_work()`,
served as `paused` by `/api/work/active`); completing the step marks those
`paused, then finished`, so nothing finished shows as paused. Paused jobs show
greyed in the "In production now" strip. Each strip has a Clear button (admins
only, `POST /api/work/clear` with a `line`) that ends every open session on that
line's steps and marks its paused ones `paused, then cleared`; recorded times
stay. A started job carries a green ▶ badge on its schedule card, and each
board and the Factory floor tab has an "In production now" strip.

## Picking: the first step, and the tab that completes it

The first step on each line is its picking: `picking` on the doors, `pc_pick`
(Picking material) on powdercoating, and `cav_prep` on the cavities, which have
no separate picking step so Prep stands in for it (`_first_step()` reads it as
`stages[0]`). A job **planned onto a real day** (a dated first-step entry, or a
powdercoat `scheduled_date`) whose first step isn't fully done is *waiting on
picking* (`_waiting_on_pick(line)`, served per line by `GET /api/picking`).
Holding is not planned, and a posted job never waits.

While it waits the job is fixed to its day. The server refuses
(`_refuse_if_waiting_on_pick()`, `_refuse_pc_day_change()`) moving, splitting,
joining or deleting its dated bookings, and changing a powdercoat job's day;
`/api/work/set` and `/api/work/advance` refuse stepping past picking
(`_require_picked()`), which is what stops the phone's "also marks Picking done"
from skipping it on a planned job. A job nobody has planned is left to the floor
as before. Picking itself can be ticked anywhere; the **Picking tab** is where
it is completed (a Complete button per job, tick several for
`/api/work/complete-many`, and a number box for a job picked in parts via
`/api/work/set`). Admins also get **Release**, `POST /api/picking/release`,
which sends a job that can't be picked back to Holding so it isn't stranded.

The Picking tab lists each line soonest due date first (the Shipment Date, then the
day it is planned on).

A job with more than one material line (`g["lines"]`, one per item on the PRO,
each with its own quantity from `_group_records()`) gets a ▸ on the Picking tab
that opens each line with what's picked and what's outstanding. A line is set by
`POST /api/picking/line`, stored in `pick_lines`, and the job's own first-step
count becomes the sum of its lines, so picking the last line completes the job.
The PRO's count stays the truth (`_pick_line_state()`): all or none picked
shows every line that way, and a count moved some other way, such as a floor
tick, is spread over the lines in order. A single-line job has no lines to show.

On the boards the same rule is drawn client-side from each row's `<stage>_done`:
`locked` cards (`data-locked="1"`) are `draggable="false"` with no
split/remove/join buttons and a disabled tick, and `applyCardMove()` skips them.
Only the card still to pick is greyed (`is-awaiting-pick`, "waiting on picking");
on a part-picked door the picked doors sit in Machining as usual, but the booking
stays put until it is all picked. Cavity Make is greyed too, since it can't start
before Prep. A group header can still be dragged within its own cell to set the
running order, but its locked cards don't travel to another day.

## Settings

`/api/settings` serves everything the planner can change, and four POST routes
write it back. All of them are admin-only.

- `work_hours` - hours per step per weekday, seeded 8h Mon-Fri once.
- `day_overrides` - overtime, shutdowns and public holidays; beats the weekly
  pattern. Queensland holidays are seeded once at 0h and are editable. A blank
  stage means every step.
- `product_minutes` - minutes per unit per product group per step. Lookup order
  is product row -> the `__default__` row -> BC's own estimate. Rows survive a
  product leaving the exports and are shown marked `retired`.
- `planning` - a JSON blob in `app_settings`: shift start, lead time, days
  shown, capacity measure, daily rates, step offsets.

A product group is `product_family(item_no)|strip_size(description)`. The
family drops the trailing per-order serial; `strip_size` removes a stock length
like `(2.8)` and a made-to-order size like `2700 x 920`, but deliberately keeps
section sizes (`100 x 3.0mm`) and stud widths (`92mm`), which identify the
product rather than size one order of it. Changing those regexes re-keys every
stored row, so don't, without a migration.

Seeding only runs while a table is empty, so an edit is never overwritten.

## Hours on the boards

Each lane shows estimated hours against hours available when
`planning.capacity_measure` is `hours` (the default); set it to `count` for the
old doors-per-day check.

Estimated hours come from `minutes` on each job row, which the API resolves
with `minutes_lookup()`: product row -> `__default__` row -> BC's estimate. A
job with no figure anywhere isn't counted and the lane shows `+N?` instead of
quietly under-reading.

Hours available come from Settings, resolved in `stageHoursOn()`: an override
for that date and step beats one for the whole day, which beats the weekly
pattern. A day with no hours at any step draws as closed, with the override's
note as its tooltip. Weekends never appear - the board is built on business
days.

Cards colour by state, in this order: step complete, then material shortage,
then past due. Shortage rides on the PRO, since one short item holds the whole
job up.

BC sends dates as `2026-10-16 00:00:00`. `parseDateKey()` cannot read that and
returns an Invalid Date, so compare ISO prefixes with `.slice(0, 10)` instead.

## Efficiency

`/api/efficiency?date_from&date_to` returns one row per step per day:

- **planned** - work sitting on that day in `schedule_entries`, priced with the
  same minutes lookup the boards use.
- **earned** - positive deltas from `progress_events` that day, priced the same
  way. This is the whole reason the tick log exists.
- **actual** - typed in and stored in `actual_hours`; absent, it falls back to
  the hours the day was given, and the row says `actual_is_default` so the UI
  can show it as a stand-in. Clearing the box restores the fallback.

Efficiency is earned / actual, plan attainment earned / planned. Bands are 95+
green, 80-95 amber, below red.

Attainment above 100% is normal - it means work was ticked off that nobody had
scheduled. Attainment is null when nothing was planned, rather than infinite.

A PRO that has left the exports has no product group, so it falls back to the
`__default__` minutes row; without one it earns nothing and the day under-reads.

## Gantt and the unit tracker

The Gantt is a full-screen overlay opened by the small table button on each day
of a schedule board. It draws entirely from data already loaded - schedule
entries, job rows (which carry `minutes`) and Settings - so it has no endpoint
of its own.

One row per step. Sales-order blocks lie end to end from the shift start in
board order (`sequence`); block length is qty x minutes per unit. The red line
is the end of shift, from the hours that day was given, and anything past it is
hatched as overtime.

Only doors and cavities appear: powdercoating isn't in `SCHEDULABLE_STAGES`, so
it has no scheduled day to lay out.

`predecessorFlag()` compares a job's previous step: warning when it isn't
scheduled at all or sits after this one, hourglass when it ran earlier and
isn't finished.

Clicking a PRO bar opens the unit tracker, which reads `/api/job/{pro}` - the
grid of units against steps with a time on each unit. Clicking unit N sets the
running total to N, and clicking a unit already done takes it back to N-1.
Every tick re-reads the job rather than patching the grid, because the server
decides what a tick is allowed to be and a refusal must not leave the grid
showing something it isn't. Jobs measured in lengths have no whole units, so
they get a quantity box instead.

The door, cavity and powdercoat boards each have a scroll bar above them
(`wireBoardScrollTop()`, `#schedule-scroll-top` / `#cavities-scroll-top` / `#pcs-scroll-top`) that
moves the board sideways, stays pinned to the top of the screen while the page
scrolls, and hides when the days already fit.

A rule worth remembering: a CSS class that sets `display` beats the `hidden`
attribute. Both overlays carry an explicit `[hidden] { display: none; }`.

## Auto-scheduling

Two endpoints, both placing only the **first** step of a line. On the door
board that booking is the whole job's day; on the cavities board it places
Prep, and Make follows it until dragged.

`POST /api/schedule/auto` takes a line, a date range and `replan`. Candidates
are whatever still has quantity left to schedule, soonest due date first, each
landing on the first day in the range with enough minutes left at that step.
Capacity per day is hours available x 60, less what is already booked there.
Anything that doesn't fit is returned in `skipped` with a reason and stays in
Holding - it is never forced onto a day it can't be done on.

`replan` clears bookings in the range **only where nothing has been ticked**.
Work the floor has started keeps its day, and its load still counts against
that day's capacity.

`POST /api/schedule/bc-dates` puts everything in Holding on its own BC date,
taken literally rather than backed off by the lead time. A date already past
lands on today, and hours are not checked - the lane totals show where that
overloads a day.

Both refuse a line with no schedulable first step, which is how powdercoating
is turned away.

## Warehouse movement numbers

A number used to be read only out of BC's Comments column. It can now also be
stored per sales order in `sales_order_wm`, and `_warehouse_movement()` prefers
the stored one - somebody typed that on purpose, and Comments was only ever
being scraped because there was nowhere else to put it. Clearing a stored
number falls back to the export again.

`parse_wm_line()` reads one line by finding each token anywhere on it, so
`SO-123: WM-456` and a tab-separated row out of BC's Warehouse Movements list
both work whichever order they are in. With no `WM` prefix, a single other
number on the line is taken as the movement; two would be a guess, so it
refuses. A line carrying neither token is skipped silently, because a column
header is not an error worth reporting.

`POST /api/wm/upload` flattens each row of an export to a line and runs the
same parser, so the column layout doesn't matter.

The WM flag on a sales order is drawn even when there is no number, dimmed, so
the first one can be typed in. Without that there is no way to add one to an
order BC has no comment on.

## Labels and barcodes

`barcodeSvg()` draws a Code 128B symbol as inline SVG - no library, because the
frontend has no build step. `CODE128_PATTERNS` is the standard 107-entry table
(entry 106, the stop, is seven modules wide; the rest are six). The door label
encodes the PRO, the pallet label the sales order, both with a 10-module quiet
zone each side. A character outside printable ASCII returns null rather than
drawing a symbol that cannot be read.

Label stock is a setting, not a constant, because the door label was tuned
tightly for the short roll: `label_door_w` / `label_door_h` / `label_barcode` in
planning, switched by the Door roll selector on the Labels tab. 102 x 36 has no
room for bars and leaves the barcode off; 100 x 50 turns it on. The pallet label
is 100 x 150 either way.

Bars print `shape-rendering: crispEdges` and pure black. A thermal head fakes
grey by dropping dots, which is exactly what stops a scanner reading them.

## Auth

Signed cookie `prodash_session`, 30 days. Reading is open to anyone with the
link; everything that changes state needs an account. `current_user()` and
`require_admin()` in `app.py` are the guards. Note the separate `_require_admin()`
further down is a different thing: the `ADMIN_TOKEN` check for restore, not an
account check. There is no sign-up route — the
first account comes from the environment, the rest from `POST /api/users` while
signed in.

## Frontend conventions

- **No build step.** Plain HTML, CSS and JavaScript, no Node, no bundler. Don't
  introduce one.
- **Files are CRLF.** `backend/*.py` and `frontend/*` use Windows line endings.
  Any tool that rewrites a whole file must preserve them, or the diff becomes
  every line in the file and the real change is impossible to review.
- Colours come from CSS custom properties defined in three places per
  stylesheet: `:root`, a `prefers-color-scheme: dark` block, and a
  `:root[data-theme="dark"]` block. Change all three or dark mode drifts.

## Branding

Criterion Industries, per the 2024 brand guidelines.

- Palette: Charcoal `#2F2F2F`, Dark Grey `#3D3D3D`, Slate Grey `#424F59`,
  French Grey `#637A90` (the accent), Platinum `#B7C2CB`, Light Grey `#E5E5E5`,
  Pure White `#F7F7FB`.
- Type is Roboto — the guidelines' sanctioned alternative where the brand face
  (Swis721 BT Black) can't be embedded. Headings are Roboto Black, all caps.
- `assets/criterion-logo.png` is the black linear logo. Never recolour, rotate,
  distort, outline or shadow it. White is permitted, which is why dark themes
  flip it with a filter rather than tinting it.
- **Status colours are deliberately not brand colours.** Good/warning/critical
  stay green/amber/red. The palette is greys and one blue-grey, and a shortage
  has to read as red from across the factory floor. Don't "fix" this.
