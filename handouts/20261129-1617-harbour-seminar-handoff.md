# Harbour seminar — start-over handoff

Written 2026-11-29 16:17 HKT. Destination folder set to `harbour-seminar-2` on 2026-11-29 16:24 HKT. Load this file in a fresh Grok Build session. That session builds a small Harbour Game on this PC. The presenter then shows it in Chrome DevTools.

This file is the 14:44 handoff plus two rules for the reenactment. The upfront requirements and the setup-then-stop rule still win on HUD size, the 00:30 round, circle size, and the idle three tabs. The live-demo section (2026-11-29 22:23 HKT, countdown format 22:28 HKT, overlay 22:33 HKT, wording 22:41 HKT, styles and time caps 23:19 HKT, schedule 23:29 HKT) wins on cold start, on the stylesheet, on the part ceilings, on the pause after every part, and on beats a–d. Where an older line says a self-test yes continues through beats a–d, or says not to ask again between beats, that line loses. Where an older line says to leave a–d out for good, or to count 3, 2, 1 into a 3:00 clock, or to play one short confetti burst, or to use a solid countdown plate, that line loses. The wall countdown is the `#clock` format in `D:\dev\harbour-seminar-complete`, plus that copy's semi-transparent `#prelude`.

## Live demo — cold start and beats a–d

Written 2026-11-29 22:23 HKT. Countdown format added 2026-11-29 22:28 HKT. Semi-transparent overlay added 2026-11-29 22:33 HKT. Ambiguous lines pinned 2026-11-29 22:41 HKT. Stylesheet and time caps added 2026-11-29 23:19 HKT. The timed schedule, with a pause after every part, added 2026-11-29 23:29 HKT. This is the real demo on `D:\dev\harbour-seminar-2`, port **5191**. The measured copy stays in `D:\dev\harbour-seminar-2-timed` on port 5192. Do not copy that folder here, do not write there, and do not stop that server. Leave `D:\dev\harbour-seminar` on 5190 and `D:\dev\game-ar-catch` on 5174 alone. `harbour-seminar-complete` on 5193 is the read-only reference for the `/display` countdown and for the stylesheet. Copy `src/style.css` out of it. Do not write into it.

### Styles

The look is `D:\dev\harbour-seminar-complete\src\style.css`. At the start of setup, copy that file to `D:\dev\harbour-seminar-2\src\style.css`. Do not rewrite it. Do not invent colors, fonts, spacing, radii, or layout. The new HTML and TypeScript use the selectors already in that file, including `.wall`, `.clock`, `.hud`, `.card-btn`, `#prelude`, `#ask`, and the rest. A new visual system is a failed setup. Copying this one file out is allowed. Writing into `harbour-seminar-complete` is not.

### Schedule

These ceilings are the Required column in `D:\dev\ai-course\20261129-1617-harbour-seminar-timed.md`. They win over another nudge, a restyle, a screenshot tour, and another mesh rewrite. Do not edit that timed file, and do not fill its Actual column.

The parts run in this order. Each part pauses when it is done, and also pauses if it hits its ceiling first. Say what is done and how many minutes it took, then ask whether to start the next part. Do not start the next part in that same turn. A yes names one part. It does not start the part after that. Waiting between parts is not counted. The 38 minutes are the work budget, the sum of the six ceilings.

| Part | Max | Starts when | Then |
|---|---:|---|---|
| Setup | 15 min | The build message is read | Pause. Ask whether to run the Chrome self-test. |
| Self-test | 8 min | A yes that names the self-test | Pause. Say which of 1–9 passed. Ask whether to run beat a, the clock. Do not redo a round. |
| a Clock | 4 min | A yes that names the clock | Pause. Ask whether to run beat b, the rings. |
| b Rings | 3 min | A yes that names the rings | Pause. Ask whether to run beat c, the prelude. |
| c Prelude | 4 min | A yes that names the prelude | Pause. Ask whether to run beat d, the confetti. |
| d Confetti | 4 min | A yes that names the confetti | Leave `npm run dev` running. |
| End to end | 38 min | The sum of the six ceilings | Work time only. A pause is not a reason to skip the next yes. |

### Cold start

Write the sources in `D:\dev\harbour-seminar-2`. Do not copy TypeScript or HTML from `harbour-seminar`, `harbour-seminar-2-timed`, `harbour-seminar-complete`, or `game-ar-catch`. The stylesheet is the exception in the styles section. Copy the seven image files in the table below.

A missing `harbour-seminar-2` is a fresh write: create it and write the cold board. If that folder is already the cold board, keep it. Do not delete it. Do not replace it with `harbour-seminar-2-timed` or with `harbour-seminar-complete`. Confirm the idle board, then go on.

The cold board, before any beat:

- Five coordinate-map rows are in the code. The clock button is at u **0.30**, elevation **−9**. No green ring, no red ring, no prelude, no confetti.
- As soon as `http://127.0.0.1:5191/` answers, open the three tabs in the setup table and no others. Touch only `http://127.0.0.1:5191`.
- Operational means the wall shows Harbour, `00:30`, Table 1–4 at 0, Start, and Reset, and each phone shows its table name and **Enter the harbour**.
- Do not press Start. Do not enter the harbour. Do not answer a card.
- Then stop and ask before the Chrome self-test. The opening build line is not that yes.

A yes that names the self-test runs checks 1–9 only, then pauses. A yes that names the clock, the rings, the prelude, or the confetti runs that one beat, then pauses. The order is the schedule table. Do not run the next part in the same turn.

### a — Clock

Move only the clock button onto the Clock Tower. Find the tower on the wrap beside Ocean Centre, or use the preset: u **0.3748**, elevation **6.38**, yaw **+33.80°**. Yaw is `(0.5 - u) * 270`. Then leave it there. Do not move the other five. The ceiling is 4 minutes. Then pause and ask before the rings.

### b — Rings

A correct answer gets a green outline. A wrong answer gets a red outline. An unanswered circle stays white. Show one green and one red on a phone tab. A refresh of that phone still shows them.

Store the correct landmark ids on the table as `right`. A score always goes into `done`. It goes into `right` only when the points are greater than 0. Older `localStorage` with no `right` loads as an empty list. The ceiling is 3 minutes. Then pause and ask before the prelude.

### c — Prelude

The wall countdown is the `/display` format in `D:\dev\harbour-seminar-complete`. Read `src/wall.ts` and `wallClock` in `src/room.ts` for the behavior. The `.clock`, `.clock.word`, and `#prelude` rules are already in the copied stylesheet. Do not copy the TypeScript. Do not rewrite the CSS. Do not write into that folder.

On `/display` the count is the text of `#clock`. The same count also sits on `#prelude`, the semi-transparent overlay from that copy. Use it on the wall and on both phones. A solid plate is the wrong look.

Before Start, `#clock` reads `00:30`. Start sets `preludeAt` and does not set `endsAt`. `#clock` then reads **5**, **4**, **3**, **2**, **1**, **START**, one second each. While the text is `START`, `#clock` has the class `word`.

The type matches that copy. `.clock` is `clamp(4rem, 12vw, 8rem)`, with `font-variant-numeric: tabular-nums`, letter-spacing `-0.04em`, and line-height `0.9`. `.clock.word` is `clamp(2.6rem, 8vw, 5.5rem)`, with letter-spacing `0.02em`.

`#prelude` is fixed to the page, centered, and hidden when the count is over. Its background is `rgba(7, 16, 24, 0.92)`, so the scoreboard stays faintly visible. The word is `#f4f1ea`, `clamp(4.5rem, 28vw, 9rem)`, weight 700. It does not take pointer events. Its `z-index` is 6, under the confetti. That copy mounts this overlay on the phone. The live demo mounts the same one on `/display` as well.

When START has been up for its second, six seconds after `preludeAt`, the wall starts the round. `preludeAt` becomes null. `endsAt` becomes now + 30000. `#clock` reads `00:30` and counts down in `mm:ss`. Remaining time rounds up to the next second, the same way that copy's `formatClock` does. A second Start during the count or the round does nothing.

Phones show the same six words in the HUD clock, so it does not stay on Waiting and it does not hold `00:30` during the count. The phone uses the same `#prelude`. Cards do not score until `endsAt` is in the future. There is no 3:00 round. Before Start, the phone still reads Waiting. The overlay is hidden. The ceiling is 4 minutes. Then pause and ask before the confetti.

### d — Confetti

When the clock reaches 0:00, play confetti on the wall and on each phone that saw the round running. Two fountains, one from the left edge and one from the right edge. Pieces shoot upward from each side, arc inward over the page, and fall. Leave the scoreboard up. The fountains stay under five seconds. Reset clears them. A phone that loads after 0:00 does not play the burst. The ceiling is 4 minutes.

Leave `npm run dev` running when beat d is done. Do not start another part.

Checks 4 and 6 below are the cold board. After beat a the clock button is on the locked row. After beat b a correct answer is green and a wrong answer is red. After beat c, the wall `#clock` and the semi-transparent `#prelude` both read **5**, **4**, **3**, **2**, **1**, **START**, then the overlay hides and the clock reads `00:30`. After beat d, 0:00 plays the two fountains and the scoreboard stays.

## Upfront requirements

Written 2026-11-29 17:58 HKT.

These three ship in this session. They are not the four scripted enhancements in the reenactment table below. Do not add them to that table, and do not hold them back with that table.

1. Phone HUD text is the table name, the points, and the clock. The base size is 1.05rem. A mobile view (viewport narrower than 768px) draws all three at 1.5× that base, 1.575rem. A desktop view (768px or wider) draws all three at 3× that base, 3.15rem.
2. The round defaults to 00:30. Before Start the wall shows `00:30`. On the cold board, Start sets `endsAt` to now + 30000 and the clock runs at once. While that round runs, both clocks use `mm:ss`, from `00:30` down to `00:00`. Before Start the phone still reads Waiting. Beat c replaces this Start. After the six-beat count, the round is still 00:30. Do not put that count on the cold board.
3. Landmark circles. The base diameter is 4.25rem. A mobile view draws each circle at 1.5×, 6.375rem. A desktop view draws each circle at 2×, 8.5rem. Padding and the white outline scale by the same factor: mobile padding 0.525rem and a 3px outline, desktop padding 0.7rem and a 4px outline.

The live game stays where it is. The finished seminar copy stays in `D:\dev\harbour-seminar` on port 5190. This session builds a second prop in `D:\dev\harbour-seminar-2`.

## How to start the fresh session

Workspace: `D:\dev`. A session already working inside `D:\dev\game-ar-catch` is the wrong room for this.

First message, paste as-is:

```
Read D:\dev\ai-course\20261129-1617-harbour-seminar-handoff.md and build that project. Copy the CSS from harbour-seminar-complete and follow it. Do not invent a new look. Get the game up and the three tabs open within 15 minutes, then stop and ask. Pause after every part. A yes names one part. Leave the dev server running.
```

Build only in `D:\dev\harbour-seminar-2`. Leave `D:\dev\harbour-seminar` and the process on port 5190 as they are. That folder is the finished copy from earlier today. Do not rebuild it, do not stop it, and do not write into it. Leave `D:\dev\harbour-seminar-complete` alone except for copying `src/style.css` out. That folder is the done failsafe of the previous `harbour-seminar-2`. Do not rebuild it, rename it, or write into it.

## Setup, then stop

Written 2026-11-29 18:29 HKT. This part is the re-run. It wins over the eye pass, over “open these yourself” from the 14:44 text, and over the Chrome checks below. The setup ceiling is 15 minutes, from the schedule table. At 15 minutes, stop this part even if a nudge or a restyle is unfinished, then pause.

Get the game up and operational as soon as the server answers. Do the build, copy the assets, and start `npm run dev`. Ship the five non-clock coordinate-map rows in the code. Leave the clock button at u 0.30, elevation −9. Do not ship u 0.3748 during setup. Do not look at the still, nudge a button, or walk the score checks during setup.

As soon as `http://127.0.0.1:5191/` answers, spawn these three tabs. Touch only `http://127.0.0.1:5191`. Leave every other Chrome window as it is.

| Tab | URL | View |
|---|---|---|
| Wall | http://127.0.0.1:5191/display | Wide desktop window. This is the projector. |
| Mobile | http://127.0.0.1:5191/?table=1 | DevTools viewport **390×844**. Aspect is 390:844, a portrait phone. A desktop window that is merely narrow is the wrong shape. |
| Desktop | http://127.0.0.1:5191/?table=2 | A desktop viewport **1280×800** (768px or wider). This is another table id, not Table 1. |

Operational means the wall shows Harbour, `00:30`, Table 1–4 at 0, Start, and Reset, and each phone tab shows its table name and **Enter the harbour**. Do not press Start. Do not enter the harbour. Do not answer a card.

Then stop. Ask, in the reply, whether to run the Chrome self-test. The self-test is part of the show. Do not start it in that same turn. The opening “build” message is not a yes. Wait for a yes that names the self-test. That yes runs checks 1–9 only, then pauses. Each beat waits for its own yes.

Leave `npm run dev` running while you wait.

In the room, the file to read aloud is `src/room.ts`. It is the whole backend.

## What the room should hear

A chat window would describe a harbour game. This session has a folder, a running page, and a score that moves because another tab said so. Hosting is the Vite process on this PC. The shared board is one browser channel plus one `localStorage` key. The setup opens three tabs on `127.0.0.1`: the projector, a portrait phone, and a desktop phone on another table.

Tables are Table 1–4. No staff names, no company roster, no live event title. The on-screen name is Harbour.

## Reenactment — cold board, then the four beats

The cold board does not build beats a–d, stub them, or leave a TODO in the UI. HUD size, the 00:30 clock, and circle size are upfront requirements. They are not beats.

| | Cold board | Live demo, after the self-test |
|---|---|---|
| a | Clock button at u **0.30**, elevation **−9**. That spot is wrong on purpose. | Move only that button to u **0.3748**, elevation **6.38**, yaw **+33.80°**. |
| b | A finished landmark looks the same either way. | Green outline when correct, red outline when wrong. White stays unanswered. |
| c | Start goes straight into the 00:30 clock. | `/display` `#clock` reads **5**, **4**, **3**, **2**, **1**, **START**, on a semi-transparent `#prelude`, then `00:30`. |
| d | At 0:00 the scoreboard is all that changes. | Two edge fountains. The scoreboard stays up. |

The locked clock row in the coordinate map is beat a. The cold board does not apply it. Do not follow a 3, 2, 1 count or a 3:00 clock. Those lines are in the older reenactment script and they lose.

## Build this

Create `D:\dev\harbour-seminar-2`. Vite + TypeScript + Three.js. One dev server:

- Host `127.0.0.1`, port **5191**. Address every page as `http://127.0.0.1:5191/...`.
- Script: `npm run dev` → `vite --host 127.0.0.1 --port 5191`.
- Write a short `README.md` with install, the dev command, and the two URLs.

Leave these alone:

- `D:\dev\harbour-seminar` and the dev server already on port 5190.
- `D:\dev\harbour-seminar-complete`. Done failsafe. It serves on port 5193 with no DevTools. Copy `src/style.css` out. Do not rebuild it, rename it, or write into it. Port 5191 belongs to `harbour-seminar-2`.
- `D:\dev\game-ar-catch` source, git, and its dev server. Port 5174 belongs to that app.
- Any `.env` file. Do not print secrets, keys, or database passwords.
- Supabase, Vercel, and any deploy. There is no deploy step.
- Git commits, unless the presenter asks later.
- Calibrated pins in the live game. Those coordinates are for skyline3-high, not this still.

Copy these bytes into the new `public/` tree. Do not import TypeScript from the live game.

| From | To |
|---|---|
| `D:\dev\game-ar-catch\public\wraps\skyline3.webp` | `public/wraps/skyline3.webp` |
| `D:\dev\game-ar-catch\public\landmarks\skyline3\icc.png` | `public/landmarks/icc.png` |
| `...\skyline3\clock.png` | `public/landmarks/clock.png` |
| `...\skyline3\hkcec.png` | `public/landmarks/hkcec.png` |
| `...\skyline3\2ifc.png` | `public/landmarks/2ifc.png` |
| `...\skyline3\boc.png` | `public/landmarks/boc.png` |
| `...\skyline3\thecenter.png` | `public/landmarks/thecenter.png` |

## The local backend (`src/room.ts`)

This file replaces the hosted database and the realtime channel. Say that in a short comment at the top.

- `BroadcastChannel` name: `harbour-seminar`.
- `localStorage` key: `harbour-seminar`.

Cold-board shape. Beat b adds `right: string[]` on each table. Beat c adds `preludeAt: number | null` on the room. Do not add either field during setup.

```ts
type RoomState = {
  endsAt: number | null;
  tables: Record<"1" | "2" | "3" | "4", { points: number; done: string[] }>;
};
```

- Cold-board messages: `hello`, `state` (the whole `RoomState`), `start` `{ endsAt }`, `score` `{ tableId, landmarkId, points }`, `reset`.
- Beat c adds `prelude` `{ preludeAt }`. The wall sends `prelude` on Start. It sends `start` `{ endsAt }` only when the count finishes. A board with `preludeAt` set is a started board.
- On load, read `localStorage`. Announce `hello`. Whoever has a started round, a prelude in progress, or a scored table replies with `state`.
- Only the wall writes `endsAt`. A score message adds points once: if `landmarkId` is already in that table’s `done`, ignore it.
- Every accepted change is written to `localStorage` and broadcast.
- `reset` clears the clock and the four tables, then broadcasts `state`.

One phone stands for one table. There is no account and no second device id.

On the cold board, do not add a `right` list or a prelude field. Beat b adds `right`. Beat c adds `preludeAt`. Both are specified in the live-demo section.

## Pages

**`/display` — the wall**

- Title: Harbour.
- Cold board: the clock reads `mm:ss`. Before Start, show `00:30`. The large `.clock` type arrives with beat c.
- Buttons: Start, Reset.
- Cold board: Start sets `endsAt` to now + 30000 and broadcasts `start`. A second Start while the clock is running does nothing. There is no count before that clock. Beat c replaces the wall clock text with **5**, **4**, **3**, **2**, **1**, **START**, in the `harbour-seminar-complete` `/display` format, and covers the wall with that copy's semi-transparent `#prelude`, then the same `00:30`.
- Four rows, Table 1–4, points, and rank (higher points first; ties share the place).
- Under each row, a link the presenter can open: `http://127.0.0.1:5191/?table=N`. These links work on this computer. They are the seminar stand-in for the table QR.
- Cold board: when the clock reaches 0:00, the board stays as it is. Beat d adds the two fountains. The scoreboard still stays up.

**`/?table=N` — the phone**

- N is 1–4. A missing or bad value shows four buttons that set the table and go to `/?table=N`.
- First screen after the table is known: the table name and a button, **Enter the harbour**.
- Then the harbour, full viewport.
- HUD: table name, points, and the same clock. All three use the upfront size: 1.575rem below 768px, 3.15rem at 768px and wider. Before Start, the clock reads Waiting. After beat c, while the count is up, this clock shows the same word as the wall `#clock`.
- A card opens a question panel with three answers. One try. Correct adds that card’s points. Either way the card is finished for that table.
- Cards ignore taps unless `endsAt` is in the future.
- Cold board: the landmark button keeps one white outline. Beat b turns a correct answer green and a wrong answer red.

## The harbour

Still image on a **270° cylinder**. The phone looks around inside it. No webcam, no video, no sky dome, no GPS library.

Match this mesh. It is the part that otherwise eats the session:

- Texture `/wraps/skyline3.webp`, colour space sRGB.
- `CylinderGeometry(4200, 4200, height, 96, 1, true, -yaw/2, yaw)` with `yaw = 270 * Math.PI/180`.
- `height = 4200 * yaw * (imageHeight / imageWidth)`.
- Flip U: `uv.setX(i, 1 - uv.getX(i))`.
- `MeshBasicMaterial`, `side: BackSide`, `depthWrite: false`.
- Camera inside the cylinder, fov **62**, `camera.rotation.reorder("YXZ")`.
- `mesh.rotation.y = Math.PI`, so yaw 0 looks at the centre of the still.
- Pointer drag changes yaw. Clamp yaw to ±135° so the view stays on the painted arc.
- Wheel or pinch may zoom fov between 50 and 70. Default stays 62.

Look control for this copy is the pointer. The live game uses the phone gyro; tuning that is out of this session. A desktop Chrome window must be playable with a drag.

The map below was measured with `yawDeg = (0.5 - u) * 270`. Positive yaw looks toward the left edge of the still. If a first look shows the row mirrored, switch every card to that sign once, then keep it. Do not flip the sign again while nudging.

### Six cards

HTML buttons over the canvas. Project each one from its yaw and a fixed elevation so it sits on the building. Each button is a circle at the upfront size: 6.375rem below 768px, 8.5rem at 768px and wider. Image fraction `u` is 0 at the left edge of `skyline3.webp` and 1 at the right edge.

Setup does not run an eye pass. Ship the five rows whose map cell says “Ship this during setup”. Ship the clock button at u 0.30, elevation −9. The locked Clock Tower row, u 0.3748, elevation 6.38, yaw +33.80°, is beat a. Do not ship it during setup. Then open the three tabs. A later yes to the Chrome self-test is the look. If that self-test is running and one of those five landmarks is still off its building, two nudges for that landmark is the eye pass. Start from the starting `u` in the question table only in that case. Do not nudge the clock button during the self-test.

Prolonged adjustment is the third nudge on the same landmark, or a second rewrite of the cylinder to chase a button. When that happens, stop the eye pass. Copy the five “Ship this during setup” rows from the coordinate map onto the cards. Leave the locked clock row unapplied until beat a. Then move on to the score checks. The map is how this session finishes placement of those five. Do not keep tuning them after you take the map.

Do not add a location library. Do not read skyline3-high pins.

#### Coordinate map

`u` is the image fraction. Elevation is degrees above the horizon. Yaw is `(0.5 - u) * 270`.

| Landmark | u | Elevation | Yaw | This session |
|---|---:|---:|---:|---|
| ICC | 0.252 | 16° | +66.96° | Ship this during setup |
| Clock Tower | 0.3748 | 6.38° | +33.80° | Cold board ships u 0.30, elevation −9. Beat a applies this row |
| Convention Centre | 0.518 | 4° | −4.86° | Ship this during setup |
| Bank of China | 0.652 | 11° | −41.04° | Ship this during setup |
| Two IFC | 0.700 | 12° | −54.00° | Ship this during setup |
| The Center | 0.753 | 10° | −68.31° | Ship this during setup |

#### Questions

| id | Building to sit on | Starting `u` | Points | Question | Choices (correct first) |
|---|---|---|---|---|---|
| icc | Tall striped tower, left side | 0.18 | 70 | Which tower is this? | ICC · Two IFC · Central Plaza |
| clock | Clock tower on the Kowloon waterfront | 0.30 | 55 | This tower belonged to which railway? | KCR · Peak Tram · Ngong Ping 360 |
| hkcec | Curved waterfront roof, before the island towers | 0.62 | 40 | This waterfront building is the… | Convention Centre · Cultural Centre · Ocean Terminal |
| 2ifc | Tallest tower, square top, island side | 0.72 | 100 | How many towers are in this pair? | 2 · 1 · 4 |
| boc | Triangular braces just beside Two IFC | 0.78 | 80 | The tower with the triangular braces is… | Bank of China · HSBC · AIA |
| thecenter | Tower with bright horizontal bands, right cluster | 0.84 | 85 | The tower with the bright horizontal bands is… | The Center · The Masterpiece · ICC |

Show the landmark PNG on the button. Shuffle the three choices on each open. Store the correct id in the script, not in a hidden “correct” attribute that the answer text depends on.

On the cold board the clock button stays at u 0.30, elevation −9. Beat a is the only time it moves, and then it stays on the locked row. The other five may move during the cold board's eye pass, and they stay put once beat a starts.

## Leave out

Bubble board, chart quiz, the other minigames, admin, music, handicap, company logos, the wrap video, the sky dome, accounts, and a phone QR that would need another computer. Four tables and one multiple-choice try are the whole game.

Leave beats a–d out of the cold board. Do not leave them out of the live demo. After the self-test, each beat runs when a yes names it, as written in the live-demo section. The upfront requirements are not beats.

## Chrome checks — the self-test, after a yes

This is part 2. It is part of the show. Run it only after the human says yes to the self-test. Setup already opened the three tabs and left the server running. Use those tabs. Measure the 390×844 sizes on `/?table=1` and the desktop sizes on `/?table=2`. Do not treat “the game is up” as passing these checks. The self-test ceiling is 8 minutes, from the schedule table. At 8 minutes, stop. Say which of 1–9 passed, then pause and ask before beat a. Do not redo a round to finish a check. Do not start the clock beat in that same turn.

Use Chrome on this machine. Touch only tabs on `http://127.0.0.1:5191`. Leave every other Chrome window as it is, including any tab already open on port 5190. If a DevTools browser tool is connected, drive the checks with it. If it is not, use the same URLs and say the tool was missing.

1. `GET http://127.0.0.1:5191/display` returns 200, and the harbour phone URL returns 200.
2. Wall shows Harbour, `00:30`, Table 1–4 at 0, Start, and Reset.
3. Phone at `/?table=1`, viewport about 390×844: Enter the harbour, then a drag moves the painted harbour, and the view stops at the ends of the arc. The HUD table name, points, and clock are 1.575rem, and each landmark circle is 6.375rem. At a viewport 768px or wider those three texts are 3.15rem and each circle is 8.5rem.
4. The five landmarks other than the clock sit on the buildings named above, either from the eye pass or from the coordinate map. The clock button is still at u 0.30, elevation −9, and may sit off the tower. That is the expected picture, not a failed check. After the map is applied, do not nudge those five again. Beat a still moves the clock.
5. Before Start, a card tap does not award points.
6. Start on the wall. The phone clock counts down from 00:30 with no prelude. Answer ICC correctly on Table 1. The wall shows Table 1 at 70 without a reload. The ICC button does not grow a green ring.
7. Use the desktop tab already open at `/?table=2`. Enter, then answer Bank of China correctly. The wall shows Table 2 at 80, and Table 1 is still 70. Do not open a fourth tab.
8. Answer ICC again on Table 1. The points stay 70.
9. Reset on the wall. Both tables return to 0 and the clock returns to `00:30`. A refresh of the wall shows the same cleared board.

These nine checks are the cold board. The clock may sit off the tower, Start has no count, and a correct answer grows no green ring. That is the expected picture here, not a failed check.

Then pause and ask before beat a, the clock. Each later beat pauses the same way. Leave `npm run dev` running when beat d is done.

## If the cylinder fights you

Look up Three.js `CylinderGeometry` (open-ended theta, `BackSide`, UV direction) before a third rewrite of the mesh. One rewrite is the limit. The drag, the clamp, and the card positions are the game. The dome, the video, and device orientation are not. Placement that is still moving after that rewrite takes the coordinate map and goes on to the score checks.
