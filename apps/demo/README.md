# Bookshop demo (`apps/demo`)

The bookshop playground of AI Connect. It shows the React chat hook and SDK mode on `/`, the five interface modules in the playground that `?module=` opens, and the Web Components on `/elements.html`. The demo server (`server/demoServer.ts`) serves the shop's tools over MCP at `/api/mcp`, its approval routes and the Web Components script.

## Start the demo

The repository needs Node.js 26 or later and npm. Its `.npmrc` sets `engine-strict`, so `npm ci` on an older Node.js stops with `EBADENGINE`.

From the repository root, on a fresh clone:

```bash
npm ci
npm run dev
```

`npm run dev` builds the four packages first, since the demo imports their built files, then starts the demo on http://localhost:4605.

To build the demo and preview the production bundle:

```bash
npm run build
npm --workspace @tensorpass/demo run preview
```

The preview is on http://localhost:4605 as well.

The workspace commands `npm --workspace @tensorpass/demo run dev` and `npm --workspace @tensorpass/demo run build` skip the root `predev` build of the packages. On a fresh clone, before `npm run build`, they stop because `@tensorpass/aiconnect/dist` does not exist yet.

A conversation in the bookshop at `/` needs an AI account: AI Wallet installed in the browser with an account connected, or a sign in with OpenRouter, or with TensorPass when the page has a site key, from the connect window. In the modules playground, a site key with free answers enabled also allows conversations without signing in until the free answers run out.

## The bookshop and the playground

`/` without `module` is the bookshop. Once an account is connected, the Mode control switches between Chat hook, the demo's own chat built on `useAiChat`, and SDK mode.

`/?module=panel` opens the modules playground, which shows one interface module at a time.

## Playground query parameters

The playground reads these parameters in `src/modules/playgroundSettings.ts`, so a link opens the same view. A value it does not know falls back to the default.

| Parameter | Values | Default | What it sets |
| --- | --- | --- | --- |
| `module` | `panel`, `popup`, `inline`, `page`, `search` | `panel` | The module shown: side panel, popup, inline, full page or search bar. Any address with `module` opens the playground. |
| `lang` | `en`, `fr`, `he`, `ar`, `zh` | `en` | The language of the modules. Hebrew and Arabic lay them out right to left. |
| `theme` | `light`, `dark` | `light` | The colour theme. |
| `approval` | `ask`, `auto`, `trust` | `ask` | The approval mode of the shop's order tool. |
| `attachments` | present, as in `&attachments` or `&attachments=1` | off | Lets a question carry files and voice. |
| `factor` | `none`, `passkey`, `code` | `none` | Puts the shop's refund behind `verify`, with a passkey or an authenticator code, and its deletion behind `cosign`, the store manager's approval. |
| `cosign` | a number of seconds above 0 | 24 hours | How long a deletion waits for the store manager. |

The page also reads `siteKey`, `devId` and `freeAnswers=false` from the address (`src/main.tsx`).

For example, http://localhost:4605/?module=search&lang=ar&theme=dark opens the search bar in Arabic and dark.

## SDK mode

SDK mode sends the same conversation through an AI SDK the site already uses, with `AiConnect.fetch` answering through the visitor's account. The SDK control picks one of six: Vercel AI SDK, OpenAI SDK, Anthropic SDK, Google Gen AI, LangChain and LlamaIndex. The code is in `src/sdkMode/`.

## Pages

| Page | What it shows |
| --- | --- |
| http://localhost:4605/ | The bookshop, or the modules playground when the address has `module`. |
| http://localhost:4605/elements.html | The bookshop as a plain HTML page, the way a site without React adds AI Connect: `<aiconnect-chat>` and `<aiconnect-search>` read the shop's tools from `/api/mcp`. `?lang=` sets the language and `?theme=dark` the dark theme. |
| http://localhost:4605/approvals.html | The store manager's desk, where the manager approves or refuses the deletions that wait for `cosign`. |
| http://localhost:4605/callback.html | The return page of the web sign ins, which hands the sign in back to the page that opened it. |

## Browser tests

The Playwright tests in `e2e/` (`*.e2e.ts`) run in Chromium, with phones emulated in Chromium. They start their own dev server on port 4615, so a demo already running on 4605 does not get in their way. They need the packages built and Chromium installed for Playwright:

```bash
npm run build
npx playwright install chromium
npm --workspace @tensorpass/demo run e2e
```

The tests run with no wallet installed. For a visitor signed in with TensorPass, `e2e/playedGateway.ts` plays TensorPass's gateway, `https://plan.tensorpass.app`, in the browser: it answers each route's preflight, reports the plan the test turns on, and streams the played model's answer, which a test can hold, or fail, or replace with text and tool calls of its own. The tests of the wallet's own conversations run in the wallet's repository.
