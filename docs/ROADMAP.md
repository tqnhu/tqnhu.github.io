# Roadmap

Personal site for Quynh Nhu (Jane) Tran, Technical Product Owner. Static HTML on GitHub Pages, no build step.
Last updated: 20 Dec 2026.

## Status at a glance

| | |
|---|---|
| **Live** | Home page (`index.html`): hero, proof numbers, interactive career timeline, full CV, three projects. About page (`about.html`): path through four places, languages, what is next. Family Finance case study (`projects/family-finance.html`): who did what with Claude, interactive demo of 17 iPhone 13 screens, journey, roadmap, architecture |
| **Stack** | Static HTML, shared `assets/site.css`, small inline script for the timeline. Fonts from Google Fonts. Deployed from `main` |
| **Next** | CV download, share preview |

## Now: make the home page work for visitors

| # | Item | Size | Needs |
|---|---|---|---|
| 1 | **Go-live check.** Confirm Pages builds from `main` and the site loads. Review on a real phone | S | Settings, Pages (you) |
| 2 | **Share preview and favicon.** Social preview image (1200×630), favicon, `og:image`, so a LinkedIn post shows a proper card | S | Nothing |
| 3 | **CV download without contact details.** A PDF with phone and email removed, linked from the nav as "Download CV". Today the nav links to LinkedIn because the current PDF shows phone and email | S | Your OK on what to remove |

## Next: the pages you asked for

| # | Item | Size | Needs |
|---|---|---|---|
| 8 | **Refresh the Family Finance Overview, Journey and Roadmap tabs.** Only its Architecture tab is current; 69 commits have landed since the others were written | M | Nothing |
| 9 | **Shared header and footer.** The styles are now shared (`assets/site.css`). Still to do: one shared header, footer and CV data file instead of copies in each page. Do this before adding the third project page | S | Nothing |

## Later

| # | Item | Size | Needs |
|---|---|---|---|
| 10 | **Work case studies.** Short stories such as the Emirates Miles & Cash re-engineering or Miles and More: situation, your role, decisions, result | M | A check that nothing is confidential to Amadeus or its airline customers |
| 11 | **Printable CV page** (`/cv`). Print-friendly version of the home page CV, generated from the same data | S | #9 |
| 12 | **Quality pass.** Keyboard and screen-reader check, Lighthouse score, structured data for search (Person), sitemap | S | Nothing |
| 13 | **Notes on building with Claude.** A short log of what you learned building the three projects | M | Your time |
| 14 | **Other languages** (French, Vietnamese) | L | Decision |
| 15 | **Light theme toggle** | S | Decision. The site is dark only by design |

## Decisions that block items above

1. **Client names (open).** The page names Lufthansa Group, Air France, Emirates and Air Canada, as your CV does. A web search found public Amadeus and Lufthansa Group partnership announcements and an Amadeus blog post about Lufthansa's miles-and-cash payments. It found nothing public for Air France, Emirates or Air Canada, and no Amadeus policy on naming customers. Confirm with Amadeus (communications or legal, or your former manager) before adding case studies (#10), or generalise the names on the public page.
2. **Family Finance link.** Resolved 29 Nov 2026: described as "open for testing only". Before linking to the live app, make sure the app's own sign-in page says so too, since it currently offers "Create an account" to anyone.

Resolved: contact is LinkedIn, GitHub and email (29 Nov 2026).

## Done

- PM Tutor case study replaces Builder Quest as the third project: Overview, Demo (12 iPhone 13 screens, 2 from the live app), Journey with persona chart, Roadmap by function and by technical area, Architecture with the agent loop and the Google Cloud services (20 Dec 2026)
- Mock-ups in three rounds; direction chosen: dark bento dashboard with career timeline (29 Nov 2026)
- Home page built, tested at desktop and phone width, merged to `main` (29 Nov 2026)
- Family Finance case study built (Overview, Journey, Roadmap, Architecture tabs) with inspiration apps and Claude Code credit; journey chart, roadmap board and architecture diagram added (29 Nov 2026)
- Calm and natural redesign (Morning Mist look, growing branch for the path on About) on all pages (1 Dec 2026)
- Family Finance architecture updated to the 10 Dec 2026 state: edge functions, Sentry, private ops schema, weekly KPI jobs, security headers (10 Dec 2026)
- Say It Naturally case study: 20 iPhone 13 screens in full-height frames, seven-stage demo, journey map and roadmap boards, architecture (4 Dec 2026)
- Family Finance interactive demo: Parent and Kid scenarios on 17 iPhone 13 screens, read first, then tap the phone, and a fanned-phone teaser in the title (29 Nov 2026)
- About page built from the "Across borders" direction, with portrait; shared stylesheet extracted (29 Nov 2026)
