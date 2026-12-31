# Security Policy

## Supported Versions

Security fixes are applied to the latest commit on `main`. No numbered release
lines are currently maintained.

| Version | Supported          |
| ------- | ------------------ |
| main (latest) | :white_check_mark: |
| older commits | :x: |

## Reporting a Vulnerability

We value responsible disclosure. **Please do not open a public issue** for
security vulnerabilities.

Use **GitHub Private Vulnerability Reporting** instead:

1. Go to this repository's **Security** tab.
2. Select **"Report a vulnerability"** (private vulnerability reporting).
   If it is not enabled, contact the repository owner through your GitHub
   profile instead.
3. Include: affected component, reproduction steps, potential impact, and
   suggested mitigation if you have one.

The maintainers aim to acknowledge reports within **7 days** and to coordinate
a fix and disclosure timeline with you.

## Security-relevant architecture

Akai Atlas handles AI provider API keys and user prompts. The following
properties are intentional security controls — do not weaken them in pull
requests without a security review:

- **No provider secrets in source control.** API keys live in `.env.local`
  (gitignored) or are injected at runtime via `window.__ATLAS_KEYS__`.
- **Key rotation & redaction.** `src/apiKeyPool.ts` rotates, cools down, and
  quarantines keys and scrubs secrets from logs and errors.
- **Fail-closed backend.** `server/` refuses to start in production without
  `ATLAS_AUTH_MODE=external` and a readable Sanctuary policy
  (`config/protos_sanctuary.json`).
- **Loopback-only development server.** The enforcement backend binds to
  `127.0.0.1` in development and must never be exposed publicly without
  production authentication.
- **Input/output filtering.** Prompt-injection pattern blocking, input size
  caps, output token caps, and audio upload MIME allowlisting
  (`src/atlasClient.ts`).

## Security updates

Fixes are committed directly to `main` and released via repository commits.
Significant changes are recorded in [CHANGELOG.md](CHANGELOG.md).
