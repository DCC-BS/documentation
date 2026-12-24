---
outline: deep
editLink: true
---

# TextMate

TextMate is an AI writing assistant for cantonal staff. It helps rewrite, proofread, and validate German-language text against Basel-Stadt's official style guides and writing conventions.

## What it does

- **Text Rewriting** rewrite text with a chosen style, audience, and intent
- **Document Advisor** validates a text against selected reference documents (e.g. cantonal style guides) and flags deviations, with a PDF preview of the source
- **Quick Actions** one-click transformations: summarize, bullet points, adjust formality, plain language, social media format, proofread, character speech, and custom prompts
- **Document Conversion** import PDF/DOCX documents for editing

Available in German and English.

## Interfaces & Integration

| What | Description |
|---|---|
| **Authentication** | Azure AD (Entra ID) SSO; enabled in production |
| **Progressive Web App** | Installable icon (manifest) only; no offline support/service worker |
| **Microsoft Teams** | Pinned as a Teams tab for cantonal staff |
| **IT BS Unternehmensportal App Store** | Available |
| **KDKP APIs used** | LLM inference (vLLM, Gemma4-31B), Docling (document conversion) |

## Use from an AI assistant

[Bebbi Bot](/apps/bebbi-bot/app-integration.md) and any other MCP host can use TextMate through `POST /api/integration/mcp` and show the result as a card with **Kopieren** and **In TextMate öffnen**. The assistant sends the signed-in user's Entra token, and TextMate exchanges it on behalf of the user, so the backend sees the same person as in the browser. The endpoint is off until `NUXT_INTEGRATION_ENABLED=true`; the app registration is the one of the sign-in.

| Tool | What it does |
|---|---|
| `rewrite_text` | Proofread, summarize (sentence, three sentences, paragraph, page, management summary), bullet points, condense, formality, medium (e-mail, official letter, presentation, report), social media (Bluesky, Instagram, LinkedIn), direct or indirect speech, custom instruction |
| `simplify_text` | Rewrite into Einfache Sprache; reports the readability before and after and whether every part reached the target |
| `analyze_text` | Readability: score (ZIX for German), band, CEFR level |
| `find_synonyms`, `rewrite_sentence` | Synonyms of a word in its sentence; variants of one sentence |
| `list_rule_documents`, `check_text_rules` | The rule documents (style guides) the user may use; violations of those rules with quote, rule, reason, proposal, document and page |

Not offered: the advisor's fix step (it edits an open document) and the file features. The contract and the Entra setup are in `docs/ai-assistant-integration.md` of the [frontend repository](https://github.com/DCC-BS/text-mate-frontend); the endpoint itself comes from the [App Integration layer](/nuxt-layers/app-integration.md).

## Source Code

- Frontend: [github.com/DCC-BS/text-mate-frontend](https://github.com/DCC-BS/text-mate-frontend)
- Backend: [github.com/DCC-BS/text-mate-backend](https://github.com/DCC-BS/text-mate-backend)

## Local Development

TextMate is driven entirely through **mise**. After `mise trust`, run
`mise run install` to install dependencies and prepare the environment, then
`mise run dev` to start the Nuxt dev server.

E2E tests use Playwright. The browser binaries are installed via the
`playwright:install-browser` task, and the required OS-level libraries are
declared as `[bootstrap.packages]` and applied with `mise bootstrap packages apply`.
See the [mise guide](/dev-setup/mise#playwright-browser-setup) for details.

## Architecture Overview

```mermaid
graph LR
    User([Cantonal User]) --> FE[Nuxt Frontend<br/>TextMate]
    FE -- OAuth2 / OIDC login --> AAD[Azure AD / Entra ID]
    FE -- feedback submission --> GH[GitHub API<br/>Feedback Issues]
    FE -- REST, Bearer token --> BE[FastAPI Backend]
    BE -- validates token --> AAD
    BE -- via Tyk API Gateway --> TYK[Tyk API Gateway]

    subgraph KDKP["Kantonale Daten- und KI-Plattform (KDKP)"]
        TYK --> LLM[vLLM<br/>Gemma4-31B]
        TYK --> DOC[Docling<br/>Document Conversion]
    end

    classDef app fill:#f3e8ff,stroke:#6b21a8,stroke-width:1px;
    classDef ext fill:#dbeafe,stroke:#1e40af,stroke-width:1px;
    class FE,BE app;
    class AAD,GH ext;
```
