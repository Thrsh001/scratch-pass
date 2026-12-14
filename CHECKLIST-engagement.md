# Scratch Pass — Engagement Features Checklist

Ticket-style breakdown of post-MVP engagement work (Epic 3), continuing the
numbering from [`CHECKLIST.md`](./CHECKLIST.md) (Epics 1–2, SP-1…SP-17).
Statuses: `To Do` / `In Progress` / `Blocked` / `Done`. Design and
rationale live in
[`engagement_features.plan.md`](./engagement_features.plan.md); this file
is the authoritative task list for Epic 3.

Recommended order: SP-18 → SP-19 → SP-17 (deploy, in `CHECKLIST.md`) →
SP-20.

---

## Epic 3 — Engagement features

### SP-18: Region info popup
**Status:** In Progress (SP-18.1, SP-18.2 done; SP-18.3 pending; SP-18.4
next)
**Description:** Clicking a region opens a popup with its name and a
short Wikipedia description; scratching moves to a button inside the
popup (user decision, 2026-11-03). Docked card on wide screens; on
phones a tap opens the same popup as a bottom sheet (user decision,
2026-11-22). Plan section 1.

### SP-18.1: Region description data from Wikipedia
**Status:** Done
**Description:** Offline, developer-run import that turns every region id
in the SVGs into a short description, committed as static JSON. Never
fetched at runtime.
**Acceptance criteria:**
- [x] `python manage.py fetch_region_descriptions` maps ids → Wikidata
      (P297 countries, P300 subdivisions) → English Wikipedia summary,
      standard library only (no new dependency)
- [x] Writes `static/data/descriptions/<CC>.json` per country (the
      country + its subdivisions), each entry with `name`, `extract`,
      `source_url`
- [x] Manual overrides file for ids Wikidata can't match or extracts that
      read badly; overrides win over fetched data
- [x] Command reports unmatched ids instead of failing; coverage noted in
      the ticket when done (target: every country, subdivisions
      best-effort)
- [x] Tests for the id → Wikidata mapping and output shape, with the HTTP
      calls mocked (Wikipedia/Wikidata are external systems)
- [x] README documents how and when to re-run it

**Implementation note (2026-11-22):** coverage is 100%, 242/242 countries
and 402/402 subdivisions (644 entries, ~410 KB across 242 files). Four ids
need overrides in `maps/data/description_overrides.json`: `XK` (Kosovo has
no ISO code on Wikidata), `RU:CR` and `RU:SEV` (non-ISO ids, see SP-13),
and `ES:IB` (the Balearic Islands' Wikidata code differs from the map's).
When several current items share a code, the one with the most sitelinks
wins and the others are logged. Only `CY` hit this, and Cyprus beat the
item for the island. `name` is the map's own `aria-label`, so it keeps
the map's abbreviations (e.g. "Dem. Rep. Congo"). A full run takes about
4 minutes.
**Risks:**
- Wikidata may hold several items with the same ISO code (historic
  entities); the command must prefer current ones and log the rest.

### SP-18.2: Popup / bottom sheet UI
**Status:** Done, except the check on a real phone
**Blocked by:** SP-18.1 for descriptions (the shell can be built first
and show the name only)
**Acceptance criteria:**
- [x] Click (existing tap-vs-drag threshold) opens the popup instead of
      toggling; panning unaffected
- [x] Phone interaction implemented as decided in plan open question 1
      (tap behaviour + layout; recommended: bottom sheet) — decide
      before starting the mobile part
- [x] Shows the name (from `aria-label`), the extract, "Read more on
      Wikipedia" link and a CC BY-SA attribution line
- [x] Plain region → "Scratch it" / "Un-scratch" button with
      `aria-pressed`; scratching updates the map, counter and server
      exactly as clicking did before
- [x] Country with a drill-down → "Explore regions" button instead of
      scratch; inside a drill-down, subdivisions get the scratch button
- [x] Description JSON lazy-loaded per country on first open, cached for
      the session; missing description → name only, no error
- [x] Docked card on wide screens; narrow-screen layout per open
      question 1, from the same element via a CSS media query
- [x] Non-modal: clicking another region swaps content; close button,
      clicking empty map, or `Esc` closes it
- [x] The region the popup describes stays highlighted while it's open
      (countries and drill-down regions alike), and only that one
- [x] Emoji flag before the title: the country's own flag, and for now
      the country's flag on its regions too (region flags: SP-18.4)
- [x] Keyboard: `Enter`/`Space` on a region opens it and moves focus
      inside; closing returns focus to the region
- [x] Slide-in animates `transform` only; no slide under
      `prefers-reduced-motion: reduce`
- [x] Touch targets sized for touch, no horizontal overflow on a phone
- [ ] Verified in a browser on desktop and on a phone (desktop + emulated
      phone done; real phone pending)
**Implementation note (2026-11-22):** phone decision: tap opens the
popup as a bottom sheet (user). The title uses the map's `aria-label`
(user, 2026-11-22). The wide-screen card docks on the left, clear of the
bottom-right "Return to world view" button. On phones that button hides
while the sheet is open. The map area is also padded by the sheet's
height, because otherwise the sheet covers the lower half of the
letterboxed map, often including the region just tapped. Choosing
"Explore regions" from the keyboard moves focus to the drill-down's
first region. Verified in headless Chrome (desktop 1280×800 and a
390×844 touch phone viewport, both motion settings). It still needs a
check on a real phone.
**Fix (2026-12-14):** the opened region lost its highlight as soon as
the pointer left it, because only `:hover`/`:focus-visible` styled it.
The panel now puts an `.is-selected` class (the same shade as hover)
on its region and moves it when the content swaps. Closing the panel,
`Esc`, "Explore regions" and returning to world view all clear it.
Verified in headless Chrome for countries (world view) and Italy's
regions.
**Risks:**
- Scratching now takes two clicks instead of one — see SP-18.3 for
  phones.

### SP-18.3: Long-press quick scratch *(Pending decision)*
**Status:** To Do — now relevant: a tap opens the popup on phones
(decided 2026-11-22). Whether to build it is still open (plan open
question 1).
**Description:** Long-press (~500 ms, no movement) on a region toggles it
directly without opening the popup, so filling in many regions stays
fast.
**Acceptance criteria:**
- [ ] Long-press toggles; a press that moves past the tap threshold or
      gets a second finger is cancelled
- [ ] Long-press doesn't trigger the browser's context menu or text
      selection on mobile
- [ ] Brief visual feedback on toggle (reduced-motion aware)
- [ ] Verified on a phone

### SP-18.4: Region flags
**Status:** To Do — next up (user, 2026-12-14)
**Blocked by:** SP-18.2's emoji flags (done)
**Description:** Each subdivision shows its own flag in the popup instead
of its country's. Countries keep the emoji flags SP-18.2 added. Regions
that have a flag emoji use it. That is only `GB:ENG`, `GB:SCT` and
`GB:WLS` (Unicode tag sequences). Every other region gets an SVG from
Wikimedia Commons, downloaded once by an offline, developer-run import
like SP-18.1 and committed. Nothing is fetched at runtime. Re-run only
when a map gains regions or flags change.
**Acceptance criteria:**
- [ ] `python manage.py fetch_region_flags` reuses SP-18.1's id →
      Wikidata mapping (and its overrides), reads each subdivision's
      flag image (P41) and downloads the SVG, standard library only
- [ ] Writes `static/flags/<CC>/<SUBDIV>.svg` plus a per-country
      manifest (e.g. `static/data/flags/<CC>.json`) with each file's
      licence, author and Commons source URL
- [ ] Skips and reports regions with no P41 and files over a size cap
      (start at ~50 KB; coats of arms can be 100 KB+), so they fall back
      to the country emoji. Reports total size added
- [ ] Overrides file for wrong or missing flags; overrides win
- [ ] Popup shows the region SVG in place of the emoji (fixed size, same
      height as the emoji, `alt=""` since the name follows). The three
      UK emoji regions skip the image. Missing manifest or file → country
      emoji, no error
- [ ] Manifest lazy-loaded per country and cached, like descriptions
- [ ] Credit line in the popup when a file's licence requires
      attribution (CC BY / BY-SA); public-domain files show none
- [ ] Tests for the P41 lookup, size cap, skip reporting and manifest
      shape, with HTTP mocked
- [ ] README documents how and when to re-run it; coverage noted here
      when done
- [ ] Verified in a browser (desktop + phone), including a fallback
      region
**Risks:**
- Repo size: ~400 SVGs could add several MB without the cap.
- Licences vary per file; the manifest must keep attribution accurate.
- Northern Ireland (`GB:NIR`) has no official flag: expect a fallback.

### SP-19: Achievements stage 1 — computed badges
**Status:** To Do
**Description:** Badges derived purely from `visited_regions`
(milestones, continents, completing a drill-down country, curated
groupings). Computed on request, no new tables; un-scratching can remove
a badge (user decision, 2026-11-03). Plan section 2.

### SP-19.1: Continent data + server-side "effectively visited"
**Status:** To Do
**Acceptance criteria:**
- [ ] Committed country → continent mapping from Natural Earth's
      `CONTINENT` field; every country id in `world.svg` has an entry
      (test enforces it)
- [ ] Python helper for effectively visited countries (stored directly
      or via any subdivision), matching `map.js`'s
      `isEffectivelyVisited`
- [ ] Tests cover direct, subdivision-only and mixed cases

### SP-19.2: Badge definitions + achievements API
**Status:** To Do
**Blocked by:** SP-19.1
**Acceptance criteria:**
- [ ] Badge definitions in `maps/achievements.py`: id, name, description,
      emoji icon, rule returning `(current, target)`
- [ ] Initial set agreed with the user before implementing (draft in plan
      section 2)
- [ ] `GET /api/me/achievements/` → all badges with `earned` and
      progress; 401 when logged out, like the other `api/me/` endpoints
- [ ] Toggle response gains an additive `earned` list of badge ids;
      `visited` unchanged
- [ ] Tests per badge kind, including un-scratching removing a badge;
      no N+1 queries (one profile read per request)

### SP-19.3: Achievements UI
**Status:** To Do
**Blocked by:** SP-19.2
**Acceptance criteria:**
- [ ] Achievements panel opened from the header: earned first, locked
      greyed out with progress ("7 / 10")
- [ ] "New badge!" toast when a toggle earns one (diff of `earned`);
      reduced-motion aware
- [ ] Works on a phone (panel fits, tap targets sized for touch)
- [ ] Verified in a browser

### SP-20: Achievements stage 2 — sights & quests (honour system)
**Status:** To Do
**Description:** Users mark individual sights as visited ("I've been
here", no verification — user decision, 2026-11-03), but only once the
sight's region is scratched (user decision, 2026-11-03); curated quests
(sets of sights) award badges. Plan section 3.

### SP-20.1: Sight model + UNESCO import
**Status:** To Do
**Acceptance criteria:**
- [ ] `Sight` model (slug, name, `region_id` `CharField(max_length=16)`
      indexed, lat/lng, description, Wikipedia URL, Wikidata id),
      registered in admin
- [ ] Migration is additive only
- [ ] Management command imports UNESCO World Heritage Sites from
      Wikidata; region assigned at country level, subdivision
      best-effort via the "located in" chain; re-running updates
      rather than duplicates
- [ ] Every imported `region_id` passes the existing region allowlist
      (sights outside known regions are skipped and reported)
- [ ] Tests with HTTP mocked

### SP-20.2: Sight check-ins in the popup
**Status:** To Do
**Blocked by:** SP-18.2, SP-20.1
**Acceptance criteria:**
- [ ] `SightVisit` model (user + sight FKs indexed, unique together,
      `created_at`)
- [ ] `POST /api/me/sights/<slug>/toggle/` — CSRF-protected, unknown slug
      → 404, returns the full list of visited sight slugs; idempotent
      for repeated requests in the same direction
- [ ] Checking a sight whose region isn't scratched is rejected by the
      server (country-level sights in drill-down countries: any of the
      country's regions scratched counts); un-checking always allowed
- [ ] Popup shows a "Sights here" list with "I've been here" checkboxes,
      disabled with a "Scratch this region first" hint until the region
      is scratched
- [ ] Un-scratching a region keeps its check-ins stored but uncounted
      (quest progress, popup) until it's scratched again (user decision,
      2026-11-03)
- [ ] Persistence logic in model methods/services, view stays thin
- [ ] Tests for the toggle, the scratched-region rule and validation
- [ ] Verified in a browser

### SP-20.3: Quests
**Status:** To Do
**Blocked by:** SP-20.2
**Acceptance criteria:**
- [ ] `Quest` model (slug, name, description, emoji icon, M2M to
      `Sight`), curated in admin
- [ ] Completed quests show up as badges in the achievements API and
      panel alongside stage 1 badges, with progress ("3 / 7 sights")
- [ ] A few starter quests seeded (data migration or fixture, reversible)
- [ ] Achievements endpoint stays query-bounded with quests
      (`prefetch_related`, no per-quest queries)
- [ ] Verified in a browser

### SP-20.4: Sight markers on the map *(Optional)*
**Status:** To Do — only if the popup list proves insufficient (plan open
question 2)
**Acceptance criteria:**
- [ ] Markers shown only above a zoom level, so ~1,200 points never
      render at once
- [ ] Marker tap opens the region popup scrolled to that sight
- [ ] Map pan/zoom stays smooth on a phone

---

## Parked

- **User photos** — "maybe, in the future" (user, 2026-11-03). Design
  notes in plan section 4; no tickets until it's picked up.
