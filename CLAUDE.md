# xlt.pw

This repo is a hosting mechanism, not a place where projects are documented.

- Each project lives in its own repo, and that repo's README is where the project describes itself:
  what it is, why it exists, how it works, and how to publish it to `xlt.pw`.
- A project folder in this repo (`downtown-101/`, `murmuration/`, `shadowlite/`) is a published copy
  of files from the project's repo. Do not edit the copy here; change the project's repo and copy
  the files over.
- When adding a project, add its folder, one line in the Projects list in `index.html`, its address in
  `sitemap.xml` and one line in `llms.txt`. Do not add a section about it to this repo's `README.md`.
- This README covers only the site itself: how it is served and how to add a post.
- `DESIGN.md` holds the look as tokens (colors, type, spacing, components) and `style.css` is built on them; change
  both together and run `npx @google/design.md lint DESIGN.md`. `STORY.md` holds what the pages mean: the reader is the
  hero, Xavier is the guide. `.assetsignore` keeps these notes out of the published site (`_config.yml` does it for GitHub Pages).
- Every page can be found: a title that says what it is, a description, a canonical address, link-preview
  tags with an image (`og.png` when the page has none of its own), and a line in `sitemap.xml` and
  `llms.txt`. A page whose content is drawn by a script also carries that content as plain HTML.
- Every page leads home: a project page credits Xavier Torgerson with a link to `https://xlt.pw`, and the
  home page links to every project (with a Source link where its repo is public) and to Variadic Group (`https://variadicgroup.com`), which links back.
- A project is published at one address. If it moves to its own domain, its folder here goes and the
  Projects list links to the new address.
- Nothing on the site is invented: no made-up numbers, testimonials or claims. No trackers or ads.
- Changes go in on a branch through a pull request to `main`. Cloudflare publishes `main`.

## What lives here, and what lives on variadicgroup.com

xlt.pw is the person; [variadicgroup.com](https://variadicgroup.com) is the company. Decided 2026-12-18 (variadic-group `docs/decisions.md`, Sites and statuses).

- **Here:** who Xavier is and what he is doing (`/about/`, `/now/`), his résumé (`/resume/` and its PDF), case studies of his
  work (`/work/`, including Google and Variadic products), his writing (`/writing/`, first person) and his personal projects.
- **There, not here:** Variadic's product pages, release notes ("we"), press and partner contact, anything about investors.
- **Product statuses use three words everywhere:** **Launched** (anyone can use or buy it today), **Staging** (it has a
  public page, a preview or a waitlist, and is not on sale yet) and **Incubating** (being designed and built; no public
  page). variadicgroup.com states a Variadic product's status first; `/projects/` repeats it, and both change in the same
  day. An Incubating product whose name is not cleared is described without its name.
- **Single-operator tools** (Weather markets, Sidekick) appear on neither site.
- **Private details stay off every page:** no phone number, personal email or home address. Public contact is
  hello@variadicgroup.com, LinkedIn and GitHub. A résumé with a phone number is sent privately, never committed.
- **`/now/` carries its date** and is updated at least monthly. `/resume/` and its PDF change together. The PDF is
  built by the résumé builder (kept outside this repo, because its private copy carries a phone number) to the look in
  `DESIGN.md`; its public engineering copy is `resume/xavier-torgerson-resume.pdf`, and `resume/index.html` carries the
  same words.
- The résumé, `/work/`, LinkedIn and `/about/` state the same titles and dates. Variadic Group: Founder & Chief Engineer,
  Apr 2026 to now (Xavier, 2026-12-19). Google: LinkedIn lists the two real roles (Software Engineer Mar 2020 to Mar 2025,
  Senior Software Engineer Mar 2025 to Apr 2026); the résumé shows the final title over the whole Google stay, and
  never claims Senior before 2025 anywhere else.

## Voice

- Write the way Xavier talks: plain, short, first person, a little dry. The site opens with who he is in plain words
  (full-stack software engineer in San Francisco, Google, Variadic Group), not with catchphrases. His 2019 lines
  ("Chaser of problems…", "An engineer at heart…") came off every surface on 2026-12-19: "catch phrases cheapen so
  much of it… no shit that's the job."
- Facts over adjectives. Say what a thing is and stop. No moral at the end of a story and no "what I learned" headings.
- Leave out the patterns that read as machine-written: lists of three, "not X but Y", slogans, "-ing" tails that add
  significance ("…showcasing his commitment"), "serves as", em dashes, and the same structure on every section.
- Uneven is fine. Each page takes the shape its content needs: work gets drawings and stories, projects get an index
  with status dots, writing gets a dated log.
- How he actually writes (profiled December 19, 2026 from his 2019 site and his own email): short paragraphs, often one
  sentence; he often drops the "I" ("Been working on my own thing", "Got plenty of questions"); casual hedges ("kind
  of", "pretty", "honestly", "just"), never corporate ones; one dry joke at his own expense at most, usually at the end.
- Titles are names, the way his 2019 project cards were ("Micromouse", then "Self driving maze solving robot"). No
  clever headlines, no "From X to Y", no "Any X in Y seconds".
- More tells to cut: a colon followed by a list, semicolons in prose, tidy abstractions ("the systems behind…", "what
  had only lived in people's heads"), poetic compression ("whose software decides…"), and every sentence the same
  length. Read it out loud; if he wouldn't say it to an old teammate, make it plainer.
