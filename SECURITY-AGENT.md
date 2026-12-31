# Security Rules for AI Agents

This document defines mandatory security constraints for AI coding agents
(Copilot, Cursor, CI bots, or any automated contributor) working in this
repository. These rules supplement [AGENTS.md](AGENTS.md) and
[SECURITY.md](SECURITY.md). Violating any rule below is a release-blocking
issue.

## Secrets & credentials

1. **Never commit secrets.** No API keys, tokens, passwords, or `.env` values
   may be committed, printed in full, or included in logs, patches, or PR
   descriptions. `.env`, `.env.local`, and `.env.*` are gitignored — keep it
   that way (only `.env.example` may be tracked, with placeholder values).
2. **Never bake provider keys into the client bundle.** Do not add new
   `define` entries or code paths that embed `GEMINI_API_KEY*` into the
   Vite bundle. Runtime injection (`window.__ATLAS_KEYS__`) or a server-side
   proxy is the only acceptable production pattern.
3. **Never print or exfiltrate key material.** When debugging key handling,
   use redacted output only (`redactSecrets` in `src/apiKeyPool.ts`).
4. If you accidentally introduce a secret, **stop and report it immediately**;
   do not attempt to hide the change.

## Network & exposure

5. **Loopback only.** The enforcement backend (`server/`) must bind to
   `127.0.0.1` in development. Never change the default host to `0.0.0.0`,
   open a public tunnel, or expose the port without explicit maintainer
   approval and production authentication.
6. **Fail closed.** Do not remove or weaken the production startup checks in
   `server/index.ts` (`ATLAS_AUTH_MODE=external` + Sanctuary policy required).
   Do not add implicit authentication fallbacks.

## AI safety controls

7. **Preserve input/output filtering.** Do not remove prompt-injection
   blocking, input caps (8k chars), output caps (2,048 tokens), history caps,
   or the audio MIME allowlist in `src/atlasClient.ts`.
8. **Preserve rate limiting and key rotation.** The token bucket and key-pool
   cooldown/quarantine behavior in `src/apiKeyPool.ts` must remain intact.
9. **Attribution & copyright.** Do not generate or insert copyrighted music
   lyrics, samples, or protected third-party material into the codebase or
   documentation. Respect the terms in [LICENSE.md](LICENSE.md) and
   [AI-POLICY.md](AI-POLICY.md).

## Repository integrity

10. **No license stripping.** Do not remove or alter `LICENSE.md`,
    `NOTICE.md`, or attribution headers to make the code appear open source.
11. **No workflow weakening.** CI workflows must still run typecheck, tests,
    and build. Do not disable branch protection, required checks, or
    CodeQL/scanning steps.
12. **Report, don't rationalize.** If you identify a security weakness, report
    it to the maintainers rather than silently working around it.
