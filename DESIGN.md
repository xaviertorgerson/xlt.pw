---
version: alpha
name: xlt.pw
description: Xavier Torgerson's personal site and résumé. Graph paper, one green, and small drawings of the things he built.
colors:
  light:
    canvas: "#f4f5f1"
    surface: "#fbfbf8"
    ink: "#16181d"
    ink-muted: "#555a61"
    hairline: "#dcdfd6"
    primary: "#087f5b"
    on-primary: "#ffffff"
    grid: "rgba(22, 24, 29, 0.09)"
  dark:
    canvas: "#111317"
    surface: "#171a1f"
    ink: "#e9eae6"
    ink-muted: "#a3a7ae"
    hairline: "#2a2e35"
    primary: "#7fd1ae"
    on-primary: "#0b2a1f"
    grid: "rgba(233, 234, 230, 0.08)"
  mark: "#2c5a4c"
  on-mark: "#f4f5f1"
  print-ink: "#16181d"
  print-band: "#f0f7f3"
  print-paper: "#ffffff"
typography:
  display:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 5.6rem
    fontWeight: 650
    lineHeight: 0.95
    letterSpacing: -0.035em
  page-title:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 3.75rem
    fontWeight: 650
    lineHeight: 1.05
    letterSpacing: -0.03em
  case-title:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1.875rem
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.02em
  heading:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1.5rem
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.015em
  title:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1.25rem
    fontWeight: 550
    lineHeight: 1.3
    letterSpacing: -0.01em
  lead:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1.1875rem
    fontWeight: 400
    lineHeight: 1.65
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.65
  small:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.6
  button:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.2
  caption:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  print-name:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -0.02em
  print-title:
    fontFamily: "Funnel Display, ui-sans-serif, system-ui, sans-serif"
    fontSize: 16.5px
    fontWeight: 600
    lineHeight: 1.2
  print-body:
    fontFamily: "Inter, Helvetica Neue, Arial, sans-serif"
    fontSize: 13.33px
    fontWeight: 400
    lineHeight: 1.34
rounded:
  xs: 3px
  sm: 6px
  md: 10px
  full: 999px
spacing:
  "1": 0.25rem
  "2": 0.5rem
  "3": 0.75rem
  "4": 1rem
  "5": 1.5rem
  "6": 2rem
  "7": 3rem
  "8": 4.5rem
  "9": 6rem
  measure: 40rem
  wide: 66rem
  dot-grid: 22px
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease
  robot-run:
    duration: 9000ms
    delay: 600ms
    timingFunction: linear
components:
  page:
    backgroundColor: "{colors.light.canvas}"
    textColor: "{colors.light.ink}"
    typography: "{typography.body}"
  page-dark:
    backgroundColor: "{colors.dark.canvas}"
    textColor: "{colors.dark.ink}"
    typography: "{typography.body}"
  page-meta:
    backgroundColor: "{colors.light.canvas}"
    textColor: "{colors.light.ink-muted}"
    typography: "{typography.caption}"
  page-meta-dark:
    backgroundColor: "{colors.dark.canvas}"
    textColor: "{colors.dark.ink-muted}"
    typography: "{typography.caption}"
  link-on-canvas:
    backgroundColor: "{colors.light.canvas}"
    textColor: "{colors.light.primary}"
    typography: "{typography.body}"
  link-on-canvas-dark:
    backgroundColor: "{colors.dark.canvas}"
    textColor: "{colors.dark.primary}"
    typography: "{typography.body}"
  hero-grid:
    backgroundColor: "{colors.light.grid}"
    size: 22px
  hero-grid-dark:
    backgroundColor: "{colors.dark.grid}"
    size: 22px
  divider:
    backgroundColor: "{colors.light.hairline}"
    height: 1px
  divider-dark:
    backgroundColor: "{colors.dark.hairline}"
    height: 1px
  work-card-dark:
    backgroundColor: "{colors.dark.surface}"
    textColor: "{colors.dark.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
  resume-band:
    backgroundColor: "{colors.print-band}"
    textColor: "{colors.print-ink}"
    typography: "{typography.print-name}"
    padding: 0.35in 0.65in 12pt
  resume-title:
    backgroundColor: "{colors.print-band}"
    textColor: "{colors.light.primary}"
    typography: "{typography.print-title}"
  resume-body:
    backgroundColor: "{colors.print-paper}"
    textColor: "{colors.print-ink}"
    typography: "{typography.print-body}"
  link:
    textColor: "{colors.light.primary}"
    typography: "{typography.body}"
  nav-link:
    textColor: "{colors.light.ink-muted}"
    typography: "{typography.body}"
    height: 44px
  section-label:
    textColor: "{colors.light.ink}"
    typography: "{typography.heading}"
    padding: 0.75rem
  work-card:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
    padding: 1.5rem
  index-row:
    textColor: "{colors.light.ink}"
    typography: "{typography.title}"
    padding: 0.75rem
  status-dot:
    textColor: "{colors.light.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    size: 0.6rem
  log-row:
    textColor: "{colors.light.ink}"
    typography: "{typography.title}"
    padding: 0.75rem
  button-primary:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: 0 1.5rem
    height: 44px
  button-primary-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    height: 44px
  cta-panel:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.ink}"
    typography: "{typography.lead}"
    rounded: "{rounded.md}"
    padding: 2rem
  favicon:
    backgroundColor: "{colors.mark}"
    textColor: "{colors.on-mark}"
    rounded: 7px
    size: 32px
---

# xlt.pw

`style.css` is built on these tokens. Change a value here and there together; a value that is not a token is a bug.
What the words say is in `STORY.md`. Run `npx @google/design.md lint DESIGN.md` after an edit.

## Overview

A lab notebook more than a portfolio. The canvas is warm off-white paper with a faint dot grid at the top of the home
page, and beside the name runs a line-following course with one small green robot that drives it once and stops. That
course is the only drawing that is about Xavier; every other drawing is of a thing he built (a pivot grid, a book, a
branch graph, a search box), drawn in thin strokes in the muted ink with one green mark.

There is one color with a job: green, for links, status and the one button. Everything else is ink on paper. The site
reads the same on a phone, where it is most often opened from a LinkedIn or GitHub link, as on a desktop.

**What makes it this site and not a template:**
- The graph paper and the line-following course on the home page, and only there.
- Each section has its own shape: Work is cards with drawings, Projects is an index with status dots, Writing is a log
  with dates down the left.
- Three faces, each with one job: Funnel Display names things, Inter is what you read, JetBrains Mono is for small facts
  (dates, statuses, counts).
- Paper by default and dark when the reader's computer is. No toggle.

## Colors

### Roles
- **Canvas** (`{colors.light.canvas}` #f4f5f1): the page. Warm, never pure white.
- **Surface** (`{colors.light.surface}` #fbfbf8): cards and the closing panel. One step lighter than the canvas, with a
  hairline border; no shadow.
- **Ink** (`{colors.light.ink}` #16181d): headings, body, the course, section rules.
- **Ink muted** (`{colors.light.ink-muted}` #555a61): descriptions, meta, nav, the drawings.
- **Hairline** (`{colors.light.hairline}` #dcdfd6): rules between rows and around cards.
- **Primary** (`{colors.light.primary}` #087f5b): links, status dots, the robot, the one filled button, the focus ring.
- **Mark** (`{colors.mark}` #2c5a4c): the favicon square only. It is the primary's hue at lower saturation, so it holds
  at 16 px.

### Contrast (checked 2026-12-18)
| Pair | Light | Dark |
|---|---|---|
| Ink on canvas | 16.2 | 15.4 |
| Ink muted on canvas | 6.4 | 7.7 |
| Primary on canvas | 4.6 | 10.3 |
| Primary on surface | 4.8 | 9.7 |
| On-primary on primary (button) | 5.0 | 8.5 |

Every text pair passes WCAG AA. Primary on canvas is the tightest: do not lighten it, and do not put green text on any
tinted fill.

### The résumé
The PDF (`resume/xavier-torgerson-resume.pdf`) is the same system on Letter paper: the name and title on a pale green
band (`{colors.print-band}` #f0f7f3) with a green rule under it, section names in green, 3.4pt green dots for bullets,
and green for the few numbers that matter. Body is Inter at 10pt/1.34, names are Funnel Display, and contact sits
right-aligned in the band. The green title on the band is 4.6:1, just over the floor: don't lighten either.

Printing `/resume/` from a browser gives a plainer one-page version with no band, where links turn to ink.

## Typography

| Token | Size | Weight | Use |
|---|---|---|---|
| `display` | clamp(3rem, 9vw, 5.6rem) | 650 | The name on the home page, nowhere else |
| `page-title` | clamp(2.5rem, 7vw, 3.75rem) | 650 | One per page: About, Work, a post |
| `case-title` | 30px | 600 | A case study's title on /work/ |
| `heading` | 24px | 600 | Section labels, h2 on a page |
| `title` | 20px | 550 | A card, an index row, a log entry |
| `lead` | 19px | 400 | The opening paragraph and the closing panel |
| `body` | 17px | 400 | Everything else you read, at 1.65 |
| `small` | 15px | 400 | Descriptions under a name, footer |
| `caption` | 12px mono | 400 | Dates, statuses, counts, the links row. Never smaller |

- Display type is pulled tight (-0.035em at the largest size, -0.01em at `title`). Body is not tracked.
- Inter is self-hosted at 400, 400 italic, 500 and 600; JetBrains Mono at 400 and 500; Funnel Display as one variable
  file. Weights that are not loaded are not used.
- Mono is for facts a reader scans, not for sentences.
- Line length stays near 40rem (about 70 characters) on every page but the home page, which widens to 66rem for the
  cards.

## Layout

- **Base unit** 4px. Spacing tokens run 4, 8, 12, 16, 24, 32, 48, 72, 96 px.
- **Widths:** `measure` 40rem for reading pages; `wide` 66rem for the home page. Gutters are 1.25rem a side.
- **Home:** the opening (name, two sentences, the links row) beside the course, then Work, Projects, Writing, then the
  closing panel. Sections are 72px apart.
- **Section label:** the name at left, one link or count at right in mono, a 1px ink rule under both.
- **Work:** three cards in a row on a desktop, one on a phone.
- **Projects:** an index in two columns on the home page and one on /projects/; each row is a name, a status, and one
  line under it.
- **Writing:** a log with the date in a 7.5rem column.
- **Case study:** drawing floated right, title, a mono meta line, then the story. On a phone the drawing sits above.

## Elevation & Depth

Flat. Depth is a lighter surface and a hairline, never a shadow.

| Level | Treatment | Use |
|---|---|---|
| 0 | Canvas | Page, hero, index, log |
| 1 | Surface + 1px hairline | Work cards, the closing panel |
| Hover | Border turns primary, card lifts 2px | Work cards only |
| Focus | 2px primary outline, 3px offset | Every link and button |

## Shapes

| Token | Value | Use |
|---|---|---|
| `xs` | 3px | Focus ring corners, the private status square, the favicon in the nav |
| `sm` | 6px | The button, images and code in a post |
| `md` | 10px | Cards and the closing panel |
| `full` | 999px | Status dots |

Drawings use 1.4px strokes with round caps and joins, `currentColor` in ink muted, and one element in primary.

## Motion & Micro-interaction

Two things move. A card lifts 2px and its border turns green on hover (150ms). On the home page the robot drives the
course once, nine seconds, starting 0.6s after load, and parks at the finish. Nothing loops. Under
`prefers-reduced-motion` the robot is drawn parked at the finish and cards do not move.

## Voice & Content Strategy

The full rules and the story are in `STORY.md` and in `CLAUDE.md` under Voice. In short:

- **Tone:** plain, short, first person, a little dry. The way Xavier talks. Facts over adjectives.
- **Capitalization:** sentence case for headings, labels and links. Proper names as their owners write them
  (stagecraft lower case, CURVE 35 upper).
- **Terminology:** Launched, Staging, Incubating, and nothing else, for a product's status. "Variadic Group" in full
  the first time on a page. "Résumé" with both accents.
- **Links and the button:** say where they go ("Résumé", "Email me", "All writing"), never "Click here" or "Learn more".
- **Empty states:** say what will be there ("Nothing here yet.") in mono, on a dashed rule.
- **Numbers and dates:** dates as `YYYY-MM-DD` in the log and in meta lines, "Mar 2020 – Apr 2026" on the résumé.
  Money as "$10B+ a year". No number that is not on the résumé or in a source.
- **Never:** em dashes, exclamation marks, lists of three for rhythm, "not X but Y", a moral at the end, "-ing" tails
  that add significance, made-up numbers, quotes or testimonials.

## Components

The pages are the sticker sheet: `index.html` has the hero, cards, index, log and closing panel; `/work/` has the case
study; `/projects/` has the legend; `/resume/` has the résumé.

- **Links row** (`.hero .links`): Résumé, GitHub, LinkedIn and the email address in mono caption, muted until hover,
  spaced apart rather than dotted so it wraps cleanly on a phone. It is the only list of contact links above the fold,
  and it stays quiet.
- **Work card** (`.card`): drawing, title, one line, a mono meta line pinned to the bottom.
- **Index row** (`.index li`): name, status at right, one line under both. A Source link goes at the end of the line
  when the repository is public.
- **Status** (`.st`): a 0.6rem ring in primary. Launched is filled; Staging is half filled; Incubating is a dashed
  ring; Private is a muted square. The word is always beside the dot, so color is never the only signal.
- **Log row** (`.log li`): date, then title.
- **Closing panel** (`.cta`): one or two sentences and two actions, the filled button and one plain link. One per
  page, on the home page and the end of /work/.
- **Button** (`.button`): filled primary, 44px tall, 6px corners. Used once per page at most.

## Do's and Don'ts

### Do
- Use green only for links, status, the robot, the one button and focus.
- Give every new section its own shape when its content is a different kind of thing.
- Draw the thing itself (a grid for reporting, a book for Heirloom) when a card or case needs a picture.
- Keep every tap target at least 44px tall: nav links, the links row, footer links, the button.
- Check a change on a phone first, then in dark mode, then on a desktop.

### Don't
- Don't add a second accent color, a gradient, a shadow or a photo of Xavier.
- Don't use the dot grid or the course anywhere but the top of the home page.
- Don't set text below 12px, or set sentences in mono.
- Don't put more than one filled button on a page.
- Don't add a font weight that is not loaded, or a one-off size, radius or color.

## Responsive Behavior

| Width | Change |
|---|---|
| > 52rem | Hero in two columns; three work cards; two-column index |
| ≤ 52rem | Hero stacks with the course under the text (max 26rem); cards and index go to one column; case drawings sit above the title |
| ≤ 34rem | Nav drops under the name; the log's date sits above its title; the closing panel tightens to 24px padding |

## Agent Prompt Guide

- "Add a project": one `index-row` on the home page if it is launched, one on /projects/ with its status, one line in
  `llms.txt` and its address in `sitemap.xml`.
- "Add a post": copy `writing/_post-template.html`, add a `log-row` to the home page and /writing/, an entry to
  `feed.xml`, its address to `sitemap.xml` and a line to `llms.txt`.
- "Make it pop": no. Make the words shorter.
