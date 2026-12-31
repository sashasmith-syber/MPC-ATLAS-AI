<div align="center">

# Akai Atlas – MPC Mentor

**AI-powered mentor for Akai MPC music production.**

> Your personal digital sensei for the Akai MPC ecosystem: sampling, sequencing,
> sound design, mixing, music theory, and personalized iterative lessons —
> powered by Google Gemini.

</div>

## About

Akai Atlas is a React + TypeScript single-page app with an optional hardened
Node.js enforcement backend. It provides:

- **Conversational MPC mentoring** across all modern MPC hardware and MPC 2.x
  software (sampling/chopping, warping, keygroups, sequencing, Song Mode,
  effects, mixing, MIDI connectivity, troubleshooting).
- **Creative modules** — chord progression and drum pattern generation,
  bassline ideation, sound-design "prescriptions", adaptive lesson paths.
- **Hardened AI client** — API-key rotation with cooldown/quarantine, retries
  with failover, prompt-injection filtering, rate limiting, secret redaction.
- **Enforcement backend (`server/`)** — loopback-only development server with
  session issuance, a Sanctuary policy engine (`config/protos_sanctuary.json`),
  audit logging, and a fail-closed production mode.

## Documentation

| Document | Purpose |
| -------- | ------- |
| [LICENSE.md](LICENSE.md) | Proprietary commercial license (incl. music copyright terms) |
| [SECURITY.md](SECURITY.md) | Vulnerability reporting & security architecture |
| [SECURITY-AGENT.md](SECURITY-AGENT.md) | Mandatory security rules for AI coding agents |
| [AI-POLICY.md](AI-POLICY.md) | AI usage, data handling & transparency policy (model card) |
| [NOTICE.md](NOTICE.md) | Third-party attributions & trademarks |
| [AGENTS.md](AGENTS.md) | Instructions for AI agents working on this repo |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community standards |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

## Quick start

**Prerequisites:** Node.js 20+ (developed on Node 22)

```bash
npm install
cp .env.example .env.local   # then fill in your Gemini API key(s)
npm run dev                  # Vite dev server on http://localhost:3000
```

Set `GEMINI_API_KEY` (and optionally `GEMINI_API_KEY_2`, `GEMINI_API_KEY_3`
for the rotation pool) in `.env.local`.

### Other commands

```bash
npm run typecheck   # TypeScript check (tsc --noEmit)
npm test            # Vitest suite
npm run build       # Production build to dist/
npm run preview     # Preview the production build
```

### Enforcement backend (optional)

```bash
# Development: loopback-only (127.0.0.1), no provider secrets leave the process
npx tsx server/index.ts

# Production: fails closed unless ATLAS_AUTH_MODE=external and a Sanctuary
# policy is readable. See server/index.ts and SECURITY.md.
```

## Configuration

All settings are environment variables — see [.env.example](.env.example):

| Variable | Purpose |
| -------- | ------- |
| `GEMINI_API_KEY` (+ `_2`, `_3`) | Gemini API keys for the rotation pool |
| `ATLAS_ENV` | `development` (default) or `production` |
| `ATLAS_AUTH_MODE` | Must be `external` in production (fail-closed) |
| `ATLAS_HOST` / `ATLAS_PORT` | Backend bind address/port (loopback in dev) |
| `ATLAS_ALLOWED_ORIGIN` | CORS allowlist for the backend |
| `ATLAS_POLICY_DIR` / `ATLAS_SANCTUARY_POLICY` | Sanctuary policy location |

## Security hardening

- **Key management** (`src/apiKeyPool.ts`): round-robin rotation, exponential
  cooldown on 429/quota errors (30s → 15min cap), permanent session quarantine
  for invalid keys.
- **Resilient requests** (`src/atlasClient.ts`): up to 3 retries rotating to a
  fresh key, jittered backoff, 45s per-attempt deadline.
- **Runtime key injection (recommended for production):** serve keys via
  `window.__ATLAS_KEYS__` so they are never baked into the bundle:
  ```html
  <script>window.__ATLAS_KEYS__ = ["<from-secret-store>"];</script>
  ```
- **Filtering & limits:** prompt-injection blocking, 8k-char input cap,
  2,048-token output cap, audio MIME allowlist (≤10MB), token-bucket rate
  limiting (burst 3, ~1 req/2s sustained).
- **Redaction:** raw keys are scrubbed from console logs and error messages.
- **Fail-closed backend:** production startup requires external auth and a
  readable Sanctuary policy; the dev server binds to loopback only.

> ⚠️ Any key shipped to a browser can be extracted by determined users. For
> production, prefer a thin server proxy that injects keys at runtime and
> restrict Google Cloud keys by HTTP referrer.

## Project layout

```
index.tsx               # App entry & UI (React)
src/atlasClient.ts      # Hardened Gemini client (rotation, retries, filters)
src/apiKeyPool.ts       # Key pool, cooldown/quarantine, redaction
server/                 # Enforcement backend (auth, Sanctuary policy, audit)
  auth/                 #   Session issuance & authorization
  protos/               #   Sanctuary policy engine & packet contracts
  routes/enforce.ts     #   /api/enforce pipeline
  providers/gemini.ts   #   Server-side provider adapter
shared/contracts/       # Shared protocol contracts
config/protos_sanctuary.json  # Sanctuary policy configuration
tests/                  # Test fixtures & suites
.github/                # CI workflows, templates, CODEOWNERS, Dependabot
```

## License & legal

This project is **proprietary / commercially licensed** — it is not open
source. See [LICENSE.md](LICENSE.md) for application-code terms, music
copyright responsibilities, and AI-output terms. Third-party attributions are
in [NOTICE.md](NOTICE.md).

Akai and MPC are trademarks of their respective owners; this is an independent
project with no affiliation to Akai.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). AI-assisted contributions must follow
[AGENTS.md](AGENTS.md) and [SECURITY-AGENT.md](SECURITY-AGENT.md).

## Code of Conduct

By participating, you agree to abide by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Security

Found a vulnerability? Please **do not open a public issue** — follow
[SECURITY.md](SECURITY.md).
