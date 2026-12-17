# Bidyut Hazra

**Backend-focused full-stack developer** · Kolkata, India

I build web applications and APIs with JavaScript, TypeScript, Node.js, React and Laravel. I'm particularly interested in how software behaves when things go wrong: concurrent requests, expired sessions, interrupted connections and inconsistent data.

[Portfolio](https://portfolio-brown-one-98.vercel.app) · [Portfolio source](https://github.com/strengerx/portfolio) · [GitHub projects](https://github.com/strengerx?tab=repositories)

---

## Selected work

### [sAuth](https://github.com/strengerx/sAuth) — Authentication engineering

An Express authentication service that separates user persistence from session state.

- MongoDB stores users; Redis stores refresh sessions and shared rate-limit counters.
- Atomic Lua scripts handle token rotation and revoke sessions on refresh-token reuse.
- JWT verification enforces token type, algorithm, issuer and audience.
- Includes dependency readiness checks, an OpenAPI contract and 18 regression tests verified against a real Redis server.

**Stack:** Node.js · Express · MongoDB · Redis · JWT · Zod

### [Procrastinator's Roastmaster](https://github.com/strengerx/procrastinators-roastmaster) — Chrome extension

A local-first productivity tool that measures active browsing time and delivers configurable interventions.

- Handles Manifest V3 background-worker suspension using persistent local state and browser events.
- Uses Shadow DOM overlays, browser notifications and network-level focus rules.
- Includes a dashboard, configurable tracking and developer controls for testing timing behavior.

**Stack:** JavaScript · Chrome Extension APIs · Manifest V3

### [EMS Server](https://github.com/strengerx/ems-server) + [EMS Agent](https://github.com/strengerx/ems-agent) — Device authorization and synchronization

A two-repository reference project exploring authenticated device communication and consent-based activity collection.

- Admin-only management, unique revocable device credentials and server-verified ownership.
- Foreground consent, authenticated heartbeats and SQLite-backed activity batches.
- Separates device credentials from administrator credentials and minimizes collected activity data.
- Includes 14 access-control and agent-security regression tests across the two repositories.

**Stack:** Node.js · Express · MongoDB · SQLite · Zod

### [B2B MTO](https://github.com/strengerx/b2b-mto) — Modular catalog API

A modular Express backend organized around authentication, users, brands, categories and a product module under development. It explores reusable services, request validation, API documentation and integration-test tooling.

**Stack:** Node.js · Express · MongoDB · Mongoose · Zod · Swagger · Supertest

---

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Languages | JavaScript, TypeScript, PHP |
| Frontend | React, Vite, Tailwind CSS |
| Backend | Node.js, Express, Laravel |
| Data & state | MongoDB, MySQL, Redis, SQLite |
| API design & testing | REST, OpenAPI, Zod, Vitest, Supertest |
| Development | Git, GitHub Actions, Docker Compose |

## Current interests

- Database concurrency, transaction isolation and failure recovery
- Distributed authentication, idempotency and reliable synchronization
- Building maintainable backend systems and exploring NestJS

I care about clear architecture, honest documentation, reproducible tests and understanding the trade-offs behind implementation decisions.

