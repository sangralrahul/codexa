<div align="center">

<a href="https://codexa.host">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/codexa-logo-on-dark.png">
    <img src="docs/brand/codexa-logo-on-light.png" alt="Codexa" width="280">
  </picture>
</a>

# Say it. Ship it.

**Codexa is an AI app builder.** Describe an app in plain words. An agent plans it, writes real<br>
TypeScript and React, runs it in a sandbox with a live preview, and puts it on the web.

<br>

[![Open Codexa](https://img.shields.io/badge/Open-codexa.host-000000?style=for-the-badge&logo=cloudflare&logoColor=white)](https://codexa.host)
[![Start building free](https://img.shields.io/badge/Start_building-free-ffffff?style=for-the-badge&labelColor=000000)](https://codexa.host/signup)
[![Download for Windows](https://img.shields.io/badge/Download-Windows-ffffff?style=for-the-badge&logo=windows11&logoColor=white&labelColor=000000)](https://codexa.host/download)

[Website](https://codexa.host) ·
[Docs](https://codexa.host/docs) ·
[Templates](https://codexa.host/templates) ·
[Pricing](https://codexa.host/pricing) ·
[Changelog](https://codexa.host/changelog) ·
[Roadmap](https://codexa.host/roadmap) ·
[Status](https://codexa.host/status)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
[![CI](https://github.com/sangralrahul/codexa/actions/workflows/ci.yml/badge.svg)](https://github.com/sangralrahul/codexa/actions/workflows/ci.yml)

<br>

<a href="https://codexa.host">
  <img src="docs/screenshots/home.jpg" alt="The Codexa home page: the headline 'Say it. Ship it.' over a planet horizon, with the product below" width="100%">
</a>

</div>

<br>

## Contents

- [What you can build](#what-you-can-build)
- [How it works](#how-it-works)
- [A look inside](#a-look-inside)
- [Features](#features)
- [Plans](#plans)
- [Codexa for Windows](#codexa-for-windows)
- [Architecture](#architecture)
- [Run it locally](#run-it-locally)
- [Deploy to Cloudflare](#deploy-to-cloudflare)
- [Security](#security)
- [Documentation](#documentation)

## What you can build

| | Kind | What you get |
|---|---|---|
| 🖥️ | **Web apps** | React + Vite single-page apps: dashboards, CRMs, admin panels, SaaS starters |
| 🌐 | **Websites** | Static sites: landing pages, portfolios, storefronts |
| 🔌 | **APIs** | Node + Express services with real routes |
| 📱 | **Mobile apps** | React Native with Expo: a phone-frame preview, and a QR code to open it in Expo Go on your phone |

Start from a sentence, from one of the **[115 runnable templates](https://codexa.host/templates)** in 12 categories, or [import a GitHub repository](https://codexa.host/integrations).

## How it works

| | Step | What happens |
|---|---|---|
| 1 | **Describe** | Say what you want in plain words, or attach a screenshot. Codexa picks the closest starter, or you choose one. |
| 2 | **Plan** | The agent reads the project and lists the steps it will take. In Plan mode nothing changes until you approve. |
| 3 | **Build** | It writes real, readable code in a project you own. Every change is a diff you can review or revert. |
| 4 | **Check** | Type checks and builds run in an isolated sandbox. Failures are repaired, at most twice per run. |
| 5 | **Preview** | A live preview runs in its own container, next to the code. |
| 6 | **Publish** | 15 security and quality checks run first. Then your app goes live on a Codexa address or your own domain, with one-click rollback. |

Read the longer version at **[codexa.host/how-it-works](https://codexa.host/how-it-works)**.

## A look inside

<table>
<tr>
<td width="50%" valign="top">
<a href="https://codexa.host/signup"><img src="docs/screenshots/dashboard.jpg" alt="The Codexa dashboard: a large 'Let's build' prompt box with tabs for web app, mobile app, website and API, usage on the left and projects below"></a>
<p align="center"><sub><b>Dashboard.</b> One prompt box for web apps, mobile apps, websites and APIs.</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://codexa.host/templates"><img src="docs/screenshots/templates.jpg" alt="The Codexa templates page: 115 starters, 4 runtimes, 12 categories"></a>
<p align="center"><sub><b>Templates.</b> 115 starters, each captured from its own build.</sub></p>
</td>
</tr>
</table>

<p align="center">
  <a href="https://codexa.host/code-editor"><img src="docs/screenshots/editor.png" alt="The Codexa editor: the agent's run on the left with its plan, changed files and checks; the file tree and code editor on the right" width="100%"></a>
  <br>
  <sub><b>Editor.</b> The agent's plan, changed files and checks beside the code.
  Captured from a local development build using the scripted practice AI (the "Mock AI" badge), not a real model run.</sub>
</p>

## Features

<table>
<tr>
<td width="50%" valign="top">

**AI agent** · [learn more](https://codexa.host/ai-agent)
- Three modes: **Codexa Fast**, **Pro** and **Max**, all powered by Claude Sonnet 5.5 and differing in how hard the model thinks
- Build, Plan, Ask and Fix modes
- 11 tools, with every step streamed as it happens
- Attach screenshots or designs to a prompt
- Review each change as a diff; revert with one click

**Editor** · [learn more](https://codexa.host/code-editor)
- Monaco editor, file tree, quick open, search, terminal
- Version history with checkpoints you can restore
- Visual edit: click an element in the preview to change it
- Environment variables, encrypted at rest
- Share links and realtime presence

</td>
<td width="50%" valign="top">

**Run and publish** · [learn more](https://codexa.host/app-deployment)
- One sandboxed container per project
- Live preview on its own address, with device sizes and a QR code
- Publish to a Codexa subdomain or your own domain with HTTPS
- 15 pre-publish checks, deployment history, rollback
- Page-view analytics for published sites

**Platform**
- 115 templates in 12 categories
- [17 integrations](https://codexa.host/integrations): GitHub, databases, AI, payments, email, auth, analytics, hosting
- Team workspaces with four roles: owner, admin, editor, viewer
- Download your code as a ZIP, or push it to GitHub
- Plans in INR and USD with Stripe and Razorpay

</td>
</tr>
</table>

Every optional capability shows an explicit "not configured" state when its keys are missing. Nothing is faked.

## Plans

| Plan | Price | |
|---|---|---|
| **Free** | $0 | For learning and small experiments |
| **Pro** | $20 / month (₹1,499) | For independent developers shipping real products |
| **Team** | $50 / month (₹3,999) | For product teams and agencies working together |
| **Enterprise** | Custom | Custom limits, security review and dedicated support. [Talk to us](https://codexa.host/contact-sales) |

Limits and the full comparison are on **[codexa.host/pricing](https://codexa.host/pricing)**.

## Codexa for Windows

A native desktop app for Windows 10 and 11 (64-bit) that updates itself.

**[Download from codexa.host/download](https://codexa.host/download)** · [direct installer](https://github.com/sangralrahul/codexa/releases/latest/download/Codexa-Setup-x64.exe) · [all releases](https://github.com/sangralrahul/codexa/releases?q=desktop)

The app lives in [`desktop/`](desktop) (Electron + Vite + React) and is built by [`.github/workflows/desktop.yml`](.github/workflows/desktop.yml).

## Architecture

Everything runs on Cloudflare. Generated code never runs inside the web app, only inside a per-project container.

```mermaid
flowchart LR
  U([Browser / Windows app]) --> W["Next.js app<br/>Cloudflare Worker"]
  W --> D[(D1<br/>database)]
  W --> R[(R2<br/>files & published sites)]
  W --> AI["Anthropic / OpenAI"]
  W --> S["ProjectSandbox<br/>Durable Object"]
  S --> C["Runner container<br/>build · run · preview"]
  W --> P["PresenceRoom<br/>Durable Object"]
  W --> CR["Cron Trigger<br/>background jobs"]
  W --> E["Customer.io<br/>email"]
```

| Layer | Technology |
|---|---|
| Web app | Next.js 16 (App Router, Turbopack), React 19, TypeScript (strict), Tailwind CSS v4 |
| Hosting | Cloudflare Workers via `@opennextjs/cloudflare` |
| Data | Cloudflare D1 (SQLite) with Drizzle ORM; R2 for files, avatars and published sites |
| Runtime | Cloudflare Containers, one per project, owned by the `ProjectSandbox` Durable Object |
| Realtime and jobs | `PresenceRoom` Durable Object; a Cron Trigger draining a job queue |
| AI | Anthropic (Claude Sonnet 5.5) by default; OpenAI through the Responses API |
| Email | Customer.io (or Resend) |
| Desktop | Electron, Vite, React |
| Testing | Vitest (unit and integration), Playwright (end to end) |

## Run it locally

**Requirements:** Node.js 22+. On Linux, `npm run dev:all` runs everything natively. On Windows or macOS, use `npm run cf:preview` for live previews (needs Docker Desktop).

```bash
git clone https://github.com/sangralrahul/codexa.git
cd codexa
cp .env.example .env.local      # set SESSION_SECRET and ENCRYPTION_KEY (openssl rand -base64 32)
cp .env.local .env              # the side services read .env
npm install                     # also copies Monaco into public/monaco
npm run db:migrate              # creates the local D1 database
npm run runner:prepare          # once: prebuilt dependencies for the templates
npm run dev:all                 # web :3000 · runner :4000/:4100 · realtime :4200
```

Open http://localhost:3000 and sign up.

<details>
<summary><b>Try the AI without a provider key</b></summary>

<br>

Set `AI_MOCK=1` (development and test only; the editor shows a "Mock AI" badge and replies are scripted). Real generation needs `ANTHROPIC_API_KEY`.

Without an email provider, verification and invite emails are stored and readable at http://localhost:3000/dev/mailbox (development only).

</details>

<details>
<summary><b>Run the production build locally (Cloudflare runtime)</b></summary>

<br>

Copy `.dev.vars.example` to `.dev.vars`, then:

```bash
npm run cf:preview              # production build in local workerd, real containers via Docker
```

Open http://localhost:8787.

</details>

<details>
<summary><b>Configuration</b></summary>

<br>

All variables are documented in `.env.example` (local) and `.dev.vars.example` / `wrangler.jsonc` (Cloudflare).

| Variable | Required | Enables |
|---|---|---|
| `SESSION_SECRET`, `ENCRYPTION_KEY`, `APP_URL` | Yes | Sessions, encrypted secrets, absolute links |
| `ANTHROPIC_API_KEY` | No | AI generation (Codexa Fast, Pro and Max) |
| `OPENAI_API_KEY` | No | AI image generation; text generation when no Anthropic key is set |
| `CUSTOMERIO_APP_API_KEY` or `RESEND_API_KEY` | No | Verification, reset and invite emails |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | No | GitHub sign-in, import and push |
| `STRIPE_*`, `RAZORPAY_*` | No | Paid plans |

</details>

<details>
<summary><b>Scripts</b></summary>

<br>

| Command | What it does |
|---|---|
| `npm run dev` / `npm run dev:all` | Web app / web + runner + realtime |
| `npm run cf:preview` | Production build in the local Cloudflare runtime |
| `npm run cf:deploy` | Build and deploy to Cloudflare |
| `npm run lint` · `npm run typecheck` | ESLint · TypeScript (app and worker) |
| `npm run test` | Unit and integration tests on a local D1 copy |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run db:generate` · `npm run db:migrate` | Drizzle migrations |

</details>

<details>
<summary><b>Project structure</b></summary>

<br>

```text
src/
  app/            Routes: (marketing) site, (auth), (app) workspace, admin, api
  components/     UI primitives, marketing, workspace, editor, AI, settings
  config/         Site, routes, plans, integrations, AI models
  lib/            auth, ai, runtime, deploy, billing, integrations, jobs, services
  db/             Drizzle schema and D1 helpers
  templates/      Runnable starter templates
worker/           Worker entry, ProjectSandbox, PresenceRoom, published sites, redirects
containers/       Runner container image
services/         Runner and realtime servers (local development)
desktop/          Codexa for Windows (Electron)
content/          Docs, guides, blog and changelog (Markdown)
tests/            unit · integration · e2e
docs/             Runtime, AI engine, billing, Cloudflare, design system
```

</details>

## Deploy to Cloudflare

Follow [`docs/CLOUDFLARE.md`](docs/CLOUDFLARE.md), a step-by-step guide in plain language. In short:

```bash
npm run setup                   # guided: secrets, D1, R2, build and deploy
npm run db:migrate:remote       # apply migrations to the production database
npm run cf:deploy               # every later deploy
```

Needs the Workers Paid plan. Codexa runs on `workers.dev` without a domain; live previews and published sites also need your own domain on Cloudflare (one wildcard DNS record). The production site is **[codexa.host](https://codexa.host)**.

## Security

- Authorization is checked on the server for every route and action (`assertProjectAccess`, `assertWorkspaceRole`)
- `__Host-` httpOnly session cookies with hashed tokens; scrypt password hashing
- AES-256-GCM for stored secrets, which are never sent back to the browser
- Zod validation on every request body; rate limits on auth, AI and public forms
- HSTS, Content-Security-Policy and Cross-Origin-Opener-Policy headers
- Generated code runs only in isolated containers, never in the web process
- Audit logs, idempotent payment webhooks, confirmation for destructive SQL

More at **[codexa.host/security](https://codexa.host/security)**. To report a vulnerability, see [responsible disclosure](https://codexa.host/responsible-disclosure). No third-party security certifications are claimed.

## Documentation

**Using Codexa:** [Docs](https://codexa.host/docs) · [Features](https://codexa.host/features) · [Templates](https://codexa.host/templates) · [Integrations](https://codexa.host/integrations) · [Support](https://codexa.host/support)

**Working on this repository:**

| Guide | Covers |
|---|---|
| [`docs/CLOUDFLARE.md`](docs/CLOUDFLARE.md) | Deploying and operating on Cloudflare, moving domains |
| [`docs/RUNTIME.md`](docs/RUNTIME.md) | Sandbox, previews and the runner |
| [`docs/AI_ENGINE.md`](docs/AI_ENGINE.md) | Agent, tools, streaming, repair and the model modes |
| [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md) | Provider connections, GitHub, databases |
| [`docs/BILLING.md`](docs/BILLING.md) | Plans, quotas, Stripe and Razorpay |
| [`docs/API_CONTRACT.md`](docs/API_CONTRACT.md) | HTTP API |
| [`docs/DESIGN.md`](docs/DESIGN.md) | Design system, tokens and motion |
| [`CLAUDE.md`](CLAUDE.md) | Engineering conventions every change follows |

## License

Proprietary. © Codexa. All rights reserved.

<div align="center">
<br>

**[codexa.host](https://codexa.host)**

<sub>Built on Cloudflare. Trademarks belong to their owners; no partnership implied.</sub>
</div>
