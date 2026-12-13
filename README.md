# Minh Thien Pham

Computer Science student at UCF building full-stack and desktop applications, from offline
software a small business runs every day to deployed web apps with tested, layered backends.
Looking for **software engineering internships and new-grad roles**.

[Portfolio](https://minhthienpham.me) · [LinkedIn](https://www.linkedin.com/in/minthp/) · [Email](mailto:phamminhthien065@gmail.com)

## Featured projects

### Nail Salon POS · full-stack desktop app in daily use

![Front desk checkout: services added for a technician, the customer greeted on the tablet, payment, receipt and points awarded](assets/nail-salon-pos.gif)

An offline-first point-of-sale desktop app that runs a nail salon's front desk: technician turn
rotation, checkout, payroll, loyalty and gift cards, with a customer check-in tablet on the salon
Wi-Fi.

- **Real users:** used daily by one salon and supports about 700 checkouts per month.
- **Business rules in code:** fair turn rotation with three turn types, one ticket split across
  technicians, mixed payments and tips, commission payroll and profit reporting.
- **Engineering:** Clean Architecture modules with ports and repositories, atomic SQLite
  transactions, versioned migrations with verified backups, Zod validation at every IPC boundary,
  and architecture tests that fail the build when a dependency points the wrong way.

**Electron · React · TypeScript · SQLite · Express + WebSocket · Vitest**

[Live demo](https://minh-nail-pos.vercel.app) · Source code: private repository, walkthrough on request

### Crew View · Chrome extension for project signup planning

Crew View brings project dates, locations, open spots and your signup status into one dashboard.
It syncs project information on demand after consent and opens the original portal for signup
and confirmation.

- **Privacy:** no developer backend or analytics. Saved projects and settings stay in the browser.
- **Dashboard:** project filters, a map and work history in one place.

**React · TypeScript · Vite · Chrome Extension MV3 · Vitest**

[Project page](https://crew-view-app.vercel.app) · Source code: private repository, walkthrough on request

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

### [Volunteer Social Hub](https://github.com/MinhThien-Pham/Volunteer-Social-Hub)

![Browsing the community feed, filtering by category, searching and opening a post with an image carousel](assets/volunteer-social-hub.gif)

A volunteer community forum for sharing opportunities, experiences, questions and resources,
built as the CodePath WEB102 final project.

- **Accounts and content:** sign-up and login, public profiles, categorized posts, up to six
  ordered images per post in a custom carousel, comments, search, sorting and upvotes.
- **Security in the database:** Row Level Security and least-privilege grants, upvotes through a
  scoped RPC, and storage upload policies limited to the user's own paths.
- **Serverless:** the app talks directly to Supabase, with no custom backend server.

**React · Vite · Supabase (PostgreSQL, Auth, Storage) · Netlify**

[Live demo](https://volunteer-social-hub.netlify.app/) · [Source code](https://github.com/MinhThien-Pham/Volunteer-Social-Hub)

### [MLC-CLI Build Service](https://github.com/MinhThien-Pham/fastapi-mlc-docker)

A FastAPI and Docker service that turns an LLM model build workflow into repeatable APIs for
model preparation, quantization, compilation, runtime checks and local chat.

- **Reproducible builds:** the upstream build tool is pinned to a verified commit inside the
  Docker image, and generated artifacts persist across container restarts.
- **Observable long jobs:** build, quantize and compile steps stream progress live over
  Server-Sent Events.
- **Guardrails:** typed request schemas, status checks and tests around the API.

**Python · FastAPI · Docker · CUDA · Server-Sent Events**

[Source code](https://github.com/MinhThien-Pham/fastapi-mlc-docker) · [API reference](https://github.com/MinhThien-Pham/fastapi-mlc-docker/blob/main/docs/API_ENDPOINTS.md)

## Skills

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, C, SQL |
| Frontend | React, Vite, Tailwind CSS, TanStack Query, Chrome extensions (MV3) |
| Backend | Node.js, Express, FastAPI, Electron |
| Data | PostgreSQL, SQLite, Supabase, Drizzle ORM |
| Testing and delivery | Jest, Vitest, Playwright, GitHub Actions, Docker, Vercel |
