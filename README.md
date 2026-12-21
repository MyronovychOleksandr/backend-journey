# Backend Journey

My path from frontend to backend development with Node.js.

I'm a middle frontend developer (JavaScript/TypeScript) building backend
skills through a structured 26-week self-study program: 15 hours a week,
theory from primary sources, and hands-on practice in every module.

## Goal

Become a backend Node.js developer who can design, build, test and deploy
production-ready APIs: from HTTP and the event loop to databases, security,
Docker and deployment.

## Roadmap

| Weeks | Module | Status |
| --- | --- | --- |
| 1 | Networking and HTTP from the server side | ⬜ |
| 2–5 | Node.js core: event loop, modules, fs, streams, http | ⬜ |
| 6–8 | REST APIs with Fastify | ⬜ |
| 9–15 | SQL, PostgreSQL, ORM | ⬜ |
| 16–17 | Authentication and security | ⬜ |
| 18 | Testing strategy and CI | ⬜ |
| 19 | Linux and SSH | ⬜ |
| 20–21 | Docker, VPS, deployment | ⬜ |
| 22–26 | Capstone project: BookIt | ⬜ |

⬜ not started · 🟨 in progress · ✅ done

## Repository structure

- `week-01/` … `week-05/` — standalone exercises (CLI tools, an HTTP server without frameworks)
- Larger projects live in separate repositories:
    - `api-notes` — an API that grows module by module (weeks 6–21)
    - `bookit` — a booking API, the capstone project (weeks 22–26)

## How I work

- Every week gets its own branch and one pull request with a description:
  what was done, what I learned, what was hard, how to verify it.
- Small, focused commits following Conventional Commits.
- Tests from week 5 onward: every new endpoint ships with tests.

## Stack

Node.js 24 LTS · TypeScript · Fastify · PostgreSQL · Prisma/Drizzle ·
Zod · node:test/Vitest · Docker · GitHub Actions