# Volleyball Practice Planner

A practice planner for volleyball coaches: season calendar, daily clock-timed practice plans, a drill library,
lineups and rotations, and player handouts, built around Gold Medal Squared principles. It is one
self-contained page (`index.html`, no build step) that saves everything on the device and works offline once loaded.

## Features

- **Schedule**: drag a `.csv` file or a photo of the printed schedule onto the Schedule or Calendar tab (or choose
  one, or take a photo on an iPad); `.xlsx`, `.ics` and pasted text work too. Photos are read in the browser with
  Tesseract.js (loaded from a CDN, so it needs a connection); in the published Claude version, Claude reads them. Either way you review events before adding them.
  Reading `.xlsx` loads SheetJS from a CDN, so that one step needs a connection.
- **Season calendar** (opens first): tryouts (3 days from Aug 16, 2027 by default), a practice every weekday
  without a game, and a Sunday practice before each Monday game. Every practice is pre-filled with what it
  will cover (tryout evaluations, then system installs and reviews, match prep the day before a game, fixes
  after a game). Tap a day to change it, add items or notes, add or remove a game, or change the dates in
  Season settings.
- **Drill bank**: about 65 built-in drills plus 191 drills summarized from the free posts on
  [The Art of Coaching Volleyball](https://www.theartofcoachingvolleyball.com/category/drill/). Each of those credits the coach
  and links to the original post for the full write-up and video. Filter by "Art of Coaching" or search by name, coach or purpose.
- **Scouting reports** (Scouting tab): one report per opponent with their systems, players to know, rotation notes,
  serve-target zones and your game plan. Print it or download it for Word. Game days on the calendar link to the report.
- **Word export** (Word export tab): one editable .docx with any mix of program, calendar, practice plans, handouts,
  toolbox, athlete cards, scouting reports, video feedback and the drill bank.
- **Video review** (Video tab): pick a player, add a clip, mark the rep, and get feedback on still frames from it
  (in the Claude version of the planner). Fixes can be added to the player's tip card. On this site, clips are kept
  in this browser only.
- **Coaching toolbox** (Toolbox tab): philosophy and practice notes, skill cues with "what you see → what to say" fixes,
  systems, a season guide that adds a "Season guide" topic to calendar practices, sample practice plans, and tip cards
  for each athlete. Position handouts (setter, outside, middle, opposite, libero, DS) are on the Handouts tab.
  The coaching content comes from a private toolbox file that is not in this repository; load it on the Toolbox tab.
- **Practice builder**: tap a calendar day, then **Change drills**. Search or filter the drill bank (favorites,
  pre-practice reps, or a skill), tap a drill to add it, drag ⠿ to reorder, set minutes, add a team talk, or press
  Space on a drill for a similar one. The pre-practice list (footwork and ball-control reps) has its own reps and
  minutes; **Save this as my usual** makes it the default for new plans. Mark who is at practice.
- **View my practice**: the printable practice-plan sheet: title and date, a quote, pre-practice reps, today's
  athletes, and numbered drills in two columns, each with its bullets and a court diagram (score sheets for Seven
  Ball and 1:2:1). Print it, download it as a page to print, or download it for Word in the same layout.
- **Handouts**: perimeter, middle-middle and rotational defense (base and each attack), serve receive by
  rotation with rules, setter calls and plays, and setter hand signals. Type player names, edit any text, and
  drag players or a coverage area's handle on the court. Download one handout or all of them for Word,
  diagrams included.
- **Lineup**: drop a roster file (`.csv`, `.xlsx`, `.txt`) or paste names, then drag them into the 2×3 grid
  (setter 1, outside 2, middle 3, right side 4, outside 5, middle 6) and a libero spot. Pick rotation 1–6 and
  players move to their zones. The court shows serve receive, offense and defense for each rotation; drag
  players to adjust. In serve receive a player can't be dragged into an overlap. Download all six rotations
  in all three modes for Word.
- **Changing drills**: on a practice plan, click a drill and press Space for another similar drill, or pick any
  drill from "Replace with".
- **Feed it what happened**: after a match the next practice asks for a debrief; after a practice, mark what
  got better or still needs work and leave notes. Both carry into the next plans and the calendar.
- **Daily plan**: reads the date against the schedule (preseason install, training day, day before a
  match, first practice after a match) and builds a clock-timed plan. Each block says why it is there.
- **Drills**: each has a purpose, what it should improve, how to run and score it, and a link
  (a video search by default; paste your own link to replace it). Mark drills "Run every day",
  "Worked great", "Did not work well" or "Never run again", and add your own.
- **Systems**: serve receive, offense, defense, blocking, coverage and more, tracked from
  "Not started" to "Match ready" and scheduled into install days.
- **Match debrief**: the first practice after a match asks how it went and sets the focus from the answers.
- **Program**: questions about what the team runs and how closely to follow Gold Medal Squared
  principles; periodic check-in questions tune later plans.
- **Season**: minutes trained per skill, debriefs and past plans.

## Using it on an iPad

The planner needs to be served from a web address once; after that it works offline.

1. Turn on **GitHub Pages**: repository Settings → Pages → "Deploy from a branch", choose `main` and `/ (root)`.
2. Open the address (`https://troyce-dev.github.io/volleyplanner/`) in Safari on the iPad.
3. Tap **Share → Add to Home Screen** and launch it from the home screen.

Plans, drills, schedule, lineup and handouts are stored in the browser on that device.

## Files

- `index.html` — the whole planner (HTML, CSS and JavaScript).
- `sw.js` — offline cache.
- `manifest.webmanifest`, `icons/` — home-screen app icon and name.

## Development

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```
