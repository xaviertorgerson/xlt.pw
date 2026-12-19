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
- Every page can be found: a title that says what it is, a description, a canonical address, link-preview
  tags with an image (`og.png` when the page has none of its own), and a line in `sitemap.xml` and
  `llms.txt`. A page whose content is drawn by a script also carries that content as plain HTML.
- Every page leads home: a project page credits Xavier Torgerson with a link to `https://xlt.pw`, and the
  home page links to every project (with a Source link where its repo is public) and to Variadic Group (`https://variadicgroup.com`), which links back.
- A project is published at one address. If it moves to its own domain, its folder here goes and the
  Projects list links to the new address.
- Nothing on the site is invented: no made-up numbers, testimonials or claims. No trackers or ads.
- Changes go in on a branch through a pull request to `main`. GitHub Pages publishes `main`.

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
- **`/now/` carries its date** and is updated at least monthly. `/resume/` and its PDF change together: edit
  `resume/index.html`, then print it to `resume/xavier-torgerson-resume.pdf` (Chrome, Letter, no headers; one page).
- The résumé, `/work/`, LinkedIn and `/about/` state the same titles and dates.
