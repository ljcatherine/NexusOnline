<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/hero-light.svg">
  <img src="assets/readme/hero-light.svg" alt="Nexus Online: The browser client for the Nexus ecosystem · Astro on Cloudflare Workers">
</picture>

# Nexus Online

[![Live](https://img.shields.io/badge/live-nexus.liamjc.dev-0B1430?style=flat-square&logo=cloudflare&logoColor=F38020&labelColor=070C18)](https://nexus.liamjc.dev) [![Astro](https://img.shields.io/badge/Astro-7-0B1430?style=flat-square&logo=astro&logoColor=C9ADFF&labelColor=070C18)](https://astro.build) [![Workers](https://img.shields.io/badge/Cloudflare-Workers%20%C2%B7%20Access-0B1430?style=flat-square&logo=cloudflareworkers&logoColor=F38020&labelColor=070C18)](DEPLOY.md) [![Tests](https://img.shields.io/badge/security%20tests-13-0B1430?style=flat-square&logo=nodedotjs&logoColor=7CE8CA&labelColor=070C18)](worker/worker.test.mjs)

**The browser client for the Nexus ecosystem.**<br>
A public landing page, the Nexus docs and an owner-only web app, served by one Cloudflare Worker.

[**nexus.liamjc.dev**](https://nexus.liamjc.dev) ·
[Docs](https://nexus.liamjc.dev/docs/) ·
[Nexus ecosystem](https://github.com/ljcatherine/Nexus) ·
[Deploy](DEPLOY.md) ·
[Security](#how-it-is-secured)

</div>

---

## Highlights

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/highlights-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/highlights-light.svg">
  <img src="assets/readme/highlights-light.svg" alt="Nexus Online at a glance: 3 surfaces; 13 security tests; 1 Cloudflare Worker; Access owner-only app.">
</picture>

- **3 surfaces:** a public landing page, public docs and an owner-only web app.
- **13 security tests** cover the Worker.
- **1 Cloudflare Worker** serves everything.
- **Owner-only app:** `/app` sits behind Cloudflare Access.

## What's in it

<table>
<tr>
<td width="33%" valign="top">

### 🌐 Landing page
**`/`** · public

The orbit hero, a pinned scroll tour of the clients, the "how it fits"
diagram and the security model. Animations are on by default, with a
toggle in the footer.

</td>
<td width="33%" valign="top">

### 📖 Docs
**`/docs`** · public

The full Nexus setup guides, synced from
[`ljcatherine/Nexus`](https://github.com/ljcatherine/Nexus) with
`npm run docs`. Links point at site pages and simple flowcharts become
step diagrams.

</td>
<td width="33%" valign="top">

### 🔒 Web app
**`/app`** · owner only

The iPhone app's abilities in a browser: SSH terminals and full SFTP on Debian
and NixOS through the gateway relay, live host metrics, NexusAI chat with
attachments, profiles and web research, PS5 model switching and agent runs
(Nexus or DeepSeek Harness engine), behind Cloudflare Access.

</td>
</tr>
</table>

## The Nexus apps

| App | Platform | Repository |
|---|---|---|
| NexusiOS | iPhone · Swift | [ljcatherine/NexusiOS](https://github.com/ljcatherine/NexusiOS) |
| NexusBackend | Gateway · Go, Workers, Python | [ljcatherine/NexusBackend](https://github.com/ljcatherine/NexusBackend) |
| NexusMinecraft | Minecraft panel · React, FastAPI | [ljcatherine/NexusMinecraft](https://github.com/ljcatherine/NexusMinecraft) |
| NexusNix | NixOS · Rust | [ljcatherine/NexusNix](https://github.com/ljcatherine/NexusNix) |
| NexusWindows | Windows · Rust | [ljcatherine/NexusWindows](https://github.com/ljcatherine/NexusWindows) |
| NexusAI | PS5 · C++ · 1.0.0 | [ljcatherine/NexusAI](https://github.com/ljcatherine/NexusAI) |
| **Nexus Online** | Web · Astro and Workers | this repository |

Setup for the whole ecosystem: [nexus.liamjc.dev/docs](https://nexus.liamjc.dev/docs/).

## DeepSeek Harness runs

**AI → Agent runs → Engine → DeepSeek Harness** starts the run with `engine: "dsh"`. The
orchestrator then runs [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) in its
networkless sandbox on NexusAI, read-only and with only the Nexus workspace tools (NexusBackend
`integrations/dsh`). The Worker passes the field through unchanged. Until the orchestrator is
started with `NEXUS_DSH_IMAGE`, such a run fails with "DeepSeek Harness engine is not configured".

## How it is secured

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/architecture-light.svg">
  <img src="assets/readme/architecture-light.svg" alt="A browser signs in through Cloudflare Access, then reaches the nexus-online Worker, which checks the token and an allowlist. It goes through Workers VPC to the Nexus gateway on Debian, which checks the token and permissions, then reaches NexusAI on the PS5 and the agent orchestrator.">
</picture>

| Layer | What it does | Where |
|---|---|---|
| **Cloudflare Access** | Guards `/app` and `/api`. It's the same Access application as the `nexus-gateway` Worker, so the gateway accepts its tokens. | Zero Trust dashboard |
| **Token check** | Verifies every Access token itself: RS256 signature, issuer, audience, expiry and owner email. Missing settings fail closed with 401. | [`worker/access.js`](worker/access.js) |
| **Route allowlist** | The iPhone app's routes: status, AI, search and research, PS5 model load/unload, agent run start/cancel. Workspace patches and commands, conversation writes and unknown routes are refused before the gateway. | [`worker/routes.js`](worker/routes.js) |
| **Request checks** | Posts must come from this origin; bodies must be JSON within a size limit, and control actions take no body. Workspace paths are validated. Only the Access assertion is forwarded, never cookies. | [`worker/index.js`](worker/index.js) |
| **SSH tunnel** | `/api/v1/ssh/{debian,nixos}` is a WebSocket to the gateway's SSH relay, needing this origin and the `nexus-ssh-v1` subprotocol. SSH itself (curve25519, AES-GCM) runs in the browser, so the Worker only passes ciphertext. The relay holds the SSH key; the browser holds none. Relay host keys are confirmed on first use and pinned, and a changed key is refused. | [`src/app/ssh.ts`](src/app/ssh.ts) |
| **Headers** | Strict CSP with no inline scripts, `frame-ancestors 'none'`, HSTS, `no-store` behind sign-in. | [`worker/index.js`](worker/index.js) |
| **Browser** | Gateway data is rendered as text, never HTML. Chats stay in `sessionStorage` unless you keep them. Files that usually hold secrets are never sent to the AI. | [`src/app/`](src/app) |

> [!IMPORTANT]
> Terminals and SFTP are real: what the relay's SSH user may do on the host, the web can do too.
> Approving workspace patches and commands stays in NexusiOS and Nexus Desktop, and one-time
> passcodes stay on the iPhone only.

## Develop

> [!NOTE]
> Needs Node 22 or newer.

```bash
npm install
npm test                                  # Worker security tests
npm run build && npm run preview:worker   # real Worker on :8788, sample data, signed in
```

`SIGNED_OUT=1 npm run preview:worker` shows the sign-in page. `npm run dev` serves only the pages,
without the Worker. `npm run docs` pulls the latest docs from `ljcatherine/Nexus`.

## Deploy

Copy `wrangler.example.jsonc` to the git-ignored `wrangler.jsonc`, fill in the hostname, Access team
domain, AUD tag, owner email and VPC service ID, then:

```bash
npm run deploy   # tests, build, deploy
```

The full walkthrough is in [DEPLOY.md](DEPLOY.md) and the
[Nexus Online guide](https://nexus.liamjc.dev/docs/apps/online/).

## Project layout

<details>
<summary><b>Files</b></summary>

| Path | What it holds |
|---|---|
| [`src/pages/index.astro`](src/pages/index.astro) | Landing page |
| [`src/pages/docs/[...slug].astro`](src/pages/docs/[...slug].astro) | Docs pages, sidebar, step diagrams |
| [`src/docs/`](src/docs) | Copy of the Nexus docs |
| [`src/pages/app/index.astro`](src/pages/app/index.astro), [`src/app/`](src/app) | Web app shell and screens |
| [`src/layouts/Base.astro`](src/layouts/Base.astro), [`src/styles/global.css`](src/styles/global.css) | Shared layout and Midnight Liquid Glass styles |
| [`src/lib/docs.mjs`](src/lib/docs.mjs), [`scripts/sync-docs.mjs`](scripts/sync-docs.mjs) | Docs routing and sync |
| [`worker/`](worker) | Cloudflare Worker, Access verification, route allowlist, tests |
| [`scripts/preview.mjs`](scripts/preview.mjs) | Local preview of the real Worker with sample data |
| [`mockups/`](mockups) | Original design concept |

</details>

<details>
<summary><b>Known issues</b></summary>

- `/v1/models` and `/v1/context` return 502 from the gateway against NexusAI v0.8.3 while chat works.
  The chat model picker falls back to the PS5's loaded model, and the context meter stays blank.
- Synced iPhone conversations return 403: the gateway doesn't grant the web sign-in conversation history.

</details>

<div align="center">
<sub>Part of <a href="https://github.com/ljcatherine/Nexus">Nexus</a> · <a href="https://nexus.liamjc.dev">nexus.liamjc.dev</a></sub>
</div>
