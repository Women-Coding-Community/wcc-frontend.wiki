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

| # | Section | Frontend milestone | Epic / issues |
|---|---|---|---|
| 0 | Shared foundations (Hero, Section, PageLayout) | [Website: Stability](https://github.com/Women-Coding-Community/wcc-frontend/milestone/9) | [FE #319](https://github.com/Women-Coding-Community/wcc-frontend/issues/319), [FE #37](https://github.com/Women-Coding-Community/wcc-frontend/issues/37), [FE #338](https://github.com/Women-Coding-Community/wcc-frontend/issues/338) |
| 1 | Landing page | [Page: Landing Page](https://github.com/Women-Coding-Community/wcc-frontend/milestone/4) | [milestone](https://github.com/Women-Coding-Community/wcc-frontend/milestone/4) |
| 2 | Programmes | [2 - Pages: Programmes](https://github.com/Women-Coding-Community/wcc-frontend/milestone/6) | **[FE #346](https://github.com/Women-Coding-Community/wcc-frontend/issues/346)** |
| 3 | About Us | [3 - Pages: About Us](https://github.com/Women-Coding-Community/wcc-frontend/milestone/5) | **[FE #353](https://github.com/Women-Coding-Community/wcc-frontend/issues/353)** |
| 4 | Events | [4 - Pages: Events](https://github.com/Women-Coding-Community/wcc-frontend/milestone/7) | **[FE #374](https://github.com/Women-Coding-Community/wcc-frontend/issues/374)** |
| 5 | Blog, Jobs, others | [5 - Pages: Blog](https://github.com/Women-Coding-Community/wcc-frontend/milestone/8) | **[FE #378](https://github.com/Women-Coding-Community/wcc-frontend/issues/378)** (blog) |
| 6 | Home page switch and cut-over (SEO, redirects, certificates, domain) | [5 - Pages: Blog](https://github.com/Women-Coding-Community/wcc-frontend/milestone/8) | **[FE #385](https://github.com/Women-Coding-Community/wcc-frontend/issues/385)** |
| – | Admin portal: manage website content | [backend: Old Website Deprecation](https://github.com/Women-Coding-Community/wcc-backend/milestone/3) | **[BE #910](https://github.com/Women-Coding-Community/wcc-backend/issues/910)** |

## Page mapping

> The navigation menu (`src/utils/staticContent.ts`) still links Home, Programmes, Events, Blog and About Us to the old website. Only Mentorship uses the new routes.

| Old site page | New route | Backend endpoint (`/api/cms/v1`) | Notes |
|---|---|---|---|
| Home | `/` | `landingPage`, `footer` | [FE #379](https://github.com/Women-Coding-Community/wcc-frontend/issues/379): compare and switch the menu |
| Mentorship (8 pages) | `/mentorship/*` | `mentorship/*` | migrated (menu uses the new routes) |
| Programmes menu | `/programmes` | `programmes` | [FE #339](https://github.com/Women-Coding-Community/wcc-frontend/issues/339) |
| Book Club | `/programmes/book-club` | `program?type=BOOK_CLUB` | [FE #340](https://github.com/Women-Coding-Community/wcc-frontend/issues/340) |
| Writing Club | `/programmes/write-club` | `program?type=WRITING_CLUB` | [FE #341](https://github.com/Women-Coding-Community/wcc-frontend/issues/341) |
| Coding Club | `/programmes/coding-club` | `program?type=CODING_CLUB` | [FE #342](https://github.com/Women-Coding-Community/wcc-frontend/issues/342) |
| Interview Preparation | `/programmes/interview-prep` | `program?type=INTERVIEW_PREP` | [FE #343](https://github.com/Women-Coding-Community/wcc-frontend/issues/343) |
| Speaking Club | `/programmes/speaking-club` | `program?type=SPEAKING_CLUB` | [FE #344](https://github.com/Women-Coding-Community/wcc-frontend/issues/344) |
| Machine Learning | `/programmes/machine-learning` *(new route)* | `program?type=MACHINE_LEARNING` | [FE #345](https://github.com/Women-Coding-Community/wcc-frontend/issues/345) |
| About Us | `/about-us` | `about` | [FE #46](https://github.com/Women-Coding-Community/wcc-frontend/issues/46) |
| Team | `/about-us/team` | `team` | [FE #356](https://github.com/Women-Coding-Community/wcc-frontend/issues/356): page exists, needs layout + menu link |
| Collaborators | `/about-us/team/collaborators` | `collaborators` | [FE #349](https://github.com/Women-Coding-Community/wcc-frontend/issues/349) |
| Code of Conduct | `/about-us/code-of-conduct` | `code-of-conduct` | [FE #347](https://github.com/Women-Coding-Community/wcc-frontend/issues/347) |
| Partners | `/about-us/partners` | `partners` | [FE #348](https://github.com/Women-Coding-Community/wcc-frontend/issues/348) |
| Volunteer | `/about-us/volunteer` | `volunteer` *(new)*: [BE #841](https://github.com/Women-Coding-Community/wcc-backend/issues/841) | [FE #350](https://github.com/Women-Coding-Community/wcc-frontend/issues/350) |
| Celebrate Her | `/about-us/celebrate-her` | `celebrateHer` | [FE #300](https://github.com/Women-Coding-Community/wcc-frontend/issues/300) (new, not on old site) |
| Events | `/events` | `events`, `events/filters` | [FE #371](https://github.com/Women-Coding-Community/wcc-frontend/issues/371) |
| Blog (+5 category pages, 30 posts) | `/blog`, `/blog/[slug]`, `/blog/category/[category]` *(new routes)* | *missing*: [BE #900](https://github.com/Women-Coding-Community/wcc-backend/issues/900), [BE #85](https://github.com/Women-Coding-Community/wcc-backend/issues/85), [BE #86](https://github.com/Women-Coding-Community/wcc-backend/issues/86), [BE #90](https://github.com/Women-Coding-Community/wcc-backend/issues/90) | [FE #375](https://github.com/Women-Coding-Community/wcc-frontend/issues/375), [FE #376](https://github.com/Women-Coding-Community/wcc-frontend/issues/376), [FE #377](https://github.com/Women-Coding-Community/wcc-frontend/issues/377) |
| Jobs | — | *missing*: [BE #787](https://github.com/Women-Coding-Community/wcc-backend/issues/787) | |
| `verify.html` | `/verify` *(new route)* | *missing*: [BE #912](https://github.com/Women-Coding-Community/wcc-backend/issues/912) | [FE #384](https://github.com/Women-Coding-Community/wcc-frontend/issues/384): certificate QR codes link here |

All programme pages depend on **[BE #837](https://github.com/Women-Coding-Community/wcc-backend/issues/837)** (programme pages saved in the database). Until it's merged, `program?type=` returns 404 on an empty database.

### Not part of the migration

New features, each in its own milestone, to do after the migration:
- **Events management**: admin screens for events ([BE #908](https://github.com/Women-Coding-Community/wcc-backend/issues/908)), event files ([BE #87](https://github.com/Women-Coding-Community/wcc-backend/issues/87)), filters on `/events` ([FE #372](https://github.com/Women-Coding-Community/wcc-frontend/issues/372)). Milestone *Events Management*
- **Blog management**: admin screens for blog posts ([BE #909](https://github.com/Women-Coding-Community/wcc-backend/issues/909)). Milestone *Blog Management*
- **Jobs**: job board ([BE #787](https://github.com/Women-Coding-Community/wcc-backend/issues/787)). Milestone *Jobs*
- **Partnerships**: below. Milestone *Partnerships*
- Become a Partner: `/about-us/partners/become-a-partner` ([FE #351](https://github.com/Women-Coding-Community/wcc-frontend/issues/351); [BE #775](https://github.com/Women-Coding-Community/wcc-backend/issues/775), [BE #776](https://github.com/Women-Coding-Community/wcc-backend/issues/776), [BE #777](https://github.com/Women-Coding-Community/wcc-backend/issues/777); board Epic `Website: Partership`)
- Donate: `/about-us/donate` ([FE #352](https://github.com/Women-Coding-Community/wcc-frontend/issues/352); [BE #91](https://github.com/Women-Coding-Community/wcc-backend/issues/91); board Epic `Website: Partership`)

## Definition of Done for a page

- Uses `getServerSideProps` + `fetchData(...)` (example: `src/pages/about-us/team/index.tsx`)
- **No static fallbacks**, in the frontend or the backend: when the API fails, the page shows an error state and never crashes. Every page must be saved in the database ([BE #917](https://github.com/Women-Coding-Community/wcc-backend/issues/917))
- Breadcrumbs, title and Hero match Figma (shared `PageLayout`, [FE #338](https://github.com/Women-Coding-Community/wcc-frontend/issues/338))
- Jest tests with mock API data and with an API failure
- Works on mobile
- Footer comes from the shared layout ([FE #354](https://github.com/Women-Coding-Community/wcc-frontend/issues/354)), so pages don't render it themselves
- Compared with the old website page; any missing content is noted in the issue
- **Menu link switched** from the old website to the new route in `src/utils/staticContent.ts` (`headerSetup`). A page only counts as migrated once the menu points to it.

## How to add work

1. Create the issue in the right repo (frontend page → `wcc-frontend`, API/content → `wcc-backend`).
2. Set the **milestone** for its section.
3. Add it as a **sub-issue** of the section's epic issue (cross-repo is fine).
4. On the board, set **Epic** = `Website: <section>`.

## Decisions

- **No static fallbacks**, in the frontend or the backend. Pages are saved in the database; a missing page returns 404 and the website shows an error state ([BE #917](https://github.com/Women-Coding-Community/wcc-backend/issues/917), [FE #365](https://github.com/Women-Coding-Community/wcc-frontend/issues/365))
- **Blog:** posts are stored in the platform database as **Markdown**. Authors keep writing in Google Docs; the import creates a draft that a leader reviews and publishes ([FE #378](https://github.com/Women-Coding-Community/wcc-frontend/issues/378))
- **`verify.html`:** certificate verification. QR codes on issued certificates link to it, so `/verify` must work on the day of the switch ([BE #912](https://github.com/Women-Coding-Community/wcc-backend/issues/912), [FE #384](https://github.com/Women-Coding-Community/wcc-frontend/issues/384))
- **Who edits website content:** CMS coordinators all pages, the mentorship team the mentorship pages, leaders and evangelists the programme pages ([BE #918](https://github.com/Women-Coding-Community/wcc-backend/issues/918))
- **Jobs** are not part of the migration

## Open decisions

- **CV Clinic, Mock Interview, Leetcode:** the backend has content for these but the old site doesn't. Separate pages, or part of Interview Preparation?
