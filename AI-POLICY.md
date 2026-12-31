# AI Usage & Transparency Policy

This policy describes how Akai Atlas uses AI, what data flows where, and the
responsibilities of users and contributors. It serves as the project's
lightweight model card and AI usage policy.

## 1. AI features

| Item | Detail |
| ---- | ------ |
| Purpose | AI mentor for Akai MPC music production (sampling, sequencing, sound design, music theory, workflow coaching) |
| Model | Google Gemini (`gemini-2.5-flash`) via `@google/genai` |
| Interaction | Conversational chat; structured musical idea/pattern generation |
| Provider location | Calls go directly from the client (or enforcement backend) to Google's API |

## 2. Data handling

- **Prompts and chat history** are sent to the model provider to generate
  responses. Do not enter personal data, private credentials, or content you
  do not have rights to share.
- **API keys** are handled per [SECURITY.md](SECURITY.md): rotation, cooldown,
  quarantine, and redaction. Keys must never be committed to source control.
- **Chat history** is kept per session (capped at 40 messages) and is not
  persisted server-side by this application.
- The repository owner does not use your prompts to train models. The
  underlying model provider's data policies (see Google's API terms) apply to
  processing on their side.

## 3. Music copyright & content rights

- The application assists with music creation; it does **not** provide
  copyright clearance.
- Users must hold the rights to any samples, loops, MIDI, melodies, or lyrics
  they process, and must review AI output for similarity to protected works
  before commercial release.
- See [LICENSE.md](LICENSE.md) §2–3 for the full terms.

## 4. Safety controls in place

- Prompt-injection pattern filtering on input.
- Input capped at 8,000 characters; output capped at 2,048 tokens; chat
  history replay capped at 40 messages.
- Audio uploads restricted to an allowlisted MIME set (≤ 10 MB).
- Client-side token-bucket rate limiting; API-key rotation with cooldown and
  quarantine.
- Secret redaction across logs and error surfaces.

## 5. Acceptable use

You agree not to use the application to:

- Generate or distribute content that infringes third-party rights.
- Bypass rate limits, rotate keys dishonestly, or share pooled keys outside
  your authorization.
- Attack, probe, or disrupt the service or the provider's infrastructure.
- Use AI output in a misleading or harmful manner.

## 6. Contributor AI rules

AI-assisted contributions are welcome if they follow
[AGENTS.md](AGENTS.md) and [SECURITY-AGENT.md](SECURITY-AGENT.md). You are
responsible for reviewing AI-generated code before submitting it, and you may
not submit code you have no right to license under this repository's
proprietary terms.

## 7. Changes to this policy

Material changes are recorded in [CHANGELOG.md](CHANGELOG.md).
