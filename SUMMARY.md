# Lab Summary: Artifacts & Outputs — Harmonic Haven

## Result: READY TO SHIP ✓

## Lab details

| Field | Value |
|-------|-------|
| Topic | GitHub Actions artifacts and outputs |
| Stack | React 18 + TypeScript + Vite + Vitest |
| App | Harmonic Haven (playlist manager) |
| Acceptance criteria | 5 |
| Attempts to pass | 1 |

## Verification

**Run:** https://github.com/lirone-iitc/lab06-artifacts-and-outputs/actions/runs/25435711733  
**Repo:** `lirone-iitc/lab06-artifacts-and-outputs`  
**Branch:** `main`

### Check 1: Run succeeded ✓
All 5 jobs completed with `conclusion: success`.

| Job | Duration | Result |
|-----|----------|--------|
| typecheck | ~1m10s | ✓ success |
| lint | ~1m | ✓ success |
| build | ~15s (after typecheck+lint) | ✓ success |
| test | ~1m | ✓ success |
| report | ~6s (after build+test) | ✓ success |

### Check 2: Behavior matches lab ✓
- `build-output` artifact uploaded: 46,662 bytes (dist/ with index.html + hashed JS bundle)
- `coverage-report` artifact uploaded: 23,825 bytes (full HTML coverage report)
- Both artifacts expire 2026-05-13 (7-day retention confirmed)
- `report` job downloaded both artifacts and printed file listing + "Pipeline complete."

### Check 3: Conventions ✓
- All actions pinned to major version tags (`@v4`)
- `npm ci` used in all jobs
- Every step has a `name:`
- `workflow_dispatch` included alongside `push` and `pull_request`
- No floating tags, no hardcoded values

> **Note:** GitHub issued a Node.js 20 deprecation warning for `@v4` actions (removal Sept 2026).
> This is a platform-level migration, not a workflow convention issue. No action needed for the lab.

## Files delivered

### Student receives
- `LAB.md` — goal, acceptance criteria, workflow diagram, hints
- `src/` — React TypeScript app (App, PlaylistItem, types, tests)
- `package.json`, `tsconfig.json`, `vite.config.ts`, `.eslintrc.json`
- `index.html`, `.gitignore`

### Instructor only
- `_solution/ci.yml` — reference workflow (not pushed to student repo)

## Instructor notes

_Add your own notes here before sharing the lab with students._
