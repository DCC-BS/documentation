---
outline: deep
editLink: true
skillParent: dcc-nuxt-layers
skillName: nuxt-layer-app-integration
skillDescription: "DCC-BS Nuxt layer that lets AI assistants such as Bebbi Bot (Open WebUI) use a Nuxt app through an MCP endpoint (Streamable HTTP) with a result card (MCP Apps). Use when adding an MCP endpoint, tools or a chat result card to a DCC-BS app, identifying the caller by API key or by the user's Entra token (on-behalf-of), or documenting what an app offers to assistants."
---
# App Integration Layer

The app integration layer lets AI assistants use your app. It adds an
[MCP](https://modelcontextprotocol.io) endpoint (Streamable HTTP, stateless) and a
result card ([MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)) that
the assistant shows in the chat. Nothing in it is specific to one assistant: Bebbi Bot
(Open WebUI) is the first user, but any MCP host works.

The layer holds the parts every app would otherwise copy. The app keeps what is its own:
the tools, their German descriptions and what they call.

| The layer provides | The app writes |
|---|---|
| The endpoint with its status codes (404, 401, 405) | The tools and their descriptions for the model |
| Two ways to identify the caller: API key, or the user's Entra token | What a tool does (usually a call to the app's backend) |
| The Entra on-behalf-of exchange, with a cache | The card's texts |
| The result card page (copy, open in the app) | The page that reads the card's link (`?text=…`) |
| Tool result helpers | |

> **📦 Source**: [github.com/DCC-BS/nuxt-layers/tree/main/app-integration](https://github.com/DCC-BS/nuxt-layers/tree/main/app-integration)
> (the README there has the full reference)

Used by [TextMate](/apps/textmate.md#use-from-an-ai-assistant) and the
[BS-Übersetzer](/apps/bs-uebersetzer.md#use-from-an-ai-assistant). How Bebbi Bot connects
to such an app: [Our apps in the chat](/apps/bebbi-bot/app-integration.md).

## Installation

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: [
    ['github:DCC-BS/nuxt-layers/app-integration', { install: true }]
  ]
})
```

The app also lists `@modelcontextprotocol/sdk` and `zod` in its own `package.json`: its tool
server imports `McpServer` and `z` itself.

## Quick Start

Two files in the app. The endpoint:

```ts
// server/api/integration/mcp.ts
export default defineMcpEndpoint({
  enabled: (event) => Boolean(integrationSettings(event).apiKey),
  authenticate: (event) => requireApiKey(event, integrationSettings(event).apiKey),
  createServer: (event) => createIntegrationServer({ appUrl: appUrlOf(event) }),
})
```

The tool server, with one tool and the card it points at:

```ts
// server/utils/integration/server.ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { z } from 'zod'

export function createIntegrationServer(context: { appUrl: string }): McpServer {
  const server = new McpServer({ name: 'my-app', version: '1.0.0' })

  const resourceUri = registerResultCard(server, {
    name: 'text-card',
    uri: 'ui://my-app/text-card',
    title: 'Ergebnis',
    description: 'Karte mit dem Ergebnis',
    appName: 'Meine App',
    resultField: 'result',
    waiting: 'Wird bearbeitet …',
    failed: 'Die Bearbeitung ist fehlgeschlagen.',
    cancelled: 'Die Bearbeitung wurde abgebrochen.',
    sourceLabel: 'Originaltext',
    openLabel: 'In Meine App öffnen',
    deepLink: { text: 'result' },
  })

  server.registerTool(
    'do_something',
    {
      description: 'Beschreibung für das Modell, auf Deutsch.',
      inputSchema: { text: z.string().min(1).max(20_000) },
      _meta: { ui: { resourceUri } },
    },
    async (args) => {
      try {
        return toolResult({ result: await run(args.text), app_url: context.appUrl })
      } catch {
        return toolError('Die App ist gerade nicht erreichbar.')
      }
    },
  )
  return server
}
```

Texts the user sees (tool descriptions, card texts, error messages) are German; code and
comments are English.

## Who is calling

| Mode | Use when | Endpoint code | Settings |
|---|---|---|---|
| API key | The app needs no user identity and the endpoint must not be open (the BS-Übersetzer runs without a key, as it is internal only) | `requireApiKey(event, key)` | `NUXT_INTEGRATION_API_KEY` |
| User identity | The backend must see the signed-in user (TextMate) | `await requireEntraToken(event, { clientId, tenantId })`, then `exchangeOnBehalfOf(extra.authInfo.token, oboConfigOf(event, 'Meine App'))` in the tool | `NUXT_INTEGRATION_CLIENT_ID`, `_CLIENT_SECRET`, `_TENANT_ID`, `_API_CLIENT_ID` |

`requireEntraToken` accepts a token only if it names this app as audience, comes from the
configured tenant, has not expired and carries Entra's RS256 signature (checked against the
tenant's published keys, cached for six hours). It answers 401 with a readable reason
otherwise, and 503 when the keys cannot be fetched. The on-behalf-of exchange then makes
Entra check the token once more. Exchanged tokens are cached per caller token until a
minute before they expire.

An endpoint answers 404 while `enabled` is false. For an enabled endpoint it answers 401
without a valid caller, and 405 to a valid caller who does not use POST.

::: info Entra setup
The user identity mode needs app registrations in Entra: the frontend exposes a scope, the
assistant's login app is pre-authorized for it, and the frontend may exchange the token for
the backend's scope. The steps are in the app's own `docs/ai-assistant-integration.md`
(TextMate has them). `mise run entra:test-setup` in the
[bebbi-bot repository](https://github.com/DCC-BS/bebbi-bot) creates the same registrations
in a **test** tenant for trying it out.
:::

## Runtime config

`runtimeConfig.integration`, each key settable at runtime as `NUXT_INTEGRATION_<KEY>`:

| Key | Meaning |
|---|---|
| `appUrl` | Public URL of the app for the card's open button; empty uses the request's origin |
| `apiKey` | Shared secret of the API key mode |
| `clientId`, `clientSecret`, `tenantId` | Entra registration of this frontend (user identity mode) |
| `apiClientId`, `apiScope` | Registration and scope of the backend (`user_impersonation` by default) |
| `authority` | Token service base URL; only tests change it |

## What is auto-imported (server)

| Name | What |
|---|---|
| `defineMcpEndpoint`, `requireApiKey`, `requireEntraToken` | The endpoint and the two ways to identify the caller |
| `registerResultCard`, `buildResultCard`, `MCP_APP_MIME_TYPE` | The card resource; the options describe its texts, the result field, a headline and the open link |
| `toolResult`, `toolError` | Tool results; the text block repeats the structured content so Open WebUI shows the model one copy |
| `exchangeOnBehalfOf`, `OboError`, `oboConfigOf` | Entra on-behalf-of exchange |
| `integrationSettings`, `appUrlOf` | Runtime config and the app URL |
| `bearerOf`, `hasValidBearer`, `tokenMismatch`, `tokenFingerprint` | Token helpers |

## The card

One self-contained HTML page: no external requests, an empty CSP, a sandboxed iframe in the
host. It speaks the app side of MCP Apps over `postMessage`. It shows the result from
`structuredContent[resultField]`, a folded block with the tool argument `text`, **Kopieren**,
and an open button when the result has `app_url`. `headlineScript` (source of
`function headline(data)`) sets the small text next to the app name; `deepLink` sets what the
open button puts into the app's URL (the result or the input text, plus query parameters
from result fields). A host without MCP Apps support ignores the card and the model uses the
text result.

## Things to know

- **Tool descriptions cost tokens.** A model with the server switched on sends every tool
  definition with every chat message, roughly 200 to 400 tokens per tool. Offer the tools
  that matter, with short descriptions.
- **Long calls.** The call returns when the backend has finished; there is no streaming to
  the chat. A backend call that takes minutes (TextMate's simplification) keeps the chat
  waiting.
- **Text only.** Files are not passed between assistant and app yet.

## Tests

The layer's e2e suite builds a fixture app with an API key endpoint and a user identity
endpoint and calls them over real MCP, with a stand-in for Entra's token and key endpoints.
Unit tests cover the token checks, the signature check, the exchange and the card.
