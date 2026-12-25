# Saif Mohammed

**Full-Stack TypeScript Developer** · NestJS · Next.js · GraphQL · PostgreSQL
Bani Suwayf, Egypt · Remote-first · [saiff.mohammed1@gmail.com](mailto:saiff.mohammed1@gmail.com)

I build full-stack systems in TypeScript and spend most of my time on the two things that
decide whether a product survives: who can see what, and what happens when the second
customer arrives.

That has meant, so far: a multi-tenant e-commerce API in NestJS where tenant isolation is
enforced by PostgreSQL row-level security rather than by remembering a `where` clause; an
open-source storefront platform with JWT refresh rotation and TOTP two-factor
authentication; an Arabic RTL medical dashboard where a patient grants a doctor access to
one section of a record and nothing else; and a marketplace with auctions, reservations
and incubation tracking.

## What I work with

**Backend** NestJS · Node.js · Next.js API routes · Apollo Server · GraphQL · REST
**Data** PostgreSQL (including row-level security) · Knex · Mongoose/MongoDB · Redis
**Frontend** React · Next.js App Router · Tailwind CSS · Zustand · next-intl
**Security** JWT rotation · TOTP 2FA · RBAC · tenant isolation · rate limiting · audit logs
**Tooling** Docker · Jest · ESLint · Prettier · husky · GitHub Actions (in progress)

## Selected work

| Project | What it is | Stack |
|---|---|---|
| **SaaS E-Commerce Server** (private) | Multi-tenant platform: RLS isolation, subscription plans, Stripe webhook outbox, Bull queues, 161 migrations, 18 unit specs and 5 e2e suites | NestJS 11, PostgreSQL, Redis |
| [**modern-shop-platform**](https://github.com/Saif-Mohammed1/modern-shop-platform) | Open-source storefront platform, MIT, 47 stars, 316 commits, GraphQL layer over a 49-route REST API | Next.js 15, Apollo, PostgreSQL |
| **Ri'aya** (private) | Arabic RTL medical dashboard with doctor-to-patient section-level access | Next.js, Mongoose, next-intl |
| **birds-store** (private) | Marketplace with auctions, reservations and incubation tracking, six test suites | Next.js, Mongoose, Cloudinary |
| [**queryBuilder**](https://github.com/Saif-Mohammed1/queryBuilder) | TypeScript utility that turns query strings into safe, paginated Knex queries | TypeScript, Knex |

## Currently

- Adding CI and wider test coverage to the projects above (GitHub Actions, Vitest)
- Going deeper on PostgreSQL: query plans, indexing, row-level security
- Learning AWS by deploying a real service with infrastructure as code

## Elsewhere

[Portfolio](https://saif-mohammed.vercel.app) · [LinkedIn](https://linkedin.com/in/saif-mohammed1) · [Email](mailto:saiff.mohammed1@gmail.com)
