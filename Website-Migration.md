# Website Migration: old website → wcc-frontend

Goal: move every page of the old website ([womencodingcommunity.com](https://www.womencodingcommunity.com), repo https://github.com/Women-Coding-Community/WomenCodingCommunity.github.io) to the new frontend, so the old repository can be archived.

## Where to find what

| What | Where |
|---|---|
| **Live status** of every issue (frontend + backend) | [Project board: Website Migration view](https://github.com/orgs/Women-Coding-Community/projects/2/views/11) |
| **Progress per section** | Epic issues below (sub-issue progress bar) |
| **Timeline** | Milestones: [frontend](https://github.com/Women-Coding-Community/wcc-frontend/milestones) · [backend: Old Website Deprecation](https://github.com/Women-Coding-Community/wcc-backend/milestone/3) |
| **Good first issues** | [Board: Good first issues](https://github.com/orgs/Women-Coding-Community/projects/2) · [frontend label](https://github.com/Women-Coding-Community/wcc-frontend/labels/good%20first%20issue) |
| Plan, page mapping, decisions | This page |

> This page holds the plan and mapping only. **Don't track status here**: it lives in the issues and on the board.

## Sections, in order

| # | Section | Frontend milestone | Epic issue |
|---|---|---|---|
| 0 | Shared foundations (Hero, Section, PageLayout) | Website: Stability | #319, #37, #338 |
| 1 | Landing page | Page: Landing Page | (milestone) |
| 2 | Programmes | 2 - Pages: Programmes | **#346** |
| 3 | About Us | 3 - Pages: About Us | **#353** |
| 4 | Events | 4 - Pages: Events | *to be created* |
| 5 | Blog, Jobs, others | 5 - Pages: Blog | *to be created* |

## Page mapping

| Old site page | New route | Backend endpoint (`/api/cms/v1`) | Notes |
|---|---|---|---|
| Home | `/` | `landingPage`, `footer` | |
| Mentorship (8 pages) | `/mentorship/*` | `mentorship/*` | migrated |
| Programmes menu | `/programmes` | `programmes` | #339 |
| Book Club | `/programmes/book-club` | `program?type=BOOK_CLUB` | #340 |
| Writing Club | `/programmes/write-club` | `program?type=WRITING_CLUB` | #341 |
| Coding Club | `/programmes/coding-club` | `program?type=CODING_CLUB` | #342 |
| Interview Preparation | `/programmes/interview-prep` | `program?type=INTERVIEW_PREP` | #343 |
| Speaking Club | `/programmes/speaking-club` | `program?type=SPEAKING_CLUB` | #344 |
| Machine Learning | `/programmes/machine-learning` *(new route)* | `program?type=MACHINE_LEARNING` | #345 |
| About Us | `/about-us` | `about` | #46 |
| Team | `/about-us/team` | `team` | migrated |
| Collaborators | `/about-us/team/collaborators` | `collaborators` | #349 |
| Code of Conduct | `/about-us/code-of-conduct` | `code-of-conduct` | #347 |
| Partners | `/about-us/partners` | `partners` | #348 |
| Become a Partner | `/about-us/partners/become-a-partner` | *missing*: backend #775, #776, #777 | #351 (new, not on old site) |
| Volunteer | `/about-us/volunteer` | `volunteer` *(new)*: backend #841 | #350 |
| Celebrate Her | `/about-us/celebrate-her` | `celebrateHer` | #300 (new, not on old site) |
| Donate | `/about-us/donate` | *missing*: backend #91 | #352 (new, not on old site) |
| Events | `/events` | `events`, `events/filters` | |
| Blog (+5 category pages, 30 posts) | — | *missing*: backend #85, #86, #90 | |
| Jobs | — | *missing*: backend #787 | |
| `verify.html` | — | — | decision needed |

All programme pages depend on backend **wcc-backend#837** (file fallback). Until it's merged, `program?type=` returns 404 on an empty database.

## Definition of Done for a page

- Uses `getServerSideProps` + `fetchData(...)` (example: `src/pages/about-us/team/index.tsx`)
- Falls back to static JSON when the backend is unreachable: never a 500 page
- Breadcrumbs, title and Hero match Figma (shared `PageLayout`, #338)
- Jest tests with mock API data and with the fallback
- Works on mobile
- Compared with the old website page; any missing content is noted in the issue

## How to add work

1. Create the issue in the right repo (frontend page → `wcc-frontend`, API/content → `wcc-backend`).
2. Set the **milestone** for its section.
3. Add it as a **sub-issue** of the section's epic issue (cross-repo is fine).
4. On the board, set **Epic** = `Website: <section>`.

## Open decisions

- **CV Clinic, Mock Interview, Leetcode:** the backend has content for these but the old site doesn't. Separate pages, or part of Interview Preparation?
- **`verify.html`:** what is it used for, and does it need migrating?
- **Donate and Become a Partner:** these don't exist on the old site. Are they required before archiving it, or can they come later?
- **Blog:** where do the 30 existing posts live (CMS database, markdown in repo, external platform)?
- **Backend #499** (list all programmes): `GET /api/cms/v1/programmes` already exists. Can it be closed?
