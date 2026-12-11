<h3 align="center">Computer environments for AI agents.</h3>

<p align="center">
  Cloud browsers your agent creates over an API and drives with code, MCP tools or a plain-English task.<br />
  Built for the sites that turn automation away: bot checks, logins and MFA.
</p>

<p align="center">
  <a href="https://docs.anchorbrowser.io"><img src="https://img.shields.io/badge/Docs-read-1378D1?style=for-the-badge&labelColor=0B0C0E" alt="Docs" /></a>
  <a href="https://app.anchorbrowser.io/api-keys"><img src="https://img.shields.io/badge/API_key-get_one-1378D1?style=for-the-badge&labelColor=0B0C0E" alt="Get an API key" /></a>
  <a href="https://docs.anchorbrowser.io/api-reference"><img src="https://img.shields.io/badge/API-reference-E5DEC9?style=for-the-badge&labelColor=0B0C0E" alt="API reference" /></a>
  <a href="https://x.com/AnchorBrowser"><img src="https://img.shields.io/badge/X-AnchorBrowser-E5DEC9?style=for-the-badge&labelColor=0B0C0E" alt="Anchor on X" /></a>
</p>

---

## What Anchor does

- **A browser per agent, on demand.** Each session is an isolated Chromium in its own VM, destroyed when the session ends. Drive it over CDP with [Playwright or Puppeteer](https://docs.anchorbrowser.io/quickstart/use-via-code), over REST, or with [OS-level mouse and keyboard](https://docs.anchorbrowser.io/advanced/os-level-control). Watch it [live](https://docs.anchorbrowser.io/advanced/browser-live-view) or replay the [recording](https://docs.anchorbrowser.io/essentials/recording).
- **Sites that block automation.** Proxies by country, extra stealth, captcha solving, and sessions on real Mac hardware. [The ladder of setups](https://docs.anchorbrowser.io/use-cases/bot-detection) shows what each one opened on 30 real stores.
- **Sites behind a login.** An identity is a [managed login](https://docs.anchorbrowser.io/essentials/managed-authentication) with MFA. The agent works inside the account and never sees the password.
- **Work that repeats.** [Web tasks](https://docs.anchorbrowser.io/agentic-browser-control/ai-task-completion) from a prompt with structured output, [saved tasks](https://docs.anchorbrowser.io/tasks/overview) that run the same way every time, and [verified actions](https://docs.anchorbrowser.io/advanced/action-index) for known sites.
- **Many at once.** [Batch sessions](https://docs.anchorbrowser.io/advanced/batch-browser-sessions), [async session start](https://docs.anchorbrowser.io/essentials/async-session) and [webhooks](https://docs.anchorbrowser.io/webhooks/overview).

## Start

| You have | Use |
| :--- | :--- |
| An MCP client: Claude Code, Cursor, Codex, any other | Add `https://api.anchorbrowser.io/v1/mcp` and sign in. No API key. Ready-made plugins are in [anchor-mcp-plugin](https://github.com/anchorbrowser/anchor-mcp-plugin). |
| TypeScript or Python | `npm i anchorbrowser` or `pip install anchorbrowser`, with your key in `ANCHORBROWSER_API_KEY`. |
| Any other language | The [REST API](https://docs.anchorbrowser.io/api-reference), starting with `POST /v1/sessions`. |

A web task in a session, in TypeScript:

```ts
import { Sessions, Tools } from 'anchorbrowser';

const session = await Sessions.createSession();
const sessionId = session.data!.id!;
try {
  const task = await Tools.performWebTask({
    query: { sessionId },
    body: { prompt: 'Return the top 5 story titles.', url: 'https://news.ycombinator.com' },
  });
  console.log(task);
} finally {
  await Sessions.deleteSession({ path: { session_id: sessionId } });
}
```

A session bills until it ends, so end every session you create. The Free plan includes 5 credits a month, and one credit is one US dollar: [pricing](https://docs.anchorbrowser.io/pricing).

## For coding agents

<p>
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#claude-code"><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/claude.svg" width="32" height="32" alt="Claude Code" /></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#cursor"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/cursor-dark.svg" /><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/cursor.svg" width="32" height="32" alt="Cursor" /></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#codex"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/codex-dark.svg" /><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/codex.svg" width="32" height="32" alt="Codex" /></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#grok"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/grok-dark.svg" /><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/grok.svg" width="32" height="32" alt="Grok" /></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#gemini-cli"><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/gemini.svg" width="32" height="32" alt="Gemini CLI" /></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#deepseek-harness"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/deepseek-dark.svg" /><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/deepseek.svg" width="32" height="32" alt="DeepSeek Harness" /></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#hermes-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/hermes-dark.svg" /><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/hermes.svg" width="32" height="32" alt="Hermes Agent" /></picture></a>&nbsp;&nbsp;
  <a href="https://github.com/anchorbrowser/anchorbrowser-plugin#docker-sandboxes"><img src="https://raw.githubusercontent.com/anchorbrowser/anchorbrowser-plugin/main/assets/logos/docker.svg" width="32" height="32" alt="Docker Sandboxes" /></a>
</p>

One skill teaches an agent to use Anchor well: which session setup fits a site, what to change when a run is blocked, how to sign in without handling a password, and to end every session.

```bash
npx skills add anchorbrowser/skills --skill anchorbrowser
```

It also ships inside the plugins: [anchorbrowser-plugin](https://github.com/anchorbrowser/anchorbrowser-plugin) for Claude Code, Cursor, Codex, Grok, Gemini CLI, DeepSeek Harness, Hermes Agent and Docker Sandboxes, and [anchor-mcp-plugin](https://github.com/anchorbrowser/anchor-mcp-plugin) for the hosted MCP servers.

## Open source

| | Repo | What it is |
| :--- | :--- | :--- |
| **SDKs** | [AnchorBrowser-SDK-Typescript](https://github.com/anchorbrowser/AnchorBrowser-SDK-Typescript) | The TypeScript SDK, `anchorbrowser` on npm, generated from the public OpenAPI spec |
| | [AnchorBrowser-SDK-Python](https://github.com/anchorbrowser/AnchorBrowser-SDK-Python) | The Python SDK, `anchorbrowser` on PyPI, with sync and async clients |
| **Agents** | [skills](https://github.com/anchorbrowser/skills) | The `anchorbrowser` agent skill |
| | [anchor-mcp-plugin](https://github.com/anchorbrowser/anchor-mcp-plugin) | The hosted MCP servers, packaged for Claude Code, Cursor, Grok Build, Antigravity and OpenClaw |
| | [anchorbrowser-plugin](https://github.com/anchorbrowser/anchorbrowser-plugin) | The SDK plugin for eight coding agents |
| **Integrations** | [langchain-anchorbrowser](https://github.com/anchorbrowser/langchain-anchorbrowser) | LangChain tools that run on Anchor |
| | [anchorbrowser-n8n-node](https://github.com/anchorbrowser/anchorbrowser-n8n-node) | An n8n community node for sessions, web tasks and OS-level control |
| **Benchmarks** | [commerce-bench](https://github.com/anchorbrowser/commerce-bench) | An open harness that tests a shopping agent on real stores and grades from the browser. [Results](https://commerce.assistantanalysis.com/) |
| | [assistant_benchmark](https://github.com/anchorbrowser/assistant_benchmark) | 49 assistant tasks against a frozen, self-hosted world, graded on the world's final state |
| **Building blocks** | [GoVNC](https://github.com/anchorbrowser/GoVNC) | A pure-Go VNC (RFB) server library |
| | [library](https://github.com/anchorbrowser/library) | Browser automation templates for popular web apps, for Playwright and the Anchor SDK |

## Links

[anchorbrowser.io](https://anchorbrowser.io) · [Docs](https://docs.anchorbrowser.io) · [API reference](https://docs.anchorbrowser.io/api-reference) · [Docs index for agents](https://docs.anchorbrowser.io/llms.txt) · [Security](https://docs.anchorbrowser.io/security) · [Pricing](https://docs.anchorbrowser.io/pricing) · [X](https://x.com/AnchorBrowser) · [LinkedIn](https://www.linkedin.com/company/anchorbrowser/) · [support@anchorbrowser.io](mailto:support@anchorbrowser.io)
