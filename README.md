# Smart Question Bank

A question bank for SSC, HSC and university admission preparation. Contributors add questions, reviewers approve them, and students practise with mock tests.

Live: https://qb-rho.vercel.app

## Features

- MCQ, CQ and written question types, with LaTeX math
- Browse and filter by segment, group, subject, chapter, topic and board
- Admission exam structure: institutes, units and exams
- Contributor dashboard with bulk JSON import
- Review queue for approving or rejecting questions
- Question sets, mock tests and bookmarks

## Tech stack

- Next.js (App Router), React, TypeScript
- PostgreSQL (Neon) with Drizzle ORM
- Zod, KaTeX, Cloudinary

## Getting started

```bash
git clone https://github.com/abirabdullahs/qb.git
cd qb
npm install
cp .env.example .env.local
npm run db:migrate
npm run db:seed
npm run dev
```

Set `DATABASE_URL`, `AUTH_SECRET` and, for image uploads, the Cloudinary values in `.env.local`.

## Author

[Abir Abdullah](https://github.com/abirabdullahs), CSE, BUET
