# Vault — Goal-Driven Savings App

A full-stack personal finance web application designed to encourage financial discipline through savings goals, progress tracking, and reward-based incentives.

Developed collaboratively as part of the Fall 2026 Software Engineering course at Georgia State University.

## Key Features

- Secure authentication using Google OAuth.
- Personalized expense questionnaire.
- Savings goal creation and progress tracking.
- Financial dashboard.
- Goal-based reward system.
- Stripe subscription billing and checkout integration.
- Automated goal settlement.
- Unit and end-to-end testing infrastructure.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Next.js API Routes |
| Authentication | NextAuth.js, Google OAuth |
| Database | PostgreSQL, Neon |
| ORM | Prisma |
| Payments | Stripe |
| Testing | Vitest, Playwright |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## Individual Contributions — Sumit Dahiya

My primary responsibility was Stream C: Billing and Subscription Management.

- Developed Stripe Checkout Session integration.
- Worked on premium subscription billing.
- Implemented server-side checkout functionality.
- Configured Stripe sandbox products and pricing.
- Added two unit tests for checkout session functionality.
- Contributed to technical documentation and collaborative development.
- Used Git branches, commits, and pull requests for feature integration.

**Feature contribution:** [Stripe Billing and Checkout Session — Pull Request #3](https://github.com/itsmep4rth/vault-savings-app/pull/3)

## Reward Tiers

| Plan | Reward on Completed Goal |
|---|---:|
| Free | 1% |
| Premium | 3% |

Users must fully complete their savings goals to qualify for rewards under the application's proposed reward model.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/sumitdahiyaaaaa/vault-savings-app.git
cd vault-savings-app
npm install
```

Configure the required environment variables using `.env.example`.

Start the development server:

```bash
npm run dev
```

## Development Team

- Jemor Colin Ballentine — [@cballent](https://github.com/cballent)
- Parth M. Chavan — [@itsmep4rth](https://github.com/itsmep4rth)
- Sumit Dahiya — [@sumitdahiyaaaaa](https://github.com/sumitdahiyaaaaa)
- Sanjar Yakshimuradov — [@sunjulyq](https://github.com/sunjulyq)

## Academic Context

- **University:** Georgia State University
- **Course:** Software Engineering
- **Semester:** Fall 2026

This repository is a personal fork of the original collaborative project, highlighting my individual software engineering contributions.

## Project Status

Academic software engineering prototype. Stripe payments are intended for sandbox testing.
