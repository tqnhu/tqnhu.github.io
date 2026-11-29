# Roadmap

Personal site for Quynh Nhu Tran, Technical Product Owner. Static HTML on GitHub Pages, no build step.
Last updated: 29 Nov 2026.

## Status at a glance

| | |
|---|---|
| **Live** | Home page (`index.html`): hero, proof numbers, interactive career timeline, full CV, three projects |
| **Stack** | One HTML file with inline CSS and JS. Fonts from Google Fonts. Deployed from `main` |
| **Next** | Go-live check, About page, project pages, CV download |

## Now: make the home page work for visitors

| # | Item | Size | Needs |
|---|---|---|---|
| 1 | **Go-live check.** Confirm Pages builds from `main` and the site loads. Review on a real phone | S | Settings, Pages (you) |
| 2 | **Share preview and favicon.** Social preview image (1200×630), favicon, `og:image`, so a LinkedIn post shows a proper card | S | Nothing |
| 3 | **CV download without contact details.** A PDF with phone and email removed, linked from the nav as "Download CV". Today the nav links to LinkedIn because the current PDF shows phone and email | S | Your OK on what to remove |

## Next: the pages you asked for

| # | Item | Size | Needs |
|---|---|---|---|
| 5 | **About page** (`about.html`). Your story from engineer to product owner, how you work (roadmaps with business stakeholders, working across France and India, translating business needs into technical solutions), what you are looking for, languages. Photo optional | M | A few paragraphs from you, or an interview; photo if wanted |
| 6 | **Family Finance project page** (`projects/family-finance.html`). Problem and users (parents, kids), roles and the seven phases, product decisions you made, screens, the stack, how it is tested (1,300+ checks on every push), what comes next, link to source | M | Screenshots with example data; decision on the live link (see below) |
| 7 | **Say It Naturally project page.** What it teaches, how a session works (marked-up script, speak, score, coaching), screenshots | M | Screenshots; a public link if you want one |
| 8 | **Builder Quest project page.** The mission loop (toy, mission, timer, tests, stars), who it is for, screenshots of the TV screens | M | Screenshots; a public link if you want one |
| 9 | **Shared layout.** Move the header, footer, styles and timeline data into shared files so every page looks the same and the CV data lives in one place | M | Nothing. Do this with #5, before the third new page |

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

- Mock-ups in three rounds; direction chosen: dark bento dashboard with career timeline (29 Nov 2026)
- Home page built, tested at desktop and phone width, merged to `main` (29 Nov 2026)
