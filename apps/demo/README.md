# Bookshop Demo (`@tensorpass/demo`)

An interactive bookshop application demonstrating `@tensorpass/aiconnect`, `@tensorpass/aiconnect-react`, and `@tensorpass/aiconnect-elements`, backed by an in-process Vite demo server (`server/demoServer.ts`).

## Running locally

Node.js 26 or later is required.

From the repository root:

```bash
npm ci
npm run build
npm run dev
```

This starts Vite on `http://localhost:4605` (strict port).

To build and preview the production bundle:

```bash
npm run build
npm --workspace @tensorpass/demo run preview
```

## Playground query parameters

The main page (`/` -> `index.html`) reads query parameters in `src/modules/playgroundSettings.ts` so links open a specific configuration:

| Parameter | Values | Default | Purpose |
| --- | --- | --- | --- |
| `module` | `panel`, `popup`, `inline`, `page`, `search` | `panel` | Widget form factor |
| `lang` | `en`, `fr`, `he`, `ar`, `zh` | `en` | UI locale (includes RTL for `he`, `ar`) |
| `theme` | `light`, `dark` | `light` | Color theme |
| `approval` | `ask`, `auto`, `trust` | `ask` | Tool-call approval mode for orders |
| `attachments` | *(presence flag, e.g. `&attachments` or `&attachments=1`)* | off | Enable file/voice attachments |
| `factor` | `none`, `passkey`, `code` | `none` | Adds passkey or authenticator-code verification to refunds and requires store-manager approval for deletions |
| `cosign` | positive integer (seconds) | `86400` (24h) | Timeout for store-manager cosign approval on deletions |
| `siteKey` | TensorPass site key | `VITE_TENSORPASS_SITE_KEY` environment variable | Override the site's TensorPass site key |
| `devId` | Developer payout address | unset | Set the developer ID used for sign-in and gateway calls |
| `freeAnswers` | `true`, `false` | `true` | Set to `false` to disable TensorPass free answers |

## SDK mode

In addition to AI Wallet connections, the demo supports direct SDK mode. To use it, connect an AI on the main page, select SDK mode in the Mode picker, and choose one of the supported SDKs:

- Vercel AI SDK
- OpenAI SDK
- Anthropic SDK
- Google Gen AI
- LangChain
- LlamaIndex

The provider SDKs are pre-bundled through `vite.config.ts`.

## Pages

- `/` (`index.html`) — React bookshop & modules playground.
- `/elements.html` — Plain HTML page mounting `@tensorpass/aiconnect-elements` Web Components.
- `/approvals.html` — Store manager's cosign desk for approving or declining `cosign` deletion requests.
- `/callback.html` — Web sign-in OAuth/redirect callback page.

## End-to-end tests

The tests use `e2e/playedGateway.ts` to intercept TensorPass gateway requests through Playwright routing. It simulates preflight, plan, billing and streaming chat-completion responses, allowing tests to run without a live AI connection.

```bash
npm ci
npm run build
npx playwright install chromium
npm run e2e
```
