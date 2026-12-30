---
outline: deep
editLink: true
---

# Our apps in the chat

Bebbi Bot uses the DCC web apps for what they do better than a plain model answer: a translation goes through the [BS-Übersetzer](/apps/bs-uebersetzer.md), a request to correct, shorten or simplify a text goes through [TextMate](/apps/textmate.md). The result shows as a **card** in the chat, with a copy button and a link that opens the app with the text filled in.

An app opts in by exposing an MCP endpoint, built with the [App Integration layer](/nuxt-layers/app-integration.md). In Bebbi Bot an app is one file under `seeder/content/tool-servers/`; no code in the [image](/apps/bebbi-bot/image.md) changes.

```txt
user: "Übersetze das ins Französische"
  └─ model picks bs-translator_translate_text
       └─ Open WebUI ── MCP ──► translator frontend /api/integration/mcp ──► backend
            └─ result to the model (one JSON copy) + card (MCP App) to the user
```

The assistant reaches the **frontend only**; the backends stay unreachable from Bebbi Bot.

## What the user gets

| App | Tools | Identity |
|---|---|---|
| BS-Übersetzer | `translate_text` (languages, tone, context, domain, glossary), `detect_language` | No key (internal network only). The backend cannot tell who asked |
| TextMate | `rewrite_text` (proofread, summarize, bullet points, condense, formality, medium, social media, speech, custom), `simplify_text`, `analyze_text`, `find_synonyms`, `rewrite_sentence`, `list_rule_documents`, `check_text_rules` | The user's own Entra token. The backend sees the same person as in the browser |

Text tools show their result as a card: the app name and what was done (languages, action), the text, the original folded away, **Kopieren** and the open link. Tools that return data (readability, synonyms, rule violations) have no card; the model words the answer.

The card is a sandboxed iframe without network access. A host without MCP Apps support shows the plain tool result instead.

## Identity: none or the user's token

**No login (translator).** The translator needs no user identity and is reachable only inside the internal network, so its connection has no key (`auth_type: none`). The endpoint answers 404 until `NUXT_INTEGRATION_ENABLED=true` is set. If the translator ever becomes reachable from outside, set `NUXT_INTEGRATION_API_KEY` there and give the connection a bearer key.

**The user's token (TextMate).** TextMate's backend accepts only a signed-in user's Entra token, so its connection has no key. `auth_type: system_oauth` makes Open WebUI send the user's own login access token (and refresh it). The TextMate frontend checks the token (audience, tenant, expiry, signature) and exchanges it **on behalf of the user** for a token the backend accepts, so usage tracking and prompts see the real person.

```txt
Open WebUI ──(user's token, audience: TextMate frontend)──► /api/integration/mcp ──OBO──► backend
```

This needs Entra setup. In short:

1. TextMate frontend registration: expose `api://<frontend>/access_as_user` and pre-authorize Open WebUI's login app.
2. Open WebUI's login app: add that delegated permission and give admin consent.
3. Open WebUI: set `MICROSOFT_OAUTH_SCOPE` to `openid email profile api://<frontend>/access_as_user`. The login token's audience is then TextMate. A token has one audience, so a second app behind the same login needs a shared API registration first.
4. Seeder job: `TEXTMATE_MCP_URL`. TextMate frontend: `NUXT_INTEGRATION_ENABLED=true`. The app registration comes from the sign-in's `NUXT_AZURE_AUTH_CLIENT_ID`, `_CLIENT_SECRET`, `_TENANT_ID` and `_API_CLIENT_ID`; `NUXT_INTEGRATION_*` values of the same names only override them. `NUXT_AZURE_AUTH_SECRET` is the session key, not the client secret.

A user without a login token (password login, API key) gets 401 and does not have the tool. Open WebUI also fetches the profile picture from Microsoft Graph with the login token; with a TextMate token that request fails and the user keeps the default picture.

The detailed steps are in `docs/app-integration.md` of the bebbi-bot repository and `docs/ai-assistant-integration.md` of `text-mate-frontend`.

## Switch it on for a stage

The seeder leaves a server out on a stage that does not set its variables, and a model that names a missing server just does not get it. A stage without the apps is unaffected.

| Seeder job variable | Value |
|---|---|
| `BS_TRANSLATOR_MCP_URL` | `https://<translator frontend>/api/integration/mcp` (no key) |
| `TEXTMATE_MCP_URL` | `https://<TextMate frontend>/api/integration/mcp` (no key) |

## Try it without the production tenant

Do not try the login chain in the production Entra tenant. `mise run entra:test-setup` in the bebbi-bot repository signs in with `az login` (the Azure CLI is installed for that task only), asks you to confirm that the tenant is a **test** tenant, and creates the three registrations and a test user. The ids and secrets land in a git-ignored file, and a local Open WebUI can use them.

## Things to know

- **Cost per chat.** A model with the server switched on sends every tool definition with every message, translation or not: roughly 200 to 400 tokens per tool, and TextMate has seven. If that matters, switch the server on per model or let users switch it on in the chat.
- **Personal data.** The PII approval checks every MCP call, so a letter with names raises its dialog before it goes to an app. The apps are our own services, so the dialog may be unwanted: `DCC_PII_SKIP_TOOLS` turns it off for a server. That is a decision for data protection and is not made.
- **Text only.** Files are not passed to the apps yet. Document translation, audio and photos need file sharing first.
- **Long calls.** Simplifying a long text or checking it against many rules can take minutes; the chat waits.

## Add another app

1. Extend the [App Integration layer](/nuxt-layers/app-integration.md) in the app and write its tools and card.
2. Copy `bs-translator.json` in `tool-servers/`: new `info.id` (it becomes the tool name prefix), the environment variables, a German description.
3. Add `server:mcp:<id>` to the models' `toolIds` if the model should use it without a switch. Look at the tool count first.
