# RankForge AI

## Overview

RankForge AI takes an e-commerce product page URL, captures and reproduces it, finds and profiles competitors for its keyword, scores the page with evidence, writes a blueprint and rebuilds the page section by section, then re-scores it. It is a pnpm TypeScript monorepo with a Next.js web studio, a capture/analysis worker and a preview service.

## Status (as of 30 Nov 2026)

- **Default branch:** `main`. **Last commit on it:** 22 Nov 2026.
- **Open PRs:** 0.
- **Summary:** Reproduces an e-commerce product page, analyses competitors and rebuilds it (TypeScript monorepo).

### Features built
- `apps/web` (Next.js studio), `apps/worker` (capture, competitors, analysis, blueprint, rebuild), `apps/preview`, shared `packages/`
- 25 test files (Vitest)
- Phases 0 to 6 built; Phase 7 hardening partly done (docs/STATUS.md)
- Deployed to Google Cloud Run for a demo (docs/STATUS.md); Dockerfiles per app and `cloudbuild.yaml`
- Docs: API, decisions, runbooks, feature flags, known issues, status

### Left to build / known gaps
- Phase 1 capture target not met (14 of 18 corpus pages within 2%)
- Phase 2 competitor target partly met; Phase 7 (9 of 10 unseen URLs) not run, needs search credits
- No Google sign-in for the Workspace; WooCommerce and Magento untested on live stores
- Free-tier Gemini quota and SERP credits limit live runs (docs/KNOWN_ISSUES.md)
- No GitHub Actions CI; no README before this one
- Studio usability not yet tested with a real person

## Tech stack

TypeScript, Next.js, Node.js, pnpm workspaces, Firestore (or file store), Gemini API, SerpApi, Docker, Google Cloud Run / Cloud Build.

## Getting started

```bash
pnpm install
# put SERP_API_KEY and GEMINI_API_KEY in .env.local (git-ignored)
# optional: start the Firestore emulator and set FIRESTORE_EMULATOR_HOST
pnpm --filter @rankforge/worker exec tsx src/index.ts   # worker
pnpm lint && pnpm typecheck && pnpm test   # Vitest
```

**Environment variables (names only):** SERP_API_KEY, GEMINI_API_KEY, SERP_PROVIDER, FIRESTORE_EMULATOR_HOST, FEATURE_IMAGE_GENERATION (see docs/FEATURE_FLAGS.md).

## Deployment

Cloud Run in `asia-south1` via `cloudbuild.yaml` and per-app Dockerfiles; see docs/RUNBOOK.md and docs/DEMO-RUNBOOK.md.

## Project structure

- `apps/web/`: Next.js studio
- `apps/worker/`: pipeline worker
- `apps/preview/`: preview service
- `packages/`: shared code
- `docs/`: status, API, runbooks, decisions
- `scripts/`: helper scripts

## Open PRs

None open as of 30 Nov 2026.

## Ownership

Maintained by Karan Bhatt / Ideentrix.
