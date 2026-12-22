# CLAUDE.md — Classroom Agenda (Public Site) Operating Instructions

This is Tom's **public-facing** student site — a GitHub Pages site built
from the private `tklett/curriculum` repo, which is where all the real
planning, corrections, and teacher-only notes live. This repo only ever
holds the clean, student-safe version of that content.

**This repo is never the source of truth.** If something here disagrees
with `tklett/curriculum`, the private repo wins — this site just hasn't
been resynced yet.

## 1. What this site is for

Two jobs, one per course page:

1. **"Next Class"** — a pinned box at the top of each course page showing
   the plan for the upcoming class day. This replaces Tom writing five
   agendas on his whiteboard every morning. It must go up **before**
   school starts, not after — timing matters here in a way it doesn't
   for the archive below.
2. **The week/day archive** — what actually happened, reverse-
   chronological, grouped by week. The point is so a student who missed
   a day (or wants to find a journal prompt again) can look it up
   without asking Tom directly.

## 2. The curation rule — the only thing that really matters here

A public page only ever gets:
- what activities ran (or are planned to run)
- verbatim prompts students were already given (journal questions, exit
  tickets, discussion prompts)

It **never** gets anything from the private repo's other layers:
teacher rationale, "actual vs. planned" corrections, open items, quiz
answer keys, or internal debates about pacing/sequencing. Keep this
mechanical, not a judgment call per entry — that's what makes minimal
intervention from Tom safe.

**When Tom has already posted full directions to Google Classroom**
(added 2026-12-14, per Tom — he found the site getting too wordy,
Senior Capstone especially), keep the entry to one line pointing
there instead of reproducing the directions: `Work on Ikigai: see
directions on Google Classroom.` This applies to assignment
instructions, checklists, and similar — content students already have
live access to elsewhere. It does NOT apply to verbatim prompts that
have no other home for a student to reference (journal questions, exit
tickets, discussion prompts) — those still get quoted in full, same as
always. When in doubt, a short activity name/description on its own
(no Classroom pointer) is fine too, matching how brief entries already
looked before a given day grew a long gclass post.

## 3. The two update triggers (piggyback workflow)

Both of these ride on conversations that already happen in the private
`tklett/curriculum` repo's session — Tom doesn't do anything extra to
trigger either one.

**A. When Tom gives a next-day (or same-day) plan** — the same kind of
message that updates the private repo's `agenda-log.md` "planned"
entries — also update this repo's **"Next Class"** box for each course
mentioned, replacing whatever was there before. Label stays "Plan — not
yet confirmed."

**Prefer `daily-notes/YYYY-MM-DD.md` over the conversation thread when
both exist for that date.** Tom builds these directly in the private
repo — sometimes ahead of the actual date, sometimes updated mid-day
from a different device — without necessarily walking through the plan
in this conversation first. It's usually the richer, more complete
version of "what's happening that day" across all five courses, so
when a matching `daily-notes` file exists for the date in question,
pull each course's Next Class box from there rather than from whatever
partial version came up in conversation. Fall back to what's been
discussed in the thread only when no `daily-notes` file exists for that
date, or Tom says the file is stale/wrong. Still apply the curation
rule as normal — activities and verbatim prompts only, nothing else
Deckset-flavored (speaker notes, timing, rationale) makes it across.

**B. When Tom reports what actually happened** — the same message that
produces the private repo's `agenda-log.md` "Actual" entry — fold that
day into the correct course page's **current week's `<details>` block**
(create a new week block if it's a new calendar week), in the right
place for reverse-chronological order (newest day first within the
week, newest week first on the page). The "Next Class" box then either
clears to the placeholder or gets overwritten by whatever's given for
the day after.

If a day's actual delivery differs from what was in "Next Class,"
publish the actual version — don't leave the stale plan sitting in the
archive.

## 4. Structure

```
_config.yml                     — site title, description (shows in footer)
_includes/footer.html           — overrides minima's default footer (removes
                                   the duplicate title Jekyll normally repeats)
index.md                        — homepage: current term's course pages
                                   linked inline, past terms linked one
                                   line each under "Past Semesters" —
                                   see §5
terms/<term>/                   — one folder per term (e.g. 2026-fall,
                                   2027-spring)
  index.md                        — past-term landing page (5 course
                                     links) — only needed once a term
                                     has ended; see §5
  ai-literacy.md
  ap-lang-dmacc-comp.md
  dystopian-lit.md
  senior-capstone.md
  computer-science.md
```

Each course page's shape, top to bottom:
```
# <Course> — Agenda

[← Back to all classes](../../index.html)

## Next Class
*Plan — not yet confirmed...*
- ...

---

<details markdown="1" open>
<summary><strong>Week N (dates)</strong></summary>

### Weekday, Month Day
- activities
  > verbatim prompt, as a blockquote

</details>

<details markdown="1">
<summary><strong>Week N-1 (dates)</strong></summary>
...
</details>
```

**Collapsible weeks:** every week is a `<details markdown="1">` block.
Exactly one is ever `open` at a time — the most recent week. When a new
week starts, add `open` to its block and remove it from the previous
one.

**Kramdown gotcha:** any run of 2+ underscores or asterisks in a
prompt's text (e.g. a fill-in-the-blank "___") will get parsed as
markdown emphasis and silently italicize a chunk of the sentence.
Escape them (`\_\_\_`) before publishing.

## 5. Archiving by term

When a term ends, **don't move or delete anything.** History stays
genuinely reachable from the live site, not just by direct URL —
revised 2026-12-22 from the original "unlinked, reachable by URL only"
approach once Tom asked for past terms to actually be browsable.

**Structure:**
- `index.md` (the homepage) has two sections: the **current term**,
  inline, one link per course (this is what students use daily, so it
  stays one click away) — and **Past Semesters** below it, one line
  per past term linking to that term's own landing page (not one line
  per course — keeps the homepage from growing by 5 links every
  term).
- Each past term gets a landing page at `terms/<term>/index.md` — a
  short page with just that term's 5 course links. Create this when
  the term ends (it doesn't need to exist while the term is current,
  since the homepage already links each course page directly during
  that term).

**When a new term starts:**
1. Create `terms/<new-term>/` with fresh course pages (empty "Next
   Class" placeholder, no archive yet — see existing pages for shape).
   A course that's a direct continuation of a prior-term course (e.g.
   DMACC's ENG 105 → ENG 106, Comp I → Comp II) still gets a **new**
   page here, not an edit to the old term's page — same course, new
   term's file, matching how every other continuing course works.
2. Update `index.md`: move the just-ended term's 5 inline links into
   a one-line "Past Semesters" entry pointing at
   `terms/<that-term>/index.md`-style landing page you also create
   now (step 3), then replace the "current term" section with the new
   term's 5 links.
3. Create `terms/<just-ended-term>/index.md` (the landing page
   described above).
4. **Update `header_pages` in `_config.yml` to the new term's 5 source
   paths.** The minima theme auto-builds a top-of-site nav from every
   page that has a `title`, which fills up with every term's pages at
   once — discovered 2026-12-22, and **front-matter `nav_exclude:
   true` does NOT fix this**: tried it first, confirmed by building
   the site locally and reading the installed minima 2.5.2 gem's own
   `header.html` that this theme version has no such feature at all,
   it's entirely ignored. The actual (and only) mechanism this
   header.html reads is `site.header_pages` in `_config.yml` — when
   set, it replaces the "every page with a title" default with
   exactly that list, in that order. Set it to the new term's 5
   `.md` source paths (not the built `.html` paths), e.g.:
   ```yaml
   header_pages:
     - terms/2027-spring/ai-literacy.md
     - terms/2027-spring/ap-lang-dmacc-comp.md
     - terms/2027-spring/dystopian-lit.md
     - terms/2027-spring/senior-capstone.md
     - terms/2027-spring/computer-science.md
   ```
   No per-page front matter is needed on any page, past or current —
   don't add `nav_exclude` anywhere, it's dead weight that does
   nothing in this theme version. **Before trusting any nav change
   without GitHub Pages' build delay**, verify locally: `bundle
   install` then `bundle exec jekyll build --destination /tmp/out`,
   then check `/tmp/out/index.html`'s `<div class="trigger">` for the
   actual rendered links.
5. **Update `display.html`'s `COURSES` array** — its five `url` fields
   are hardcoded to the current term's path and don't update
   themselves. Easy to miss since the homepage and course pages all
   work fine without this step; only the classroom kiosk display
   breaks (it'll keep fetching the old term's now-frozen pages).
6. Site title in `_config.yml` stays term-neutral ("Classroom
   Agenda") — don't reintroduce a term name there; it was changed
   2026-12-22 specifically so it wouldn't need touching every term.

## 6. Classroom display (`display.html`)

A separate, schedule-aware kiosk page for the classroom Chromebook —
not linked from the student-facing nav (no `title` in its front
matter, `layout: null`). It fetches all five course pages client-side,
pulls their `#next-class` section (a stable heading id — see the
"Kramdown gotcha" note below on why the heading text itself must stay
plain `## Next Class`, with the date/note as body text underneath, not
in the heading), and shows whichever course's bell-schedule period is
currently active, full-screen. Outside class periods it falls back to
a slow rotation through all five as a "Coming Up Today" idle screen.

The bell schedule (two variants — Wed runs shorter periods) is hardcoded
in `display.html`'s `SCHEDULE` object. **If the bell schedule changes,
update it there** — it has no other source of truth.

**One-off adjusted schedules** (assembly, testing, early dismissal, etc.)
use a separate `SCHEDULE_OVERRIDE` object right below `SCHEDULE` — a
single date plus that day's actual periods, checked first and falling
back to the normal `SCHEDULE` when the date doesn't match today. This
doesn't touch the permanent schedule. Update `SCHEDULE_OVERRIDE` (or
just let it go stale — it's a no-op on any other date) each time Tom
gives an adjusted day's times; he prefers this day-by-day rather than
getting the whole week's adjustments up front, since disruptions
(weather, etc.) can change things before a later day arrives.

Content re-fetches every 5 minutes, so editing a "Next Class" box
reaches the display within that window without touching the Chromebook.
Load `display.html`'s URL in Chrome kiosk mode (`chrome --kiosk <url>`,
or Chrome OS's own kiosk-app setup) so it runs full-screen with no
browser chrome.

**Text sizing** uses `clamp()` against `vmin`, tuned against a real
device's measured viewport (a rotated portrait monitor reporting
830×1476 CSS pixels) — see the classroom Chromebook's diagnostic
readout (bottom-left corner of the page) if sizing ever needs
retuning for a different screen. **If a day's content is long enough
to overflow the screen at that size**, `fitToScreen()` shrinks the
whole content block via Chrome's `zoom` property (safe here since this
only ever runs in Chrome) rather than letting it clip — it only ever
shrinks, never enlarges past the CSS-defined size.

## 7. Site settings

- Pull requests and Issues are disabled (Settings → General → Features)
  — this repo has no collaboration workflow, so leaving them on just
  invites spam.
- Jekyll theme: `minima`, left plain on purpose — this site is for fast
  lookup on a phone, not visual polish. Don't add styling/theme changes
  unless Tom asks.
