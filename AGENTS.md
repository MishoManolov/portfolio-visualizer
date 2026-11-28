# portfolio-visualizer: agent instructions

Purpose: a portfolio tree visualizer (React, Vite, TypeScript, managed with bun). CLAUDE.md describes the two node types (the stored PortfolioNode and the derived ComputedNode), the reducer in hooks/usePortfolio.ts and the tree utilities.

There is no test suite yet, so a bug fix cannot be proved by a failing test first: review and the person
merging are the main checks. The `backend/` folder is a separate Node server and is not covered by the
checks below.

Definition of done: the build passes and behaviour described in README.md still holds.

## Checks

The build passed on 2026-11-28:

```bash
sh -c 'bun install --frozen-lockfile && bun run build'
```

`bun run lint` fails today with 6 existing errors and 1 warning (checked 2026-11-28). Fixing them is a good
first task, after which lint can join the checks.

## Protected paths

Ask the owner before changing any of these. The list is **not yet enforced** by any tool.

- `.factory/**` (this folder no longer exists)
- `package.json`
- `bun.lock`
- `backend/**`
- `.env*`
