# Saif Mohammed

**Full-Stack Developer: TypeScript, NestJS, Next.js, GraphQL, PostgreSQL**

Bani Suwayf, Egypt · Remote · [saiff.mohammed1@gmail.com](mailto:saiff.mohammed1@gmail.com) · [GitHub](https://github.com/Saif-Mohammed1) · [Portfolio](https://saif-mohammed.vercel.app) · [LinkedIn](https://linkedin.com/in/saif-mohammed1)

I build complete applications on my own, end to end, in TypeScript: database schema, backend services, API, authentication, admin interface, deployment. Building applications since 2023, full-time and self-directed since May 2024.

Most of that time has gone into two problems that decide whether a product survives: who can see what, and what happens when the second customer arrives. That is why my work leans on multi-tenant isolation, JWT rotation, two-factor authentication and rate limiting rather than on landing pages.

English B1+, Arabic native. Open to remote roles, 40 hours a week.

---

## Work

### SaaS E-Commerce Server · NestJS 11, PostgreSQL, Redis
Multi-tenant platform where one codebase runs many storefronts. Tenant isolation enforced in PostgreSQL with row-level security, subscription plan enforcement, Stripe webhook outbox with checkout idempotency, Bull queues on Redis for webhooks, emails, notifications and subscription jobs. 161 migrations, 28 modules, 92 commits, with GitHub Actions running install, lint, type-check and build on every push.
<sub>Private repository. Happy to walk through it in an interview.</sub>

### [modern-shop-platform](https://github.com/Saif-Mohammed1/modern-shop-platform) · Next.js 15, Apollo GraphQL, PostgreSQL
Open-source storefront platform. MIT licensed, 47 stars, 316 commits. 38 migrations, 13 repositories over a shared transactional base class, 17 services, 12 GraphQL resolvers over a 49-route REST API, a 122-file React component layer, JWT rotation and TOTP 2FA.

### birds-store · Next.js, Mongoose, Cloudinary
Livestock marketplace with auctions, reservations, incubation tracking, admin tooling and SEO metadata. Six test files covering admin, database, shop, reservation, incubation and SEO.
<sub>Private repository.</sub>

### Ri'aya · Next.js, Mongoose, next-intl
Arabic RTL medical dashboard. Patients grant doctors access to specific sections of a record and nothing else. Full Arabic and English localisation.
<sub>Private repository.</sub>

### Open-source utilities · TypeScript
[queryBuilder](https://github.com/Saif-Mohammed1/queryBuilder) (8 stars) for safe paginated SQL with Knex, [rate-limit](https://github.com/Saif-Mohammed1/rate-limit) Redis/Lua middleware for Express and GraphQL, and [axios-config](https://github.com/Saif-Mohammed1/axios-config), a type-safe API client with automatic token refresh.

---

## Tools I reach for

TypeScript · NestJS · Next.js 15/16 · React 19 · Apollo GraphQL · PostgreSQL · Knex · Redis · Bull queues · Mongoose · TanStack Query · Zustand · Tailwind CSS · Docker · Jest · Vitest · GitHub Actions

I use AI coding tools daily as part of my workflow — mainly Antigravity, and Claude when needed — including repo-level AI instructions and skills, with architectural decisions and code review in my own hands.

## Currently

Strengthening test coverage and CI across my repositories, and learning AWS by deploying a real service instead of only a platform.
