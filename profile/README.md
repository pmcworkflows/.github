# PMC Workflows

PMC Workflows (PT Prestige Moments Collective) builds local-first developer tools and practical workflow automation. Website: [pmcworkflow.com](https://pmcworkflow.com)

## ScopeJig

[ScopeJig](https://scopejig.pmcworkflow.com) is a zero-data-retention prompt compiler and pre-launch static code guardrail for developers and agencies.

- **In-browser secret and PII redaction.** API keys, tokens, JWT values, connection-string passwords, emails and phone numbers are replaced with numbered placeholders such as `<REDACTED_SECRET_1>` in browser memory before any prompt leaves the tab. The placeholder map stays in RAM and is discarded on close, and Ephemeral Mode wipes it on demand.
- **Six-section scope-locked prompt compiler.** Turns a short idea into a structured prompt with STATIC_CONTEXT, OBJECTIVE, IN_SCOPE, OUT_OF_SCOPE, SECURITY_GUARDRAILS and OUTPUT_SCHEMA_AND_STOP, formatted for Claude/Cursor, ChatGPT, Gemini and generic LLM APIs.
- **On-device static code scanner.** Flags secrets, vulnerabilities and scope violations in the browser with zero outbound requests.
- **Strict Zero-Data-Retention (ZDR).** Hosted compile routes store 0 bytes of prompt payload and log no raw prompts; only usage counters are kept server-side. Accounts use HttpOnly session cookies and PBKDF2-SHA256 password hashing.

### Links

- Product and free tier (3 compiles per day): https://scopejig.pmcworkflow.com
- Pricing in USD, including the $7 one-time Credit Pack: https://scopejig.pmcworkflow.com/pricing
- Guides: https://scopejig.pmcworkflow.com/guides
- ScopeJig vs manual .cursorrules and CLAUDE.md: https://scopejig.pmcworkflow.com/compare/scopejig-vs-cursorrules
- Privacy-first alternative to PromptPerfect: https://scopejig.pmcworkflow.com/compare/promptperfect-alternative
