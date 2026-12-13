# Minh Thien Pham

Computer Science student at UCF building full-stack and desktop applications, from offline
software a small business runs every day to deployed web apps with tested, layered backends.

[Portfolio](https://minhthien-pham.github.io/) · [LinkedIn](https://www.linkedin.com/in/minthp/) · [Email](mailto:phamminhthien065@gmail.com)

## Featured projects

### Nail Salon POS · full-stack desktop app in daily use

![Front desk checkout: services added for a technician, the customer greeted on the tablet, payment, receipt and points awarded](assets/nail-salon-pos.gif)

Built an offline-first POS that replaced paper checkout and payroll at a nail salon. It supports
about 700 checkouts per month and automatically splits earnings when multiple technicians work
on the same ticket.

I also built the salon’s bilingual website, where customers can browse services, check opening
hours, get directions, and book through Square.

![Nail Bar & Spa website showing online booking, a nail design and the service menu](assets/nailbarstcloud.jpg)

- **Business rules in code:** fair turn rotation with three turn types, one ticket split across
  technicians, mixed payments and tips, commission payroll and profit reporting.
- **Engineering:** Clean Architecture modules with ports and repositories, atomic SQLite
  transactions, versioned migrations with verified backups, Zod validation at every IPC boundary,
  and architecture tests that fail the build when a dependency points the wrong way.

**Electron · React · TypeScript · SQLite · Express + WebSocket · Vitest**

[POS demo](https://minh-nail-pos.vercel.app) · [Live salon website](https://nailbarstcloud.com/)

POS source code: private repository, walkthrough on request.

### Crew View · Chrome extension for project signup planning

![Crew View dashboard with mock data: project counts, a list of projects with signup status, and a map of projects by state](assets/crew-view.jpg)

Crew View brings project dates, locations, open spots and your signup status into one dashboard.
It syncs project information on demand after consent and opens the original portal for signup
and confirmation.

- **Privacy:** no developer backend or analytics. Saved projects and settings stay in the browser.
- **Dashboard:** project filters, a map and work history in one place.

**React · TypeScript · Vite · Chrome Extension MV3 · Vitest**

[Live demo](https://crew-view-app.vercel.app/demo) · Source code: private repository, walkthrough on request

### [IDX Exchange](https://github.com/MinhThien-Pham/IDX-exchange) · property search over 55,000 listings

![Searching San Diego with filters, opening a listing and returning to the same results](assets/idx-exchange.gif)

A public rebuild of the residential property search I built during my IDX Exchange internship.
Visitors filter about 55,000 MLS listings by location, budget, rooms and home type, then open a
listing for photos, facts and open houses.

- **Full stack, deployed:** React web app and Express API on Vercel, PostgreSQL on Neon, with
  shared Zod contracts validating every request and response.
- **Data:** a streaming importer normalizes the MLS export into PostgreSQL; indexed queries return
  filtered, sorted pages in about 200 ms in production.
- **Quality:** modular Clean Architecture API, CI with PostgreSQL integration tests, Playwright
  end-to-end tests with automated accessibility checks, and coverage gates.

**TypeScript · React · Express · PostgreSQL · Drizzle · Playwright · Vercel**

[Live demo](https://idx-exchange-three.vercel.app) · [Source code](https://github.com/MinhThien-Pham/IDX-exchange)

## Research at UCF

- [MLC-CLI Build Service](https://github.com/MinhThien-Pham/fastapi-mlc-docker) — Built a FastAPI service that made model builds repeatable for the research team’s benchmarks. [Linux build and runtime fixes merged upstream](https://github.com/ballinyouup/mlc-cli/pull/4).

## Skills

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, C, SQL |
| Frontend | React, Vite, Tailwind CSS, TanStack Query, Chrome extensions (MV3) |
| Backend | Node.js, Express, FastAPI, Electron |
| Data | PostgreSQL, SQLite, Supabase, Drizzle ORM |
| Testing and delivery | Jest, Vitest, Playwright, GitHub Actions, Docker, Vercel |
