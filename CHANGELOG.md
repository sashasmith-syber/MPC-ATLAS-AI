# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for released versions.

## [Unreleased]

### Added
- Commercial readiness documentation set: `LICENSE.md` (proprietary license
  with music copyright terms), `SECURITY.md`, `SECURITY-AGENT.md`,
  `AI-POLICY.md`, `NOTICE.md`, `AGENTS.md`, `CONTRIBUTING.md`,
  `CODE_OF_CONDUCT.md`.
- `.github/` canonical configuration: CI workflow, `CODEOWNERS`, Dependabot
  configuration, pull request and issue templates.
- `.env.example` environment variable template and expanded `.gitignore`.

### Changed
- Rewrote `README.md` for the actual application (previously the AI Studio
  starter template).
- Replaced stale `jekyll-docker` and `webpack` workflows with a single CI
  pipeline (typecheck, tests, build on Node 20/22).
- `package.json`: added description, license field, and `typecheck`/`test`
  scripts.

### Security
- Documented existing hardening controls (key rotation, redaction, fail-closed
  backend, loopback-only development binding) in `SECURITY.md` and
  `SECURITY-AGENT.md`.

## [0.1.0] - 2026-12-31

### Added
- Initial public snapshot of Akai Atlas – MPC Mentor:
  React + Vite + TypeScript client with hardened Gemini client
  (`src/atlasClient.ts`, `src/apiKeyPool.ts`) and optional Node.js enforcement
  backend (`server/`) with session auth, Sanctuary policy engine, and audit
  logging.
