# Changelog

All notable changes to uw.joechamdani.com, newest first. Dates are commit or merge dates from git history, in Pacific time (America/Los_Angeles).

## Next

Nothing yet.

## [3.3.5] - 2026-12-23

### Added
- Winter 2027 courses: INFO 371, INFO 474 and INFO 490

## [3.3.4] - 2026-12-23

### Changed
- GPA updated to 3.92 across the site and the share card
- Updated resume

## [3.3.3] - 2026-12-18

### Changed
- Autumn 2026 is complete and on the Dean's List, so the coursework section no longer shows it as in progress

## [3.3.2] - 2026-12-08

### Added
- INFO 356 project: Bridge, a team prototype of an AI mental health support app

## [3.3.1] - 2026-11-24

### Changed
- New hero photo, a sharper and more recent portrait
- The share card and the structured data image use the new photo too

## [3.3.0] - 2026-11-22

### Changed
- The site moves to academic.joechamdani.com, so the address still fits after UW. Every uw.joechamdani.com URL redirects (301) to the same path on the new address, so old links keep working
- Canonical, share preview, structured data, sitemap, robots.txt, llms.txt and the README point at the new address
- New 1200 x 630 share card (photo, name, UW, GPA) replaces the square logo in link previews; the title leads with the name

## [3.2.0] - 2026-11-22

### Changed
- Calmer, more academic design. Section headings sit left with a rule and a short intro instead of a centered title and subtitle. Dark mode drops the glows, blurred color blobs and frosted glass for solid surfaces
- Hero: the stats row becomes one sentence (3.96 GPA, Dean's List every quarter), the floating degree badge becomes a caption under the photo, and the background blobs are gone
- About: no icon circles or repeated stat pills; The Journey and Beyond the Classroom are open columns, research interests are a numbered list, and the INFO 300 proposal is one clickable card
- Projects: real screenshots of each demo (and the INFO 201 chart, the INFO 300 first page) replace the purple icon tiles; tags are plain text and links are quiet Demo and Code links
- Coursework: course codes are colored text instead of pills, the four stat boxes become one sentence, and the area filter is a row of underline tabs
- Navbar, scroll bar and back to top button are solid, with no blur or glow

### Added
- UW scholar profile card under Honors and awards, with the photo and quote from the UW Office of Merit Scholarships profile, linking to it
- The Spence scholarship row links to the UW scholar profile, and the Claude Hackathon row links to the case study on joechamdani.com
- The UW profile is in the structured data (`subjectOf`), the no-JS honors list and `llms.txt`

## [3.1.0] - 2026-10-27

### Changed
- Runtime majors: `react-router-dom` 6.30.6 is replaced by `react-router` 7.18.4, `zod` 3.25.76 to 4.6.7 with `@hookform/resolvers` 3.10.0 to 5.9.2, and `basic-ftp` 5.3.1 to 6.2.3. Routes, links, the 404 page and the contact form messages behave the same; the deploy script needs no changes. The contact schema moves to `zod/mini` with the same email rule, so the Contact chunk shrinks from 26.5 kB to 20.1 kB gzip; `vendor-react` grows from 7.6 kB to 13.7 kB gzip. Every route is bundled up front, so React Router 7 running navigations as transitions changes nothing visible here
- INFO 300 "Back to Portfolio" now lands on the Portfolio section instead of the top of the home page

### Security
- npm audit goes from 4 findings (2 high, 2 moderate) to 0

## [3.0.2] - 2026-10-27

### Changed
- Build tooling: Vite 5.4.21 to 6.4.4, which brings esbuild 0.21.5 to 0.25.12. The site looks the same (screenshots match in both themes at 1280 and 390); asset hashes change and the minified CSS loses 14 bytes of whitespace
- Deploy script uploads every file first, with HTML last, and removes superseded asset chunks only after all uploads succeed. It used to delete the whole live assets folder before uploading, which left the site blank until the upload caught up. If an asset fails, the old HTML stays live and nothing is deleted

### Security
- npm audit goes from 6 findings (3 high) to 4 (2 high): the Vite and esbuild dev server advisories are cleared. The 4 left need majors: basic-ftp 6, zod 4, React Router 7

## [3.0.1] - 2026-10-23

### Changed
- The About section's badges drop "90 Credits Transferred" (565aa65)

## [3.0.0] - 2026-10-23

A redesign of the whole site as an academic profile. [PR #1](https://github.com/JosephDavisC/Portfolio-Academic/pull/1) merged 22 Oct (6b0dc1e) and was deployed. The version is dated 23 Oct, the day the follow ups landed:

- 3492260 (22 Oct): full Associate in Arts degree name and the current academic resume, also deployed
- 777e973 and cc46b40 (23 Oct): a 60 fps reel of the site and a rewritten README
- 7eef91b (23 Oct): the Umami snippet measures page speed
- [PR #2](https://github.com/JosephDavisC/Portfolio-Academic/pull/2) (23 Oct): this changelog, the build check, and the analytics hash tweak

### Added
- Research and Recognition section with a nav link: the three Sector industry research reports and the INFO 300 proposal, honors and awards, teaching and service
- Autumn 2026 coursework, marked in progress: INFO 351, INFO 356, INFO 370, ARCH 151
- Skip link and a `<main>` landmark
- ORCID, UW and Information School affiliation, Bellevue College, research areas and honors in the Person structured data
- README rewritten with a 60 fps reel of the site
- Build check on pull requests and pushes to main (GitHub Actions: type check, SEO fallback guard, production build)

### Changed
- Hero redesigned as an academic profile: portrait card, one line research focus, quick facts row (GPA, Dean's List, research reports), and buttons for research, resume and ORCID. The Personal Mode hover still works
- Coursework redesigned as a quarter by quarter record with a summary strip, area filters, one card per quarter and colour coded department badges
- Matches joechamdani.com: circle reveal theme switch, WCAG AA contrast in both themes, slide in nav underlines, button and theme toggle hover motion. Court Dark is now #2A7310, the main site value
- Facts refreshed: Whitespace dates Jul to Sep 2026, senior standing, Dean's List every quarter, Annual Dean's List 2025 to 2026, mirrored in the noscript fallback and llms.txt
- Bellevue College degree shown with its full Associate in Arts name, and the resume download replaced with the current academic resume (3492260, 22 Oct 2026)
- Sharper meta description, mirrored to Open Graph and Twitter; sitemap lastmod 2026-10-23
- Umami snippet now also measures page speed, with auto pageviews still off so the manual pageview dedupe keeps working (7eef91b, 23 Oct 2026), and ignores the `#` part of URLs (`data-exclude-hash`, PR #2)

### Security
- `npm audit fix` took known advisories from 29 (1 critical) to 13 (0 critical). The 13 left all need Vite or React Router major upgrades, planned together with the main site
- Removed unused `lovable-tagger` and `@tailwindcss/typography`
- The Vite dev server binds to localhost only

### Also since 2.1.0 (24 Aug 2026, no version number at the time)
- Self hosted Umami analytics with manual pageviews and custom events for project links and contact form submits; CSP updated to allow the analytics host
- Static fallback content inside the root element so crawlers and AI readers that do not run JavaScript see the page, plus fixes for soft 404s
- Faster theme transition (0.18s) and 44px minimum touch targets on project card buttons

## [2.1.0] - 2026-08-19

### Changed
- Dark mode aligned with the main portfolio: all gradients replaced with solid neon blue accents on buttons, underlines, scroll progress, and the 404 page
- About section redesigned: scribble underlined heading, stat chips, education timeline, internship history, and research interests with links to the INFO 300 proposal and ORCID
- Coursework restructured by quarter (Autumn 2025 through Spring 2026) with Dean's List notes, in a two column card layout
- Readability pass: larger section spacing, calmer heading scale, wider line height, better secondary text contrast in dark mode
- NotFound page made theme aware
- Content updated against the current resume and UW transcript

### Added
- Spring 2026 courses: INFO 330, INFO 498, CSE 373, ARCH 150
- INFO 498 project cards: Resonance game concept and Witcher 3 UX makeover
- Light and dark site previews in the README

### Removed
- EmailJS dependency and configuration (contact form now uses the shared PHP backend)
- Unused data files, stale lockfile, and scaffold leftovers

## Between 1.0.0 and 2.1.0 (Nov 2025 to Mar 2026, unversioned)

No 2.0.0 entry was ever written, and no commit in this range is marked as a release.

- New logo and favicon (26 Nov 2025)
- Project cards reordered with new project images (2 Dec 2025)
- INFO 201 final report and code pages hosted on the site (4 Dec 2025)
- Dependency vulnerability fixes (6 Dec 2025)
- Profile photo and 404 handling fixes (7 Dec 2025)
- INFO 200 and INFO 300 project updates, with the INFO 300 research proposal PDF (8 Dec 2025)
- Coursework section update and a dedicated INFO 300 research proposal page (21 Dec 2025)
- Web manifest, code splitting, and a more reliable FTP deploy script (31 Dec 2025)
- Redesign to the dual theme neobrutalist look of joechamdani.com, with a theme toggle (28 Jan 2026)
- Security headers (HSTS, CSP, X-Frame-Options, Permissions-Policy) and a status link on the 404 page (14 Feb 2026)
- INFO 340, INFO 360 and INFO 380 projects added, the INFO 300 page made dual theme, and the contact form moved from EmailJS to the shared PHP backend at joechamdani.com (f7e3de9, 29 Mar 2026)

## [1.0.0] - 2025-11-25

The original entry said 2025-01-25. The first commit and the GitHub release are both dated 25 Nov 2025, so the date is corrected here.

### Added
- Initial release of academic portfolio website
- Hero section with UW branding and profile picture
- About section highlighting academic background and interests
- Coursework section showcasing UW and Bellevue College courses
  - 3 featured UW Informatics courses (INFO 200, 201, 300)
  - 3 featured BC courses (CS 210/211, MATH 238, BA 240)
  - Expandable section showing all 20+ Bellevue College courses
- Academic Projects section featuring 3 current projects:
  - INFO 200: Transfer Evaluation System
  - INFO 201: AI Job Market & LLM Growth Analysis
  - INFO 300: Human Judgment vs. AI Alerts Research
- Contact section with EmailJS integration
- Professional links (Email, LinkedIn, GitHub, ORCID)
- Responsive layout optimized for mobile, tablet, and desktop
- Modern dark theme with blue-to-red gradient accents
- Smooth scroll navigation with active section tracking
- "Switch to Personal Mode" button linking to main portfolio

### Technical
- React 18 with TypeScript
- Tailwind CSS for styling
- Framer Motion for animations
- React Router for navigation
- React Helmet for SEO optimization
- Vite as build tool
- EmailJS for contact form
- Custom scroll components (ScrollProgress, ScrollToTop, ScrollUpButton)


[3.1.0]: https://github.com/JosephDavisC/Portfolio-Academic/compare/v3.0.2...v3.1.0
[3.0.2]: https://github.com/JosephDavisC/Portfolio-Academic/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/JosephDavisC/Portfolio-Academic/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/JosephDavisC/Portfolio-Academic/compare/4c6aa5c...v3.0.0
[2.1.0]: https://github.com/JosephDavisC/Portfolio-Academic/commit/4c6aa5c
[1.0.0]: https://github.com/JosephDavisC/Portfolio-Academic/releases/tag/v1.0.0
