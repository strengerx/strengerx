# Hi, I’m Bidyut Hazra

I’m a full-stack web developer based in Kolkata, India. I build web interfaces with React and TypeScript, and APIs with Node.js and Laravel. I’m especially interested in what happens between requests: how a login stays valid, how a server knows a device is still online, and how a browser extension remembers where it left off.

## Selected projects

### sAuth · Authentication and session management

What happens if two requests try to refresh the same session at once? In sAuth, MongoDB stores user records and Redis tracks the current refresh token for each session. A Lua script checks and replaces the token in a single operation. If an old token reappears, the service revokes the session. The repository walks through login, refresh, and logout, and includes regression tests for the authentication flow. [Explore sAuth](https://github.com/strengerx/sAuth)

### Procrastinator’s Roastmaster · Chrome extension

I built a Chrome extension that gives me a hard time for spending too long on YouTube. It counts active browsing time, pauses when I switch away, and puts the roast directly over the page, even in fullscreen. Chrome can suspend an extension’s background worker, so the tracker saves its state locally and resumes from browser events. The developer controls let you simulate five minutes of browsing and see the result immediately. [Try Roastmaster](https://github.com/strengerx/procrastinators-roastmaster)

### B2B MTO · Product catalog API

This Express API manages products, brands, categories, and users. A catalog request passes through Zod validation before the service and database layers handle it. If you want to explore the project, start the server and open `/api-docs` for the interactive Swagger reference. The integration tests use Supertest and an in-memory MongoDB instance. [Explore B2B MTO](https://github.com/strengerx/b2b-mto)

### EMS Server · Device registration and activity tracking

This backend connects employees, registered devices, and activity records. Devices send periodic heartbeats so the server can track when they were last online. They can also submit activity in batches, with each record tied to a device and employee. The project combines REST endpoints for those workflows with Socket.IO for real-time communication. [Explore EMS Server](https://github.com/strengerx/ems-server)

## Tools I work with

| Area | Tools |
| --- | --- |
| Frontend | React, TypeScript, JavaScript, Vite, Tailwind CSS |
| Backend | Node.js, Express, PHP, Laravel |
| Data and sessions | MySQL, MongoDB, Mongoose, Redis |
| API design and testing | OpenAPI, Swagger UI, Zod, Vitest, Supertest |

## Frontend work

My portfolio is built with React and Vite. It uses CSS custom properties for the visual design and Framer Motion for the mobile menu and opening animation. The project descriptions live in a separate data file, so I can update the content without editing the components. [Browse the portfolio source](https://github.com/strengerx/portfolio)
