<div align="center">

# SpringLaunch

**A production-ready Spring Boot 3 + React SaaS starter kit.**
Authentication, sessions, roles, admin tools, Docker and tests — already built.

`Java 21` · `Spring Boot 3.5` · `Spring Security 6` · `React 19` · `TypeScript` · `MySQL 8` · `Docker`

[**Get the full source →**](https://hwmich5.gumroad.com/l/springlaunch) · [Product page & screenshots](https://hwmich5.gumroad.com/l/springlaunch)

[![SpringLaunch — Spring Boot 3 + React SaaS starter kit](assets/cover.png)](https://hwmich5.gumroad.com/l/springlaunch)

</div>

---

> **This repository is a showcase, not the source.** It documents what SpringLaunch is, how the authentication layer is designed, and how to try it. The full codebase (backend + frontend + Docker + tests + docs) ships as a commercial starter kit on Gumroad — see [Pricing](#pricing). There is no source code in this repository.

## What this is

Every SaaS starts with the same 80%: sign-up, sign-in, sessions, password reset, roles, an admin view, configuration, and a deploy that actually works. SpringLaunch gives you that 80% as clean, tested, documented code you can read in an afternoon.

- **Real authentication, not placeholders** — JWT access tokens, rotating refresh tokens with reuse detection, hashed single-use email tokens, BCrypt, account disable, session revocation.
- **Both halves of the stack** — a documented REST API *and* the React app that consumes it: landing page, auth screens, dashboard, security settings, admin console.
- **Runs in one command** — the `dev` profile boots on embedded H2 with two demo accounts. No database install, no SMTP server, no Docker required.
- **Production ready** — multi-stage Dockerfiles, MySQL profile, Flyway migrations, health probes, rate limiting, strict validation, RFC 9457 errors, CI workflow.
- **Tests that prove it** — integration tests cover register → verify → login → rotate → reuse-detection → logout, password reset, admin permissions and validation.

## Screenshots

From the product page on Gumroad:

[![What's inside SpringLaunch — feature matrix](assets/whats-inside.png)](https://hwmich5.gumroad.com/l/springlaunch)

[![Refresh token rotation and reuse detection — auth flow](assets/auth-flow.png)](https://hwmich5.gumroad.com/l/springlaunch)

## Authentication design in one screen

```
client ──login──▶ API ──► access JWT (15 min)
                     └──► refresh token (opaque, 7 days)
                          stored as SHA-256 hash, grouped in a per-device "family"

client ──refresh(R)──▶ API ──► R marked consumed, successor S issued in the same family
                          │
                          └─ if R is presented again (replay/theft)
                             → whole family revoked, audit event written
```

- Access tokens are stateless; the request path never hits the database.
- Refresh tokens are opaque and only ever stored hashed, so a database leak cannot be replayed.
- Rotation gives theft detection with no Redis and no token blacklist.
- A short grace window plus a single-flight refresh on the client keeps parallel 401s from logging users out.

The full design notes live in the kit (`docs/ARCHITECTURE.md`), with the longer write-up published as the article *Refresh token rotation with reuse detection in Spring Boot 3.5*.

## Feature list

| Area | Details |
|---|---|
| Auth | Register, login, logout, refresh rotation, email verification, password reset & change |
| Security | Spring Security 6, stateless JWT, BCrypt, role guards, CORS, rate limiting, security headers |
| Users | Profile update, active session list, per-session revoke, sign out everywhere, audit history |
| Admin | Paginated user search, role changes, enable/disable, dashboard counters |
| Data | Spring Data JPA, MySQL 8 / H2, Flyway migrations, JPA auditing, `open-in-view=false` |
| API | OpenAPI 3 + Swagger UI, RFC 9457 problem responses, field-level validation errors |
| Frontend | React 19, TypeScript (strict), Vite 6, Tailwind 4, protected routes, single-flight refresh |
| Ops | Actuator health/liveness/readiness, Docker Compose, GitHub Actions CI |

## Try it before you buy

The `dev` profile needs **JDK 21** and **Node 20+** — no database, no SMTP, no Docker. These commands run against the kit you download from [Gumroad](https://hwmich5.gumroad.com/l/springlaunch); this repository itself contains no code.

```bash
# API — http://localhost:8080 (Swagger: /swagger-ui.html)
cd backend && ./mvnw spring-boot:run

# Web — http://localhost:5173
cd frontend && npm install && npm run dev
```

| Role  | Email                    | Password    |
|-------|--------------------------|-------------|
| User  | `demo@springlaunch.dev`  | `Demo1234!` |
| Admin | `admin@springlaunch.dev` | `Admin1234!`|

Or the whole stack:

```bash
cp .env.example .env      # set JWT_SECRET
docker compose up --build # web :3000 · api :8080 · mailpit UI :8025
```

## API at a glance

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | — | Create an account |
| POST | `/api/auth/login` | — | Get access + refresh tokens |
| POST | `/api/auth/refresh` | — | Rotate the token pair |
| POST | `/api/auth/logout` | — | Revoke one refresh token |
| POST | `/api/auth/verify-email` | — | Confirm an email address |
| POST | `/api/auth/forgot-password` | — | Send a reset link |
| GET | `/api/me/sessions` | Bearer | List active devices |
| DELETE | `/api/me/sessions/{id}` | Bearer | Revoke one device |
| GET | `/api/admin/users` | ADMIN | Search users |
| PATCH | `/api/admin/users/{id}/role` | ADMIN | Change role |

The full reference ships with the kit (`docs/API.md`) plus a ready-to-run Postman collection.

## Pricing

| | Personal | Team |
|---|---|---|
| Price | **$29** | **$79** |
| Developers | 1 | up to 10 |
| Personal, commercial and client projects | ✅ | ✅ |
| Source code (backend + frontend), Docker, tests, docs | ✅ | ✅ |
| Free updates | ✅ | ✅ |
| Priority support, invoice on request | — | ✅ |

**[Buy on Gumroad →](https://hwmich5.gumroad.com/l/springlaunch)** · 14-day money-back guarantee

One purchase covers unlimited personal, commercial and client projects (Team: up to 10 developers). You may not resell or redistribute the kit itself as a template or competing boilerplate.

## What it is not

- Not a hosted service — you get the source code and run it yourself.
- Not a no-code builder, and not a Next.js/Node template.
- Deliberately small: no Stripe billing, no social login, no multi-tenancy, no Kubernetes.

Roadmap lives on the product page — vote with a reply to your receipt.

## License

The full SpringLaunch kit is sold under a commercial license (one developer, unlimited personal, commercial and client projects; resale or redistribution of the kit itself is not permitted). That license and its terms are included in the download.

This repository contains **documentation and images only** — no source code — and grants no right to the SpringLaunch source code. Screenshots and text here are © 2026 SpringLaunch, reproduced from the product page.
