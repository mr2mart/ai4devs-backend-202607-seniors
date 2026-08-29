# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

LTI - a full-stack candidate/talent tracking system. React frontend (Create React App) + Express/TypeScript backend + Prisma ORM over PostgreSQL. This is a training exercise codebase (AI4Devs backend course), so some parts are intentionally minimal or inconsistent (see Known quirks below).

## Commands

All commands below are run from the `backend/` or `frontend/` directory — there is no root-level build/test script.

### Backend (`backend/`)

```sh
npm run dev          # start with ts-node-dev (auto-reload), reads src/index.ts
npm run build         # tsc compile to dist/
npm start             # run compiled dist/index.js
npm run start:prod    # build then start
npm test              # run Jest (ts-jest); no test files currently exist in the repo
npm run prisma:generate  # regenerate Prisma client after schema changes
```

Server listens on `http://localhost:3010` (hardcoded in `src/index.ts`); frontend dev server expects it there and is the only allowed CORS origin (`http://localhost:3000`).

### Frontend (`frontend/`)

```sh
npm start   # react-scripts dev server on :3000
npm run build
npm test    # jest --config jest.config.js
```

### Database (Docker + Prisma)

```sh
docker-compose up -d      # start Postgres (localhost:5432, see .env / docker-compose.yml for credentials)
docker-compose down
cd backend
npx prisma generate
npx prisma migrate dev    # apply/create migrations
ts-node seed.ts           # seed sample data (backend/prisma/seed.ts)
```

The Prisma datasource URL in `backend/prisma/schema.prisma` is currently a hardcoded connection string rather than `env("DATABASE_URL")` — check this file before assuming `.env`'s `DATABASE_URL` is what's actually used.

## Architecture

The backend follows a layered structure, but not a strict clean-architecture separation — some layers reach past their neighbors:

- `src/routes/` — Express routers. `candidateRoutes.ts` calls `addCandidate` from the *service* directly for POST but delegates GET to the *controller*; this inconsistency is pre-existing, not a pattern to extend.
- `src/presentation/controllers/` — HTTP-facing handlers (parse req, set status codes, catch errors).
- `src/application/services/` — business orchestration (`candidateService.ts`) and cross-cutting services (`fileUploadService.ts` for multer uploads).
- `src/application/validator.ts` — manual regex-based validation for candidate payloads (name/email/phone/date/address, nested education/experience/CV). No schema library (zod/joi) is used; new fields need a matching validator added by hand.
- `src/domain/models/` — these are **not** Prisma models; they are hand-written classes (e.g. `Candidate.ts`) that wrap a `PrismaClient` instance directly and implement their own `save()` / `findOne()` methods (an ad-hoc active-record layer on top of Prisma). There's no separate repository/infrastructure layer despite the README describing one — Prisma calls happen directly inside these domain model classes.
- `backend/prisma/schema.prisma` — source of truth for the relational model: `Candidate` → `Education`/`WorkExperience`/`Resume`/`Application`; `Company` → `Employee`/`Position`; `InterviewFlow`/`InterviewStep`/`InterviewType` define configurable interview pipelines; `Application` ties a `Candidate` to a `Position` and tracks `currentInterviewStep`; `Interview` records a single interview event with `result`/`score`.
- `backend/api-spec.yaml` — OpenAPI spec for the candidate endpoints; check it when changing request/response shapes for `/candidates`.

Only the `Candidate` resource has a full vertical slice (route → controller → service → domain model) implemented; the other Prisma models (`Company`, `Position`, `Interview`, etc.) exist in the schema but have no corresponding application code yet.

The frontend (`frontend/src/`) is a small CRA app: `components/` (`AddCandidateForm.js`, `FileUploader.js`, `RecruiterDashboard.js`) call `services/candidateService.js`, which talks to the backend's `/candidates` and `/upload` endpoints.

## Known quirks worth knowing before editing

- `frontend/src/App.js` and `frontend/src/App.tsx` both exist — the codebase is mid-migration from JS to TS; check which one is actually wired up (`index.tsx`) before editing "the" App component.
- `backend/src/domain/models/Candidate.ts` instantiates its own `new PrismaClient()` rather than reusing the one attached to `req.prisma` in `src/index.ts` — the two are not the same connection pool.
- There are no test files yet despite Jest being fully configured on both frontend and backend.
