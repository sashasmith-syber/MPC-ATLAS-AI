# Contributing to Akai Atlas

Thanks for your interest in contributing! This project is proprietary and
commercially licensed — contributions are accepted under the understanding
that your contributions will be licensed under the same terms as the project
(see [LICENSE.md](LICENSE.md)). By contributing, you confirm you have the right
to license your contribution on those terms.

## Getting started

1. Fork or branch from `main`.
2. Install dependencies: `npm install` (or `npm ci`).
3. Copy `.env.example` to `.env.local` and add your own Gemini API key.
4. Run the checks below before submitting.

## Development workflow

```bash
npm run dev          # start the dev server
npm run typecheck    # TypeScript check
npm test             # tests
npm run build        # verify production build
```

## Pull request guidelines

- **One focused change per PR.** Smaller PRs review faster.
- Follow the existing code style and the conventions in
  [AGENTS.md](AGENTS.md).
- Fill in the PR template, including the **security impact** section.
- Never commit secrets, `.env` files, or API keys.
- AI-assisted contributions are welcome if you have reviewed the code yourself
  and it follows [SECURITY-AGENT.md](SECURITY-AGENT.md).
- Do not modify licensing, security controls, or CI requirements without
  discussing it first in an issue.

## Reporting bugs

Use the **Bug report** issue template. For security vulnerabilities, use
private vulnerability reporting instead — see [SECURITY.md](SECURITY.md).

## Suggesting features

Use the **Feature request** issue template. Feature ideas involving new AI
behavior should include a short note on data handling and copyright
implications (see [AI-POLICY.md](AI-POLICY.md)).

## Code of Conduct

All contributors are expected to follow the
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
