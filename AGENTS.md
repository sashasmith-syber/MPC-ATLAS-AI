# AGENTS.md — Instructions for AI Coding Agents

This repository is **Akai Atlas – MPC Mentor**, a proprietary, AI-powered
React + TypeScript app. If you are an AI agent (Copilot, Cursor, CI bot, or
other automated contributor) working here, read this file first, together with
[SECURITY-AGENT.md](SECURITY-AGENT.md) (mandatory security rules) and
[AI-POLICY.md](AI-POLICY.md).

## Architecture overview

- **Client:** `index.tsx` (React 19 entry/UI), `src/atlasClient.ts` (hardened
  Gemini client), `src/apiKeyPool.ts` (API-key rotation/quarantine/redaction).
- **Build:** Vite 6 + TypeScript, entry `index.html` → `/index.tsx`.
  Path alias `@/*` → repo root.
- **Backend (optional):** `server/` — zero-dependency Node `http` enforcement
  backend: session auth (`auth/`), Sanctuary policy engine (`protos/`,
  configured by `config/protos_sanctuary.json`), audit log, `/api/enforce`
  route, Gemini provider adapter. Contracts shared via `shared/contracts/`.
- **Tests:** Vitest; fixtures in `tests/`.

## Commands

```bash
npm install          # install dependencies (npm ci in CI)
npm run dev          # Vite dev server, port 3000
npm run typecheck    # tsc --noEmit
npm test             # vitest run
npm run build        # production build
```

Always run `npm run typecheck` and `npm test` after changing TypeScript, and
`npm run build` before opening a PR.

## Conventions

- TypeScript strict-compatible style; ES modules (`"type": "module"`).
- Server code uses only Node built-ins — **do not add dependencies** without
  maintainer approval.
- Keep secrets out of source; use `.env.local` (gitignored) or
  `.env.example` placeholders. See [SECURITY-AGENT.md](SECURITY-AGENT.md).
- The backend must stay loopback-only in development and fail closed in
  production. Do not weaken these controls.
- The blueprint/policy text for the mentor persona lives in
  `server/blueprint.ts` (server-only); avoid duplicating policy text into
  client code.

## Licensing & content

- This repo is proprietary. Do not relicense, and do not remove
  [LICENSE.md](LICENSE.md) or [NOTICE.md](NOTICE.md).
- Do not generate or insert copyrighted music content (lyrics, samples,
  protected melodies) into code, docs, or fixtures.

## Pull requests

- Keep changes focused; describe security-relevant changes explicitly in the
  PR description (the PR template asks for this).
- Never commit secrets or `.env` files; CI will reject them.
