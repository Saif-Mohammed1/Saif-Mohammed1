# Saif Mohammed

**Full-Stack Developer: TypeScript, NestJS, Next.js, GraphQL, PostgreSQL**

Bani Suwayf, Egypt · Remote · [saiff.mohammed1@gmail.com](mailto:saiff.mohammed1@gmail.com) · [GitHub](https://github.com/Saif-Mohammed1) · [Portfolio](https://saif-mohammed.vercel.app) · [LinkedIn](https://linkedin.com/in/saif-mohammed1)

I build complete applications on my own, end to end, in TypeScript: database schema, backend services, API, authentication, admin interface, deployment. Three years of it, full-time since May 2024.

Most of that time has gone into two problems that decide whether a product survives: who can see what, and what happens when the second customer arrives. That is why my work leans on multi-tenant isolation, JWT rotation, two-factor authentication and rate limiting rather than on landing pages.

English B1+, Arabic native. Open to remote roles, 40 hours a week.

---

## Work

### SaaS E-Commerce Server · NestJS 11, PostgreSQL, Redis
Multi-tenant platform where one codebase runs many storefronts. Tenant isolation enforced in PostgreSQL with row-level security, subscription plan enforcement, Stripe webhook outbox with checkout idempotency, BullMQ queues with eight consumers. 161 migrations, 28 modules, 92 commits, with GitHub Actions running install, lint, type-check and build on every push.
<sub>Private repository. Happy to walk through it in an interview.</sub>

### [modern-shop-platform](https://github.com/Saif-Mohammed1/modern-shop-platform) · Next.js 15, Apollo GraphQL, PostgreSQL
Open-source storefront platform. MIT licensed, 47 stars, 316 commits. 38 migrations, 13 repositories over a shared transactional base class, 17 services, 12 GraphQL resolvers over a 49-route REST API, a 122-file React component layer, JWT rotation and TOTP 2FA.

### birds-store · Next.js, Mongoose, Cloudinary
Livestock marketplace with auctions, reservations, incubation tracking, admin tooling and SEO metadata. Six test files covering admin, database, shop, reservation, incubation and SEO.
<sub>Private repository.</sub>

### Ri'aya · Next.js, Mongoose, next-intl
Arabic RTL medical dashboard. Patients grant doctors access to specific sections of a record and nothing else. Full Arabic and English localisation.
<sub>Private repository.</sub>

### [queryBuilder](https://github.com/Saif-Mohammed1/queryBuilder) · TypeScript, Knex
Turns a query string into safe, paginated SQL: whitelisted filters and sorts, joins with JSON aggregation, full-text search, pagination metadata.

### fashFlash · Next.js, Mongoose, NextAuth, Stripe
Multi-role commerce application with customer and admin flows, Stripe checkout, Cloudinary uploads, Docker. 60 commits.

---

## Tools I reach for

TypeScript · NestJS · Next.js · React · Apollo GraphQL · PostgreSQL · Knex · Redis · Mongoose · Docker · Jest · Tailwind CSS

## Currently

Repairing the test suites in the projects above and adding them to CI, and learning AWS by deploying a real service instead of only a platform.
