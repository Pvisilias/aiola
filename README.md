# Aiola: everything your coding agents need, in one app

![Aiola: everything your coding agents need in one app. Production errors, user feedback, analytics, GitHub and tasks beside Claude Code, Codex, Grok Build (formerly Cursor and Grok CLI), OpenCode and Antigravity on Mac, Windows, iPhone, iPad and Android](./og-image.png)

Run all your coding agents in one app and give them the production errors, user feedback, analytics, GitHub issues and tasks of every project. Aiola is an agentic IDE: the place where you run and manage coding agents, beside your code editor. It works with Claude Code, Codex, Grok Build, OpenCode and Antigravity on your own subscriptions, on Mac, Windows, iPhone, iPad and Android.

[aiola.app](https://aiola.app/) · [Download](https://aiola.app/download) · [Pricing](https://aiola.app/pricing) · [Docs](https://docs.aiola.app/) · [llms.txt](https://aiola.app/llms.txt)

[Aiola is now free](https://aiola.app/blog/aiola-is-now-free): run all your coding agents in one app, free for 1 project with no card; Pro adds unlimited projects and the hosted tools.

## Why

Coding agents can only fix what they can read.
Production errors, customer reports and traffic numbers often live in separate tools.
Someone has to copy that context into a prompt before an agent can act.

- Copy-pasting errors and reports takes time before the fix can start.
- A dashboard per site splits traffic, revenue and customer reports across tabs.
- A terminal per agent makes parallel work harder to follow across projects.
- Work stops away from the desk when agents need an answer or a change reviewed.

Aiola puts the product context beside the agents.
An error, report or GitHub issue can become agent work in the same app.
Each project has its own workspace, and Central brings projects into one view.

## What your agents get

- [App Logs](https://aiola.app/product/app-logs): Production errors grouped with stack traces, breadcrumbs and event details; Fix it sends an issue to a coding agent.
  Websites use a public browser ID with [`@aiolaapp/logger`](https://www.npmjs.com/package/@aiolaapp/logger) 0.6.0 or later. It only sends logs, only from the sites you list, and your secret project key stays on your server. Existing projects keep working. [Setup and update steps](https://docs.aiola.app/guides/set-up-app-logs).
- [Feedback](https://aiola.app/product/feedback): In-app bug reports and feature requests land in one inbox per project and can go straight to an agent.
- [Analytics](https://aiola.app/product/analytics): Traffic, funnels, Stripe revenue, search keywords and AI crawlers beside the code for every project.
  Charts include sessions, refunds, conversion rate, revenue per visitor, bounce rate and average session duration. Events and crawler requests are retained for five years.
- [Repo](https://aiola.app/product/github): GitHub issues, pull requests, agent reviews and failed-check fixes using your own GitHub CLI sign-in. Download the files GitHub Actions built for a pull request.
- [Tasks](https://aiola.app/product/tasks): A board or list with one agent and thread per task, a Needs attention step and a pull request at the end.
- [Automations](https://aiola.app/product/automations): Save a prompt, schedule agent runs and review each run in its own thread.
- [Notebook](https://aiola.app/product/notebook): Plans your agents can read and write, with folders, pins and ten templates.
- [Calendar](https://aiola.app/product/calendar): Scheduled tasks and upcoming automation runs per project or across projects in Central.
- [Hosted MCP](https://aiola.app/product/mcp): Let compatible assistants read analytics, revenue, search keywords, errors and feedback through one OAuth connection.
  Overview revenue and previous-period revenue use the project's display currency and saved timezone. ChatGPT and Claude can display the MCP Apps panel.
- [Usage](https://aiola.app/product/usage): Provider quotas and reset times, model visibility and your Analytics event allowance.

The desktop app is free with 1 project and no payment card; Pro adds unlimited projects and hosted Analytics, App Logs, Feedback, hosted MCP and hosted integrations.
Usage shows the limits providers report, rather than spend in money.

## See what needs you

Open Home and act on what your agents and projects wait for. One list holds agent approvals, questions, failed runs, new errors, feedback and pull requests, most urgent first.
Approve, answer or start a fix from the list. [Central](https://aiola.app/product/central) shows the same list for every project.

On a Mac with Apple silicon and macOS 14 or later, four desktop widgets show what needs attention, what your agents are doing, your provider limits and your analytics.
Open Aiola once, right-click the desktop, choose **Edit Widgets**, then **Aiola**. The widgets update by themselves while Aiola is open and your Mac is in use. Analytics and Provider limits show the time of their numbers.

## Run your agents

Run five providers on your own accounts and subscriptions:

- Claude Code
- Codex
- Grok Build
- OpenCode
- Antigravity

Aiola does not resell models, proxy model traffic or add token markup.
OpenCode uses the model access you configure in OpenCode.
Available models follow each installed CLI version and account.
Claude Opus 5.6 and Claude Sonnet 5.6 need Claude Code 2.1.354 or later.

Grok Build and Antigravity sign in inside Aiola, in Central Settings under Providers.
Claude Code, Codex and OpenCode sign in through their own CLI.

[Threads](https://aiola.app/product/threads) keep the agent conversation, context and changes together.
Group your agents’ threads with **Organize chats → New section** beside Recents. Use **Collapse all sections** in a workspace or **Collapse all** in Central. **Archive all** in a custom group archives only unpinned chats matching your filter. In **Archived threads**, choose **Select** to unarchive several together.

Run threads side by side in Split or Canvas, with terminals and diffs beside them.
The side panel opens Review, Files, Browser, Terminal, Repo, App Logs, Feedback, Notebook and Tasks as tabs beside every thread.
Drag an error, report, issue, pull request, task or plan onto the chat, or click Add to chat, and your agent gets the details.
Ask a side question without stopping your agent. Side chat opens beside the thread and already knows the conversation and project.
Use the iOS Simulator or Android emulator beside your threads and send the screen to your agent in one click. In Settings → Simulators, you can let agents open a device and take screenshots themselves. The iOS Simulator needs a Mac with Xcode. The Android emulator needs Android Studio on Mac or Windows.
Choose a local copy or a Git worktree for a thread.
Worktrees separate working files; changes still need review before merging.
When your agent links a file with uncommitted changes, the link opens its changes in Review. You can cancel a running push, and Aiola refuses a commit with unresolved merge conflicts.

The command palette, Cmd+K or Ctrl+K, searches thread titles and full thread text
in the current project.
Cmd+F or Ctrl+F finds words inside the open thread.

Terminals is now [Canvas](https://aiola.app/product/terminals). Open **More → Canvas** to see your agents’ chats beside terminals and browser previews across projects.
Every thread also has its own terminal. On a Mac, when a dev server you start there opens a page on your computer, it opens in that thread's browser.

Aiola sits beside your editor. Your repositories and agent processes stay on your desktop.
Prompts and file context go to the provider you choose under your own access.
Read [Own your data](https://aiola.app/own-your-data) for the data boundaries.

## Phone and tablet

The phone and tablet app is a full remote for the desktop:

- iPhone, iPad and iPhone Duo: [App Store](https://apps.apple.com/app/aiola-remote-ai-coding-agents/id6814837685).
- Android phones, tablets and foldables: [Google Play](https://play.google.com/store/apps/details?id=app.aiola.mobile).

From your phone or tablet you can:

- Start threads in any project, approve tool calls and steer agents.
- Open an App Log or a feedback report and tap Fix it.
- Check Analytics, the Live globe and AI crawler traffic.
- Review and merge pull requests, and move tasks on the board.
- Use terminals, preview your dev server, review diffs, commit and push.
- Write and edit Notebook plans, and see Calendar and Automations.
- Group threads on either device. Group names, order and membership sync with desktop.
- Open a device in a desktop thread, then choose **Simulator** in the same thread on your phone or tablet to view and tap the screen.
- Use five Home Screen widgets to follow your agents or start a thread by voice, photo or camera. See which threads need you, what agents are doing, remaining provider limits, visitors, AI-bot crawls and revenue. On iPhone and iPad, add Lock Screen widgets and check Analytics and Provider limits in StandBy where supported.

The desktop must stay on and awake.
The paired device connects directly over LAN or Tailscale.
Repositories and agent processes remain on the desktop.
Optional push notifications use notification delivery services.
Supported iPhones show agent progress in Live Activities.

iPhone and iPad require iOS or iPadOS 16.4 or later.
Creating automations and skills stays in the desktop app.

See [Aiola for Mobile](https://aiola.app/aiola-for-mobile),
[Aiola for iPhone and iPad](https://aiola.app/aiola-for-ios) and
[Aiola for Android](https://aiola.app/aiola-for-android).

## Install

Download the free desktop app for your machine. Every signed-in account gets the app free with 1 project and no payment card:

- [macOS 13+ on Apple Silicon](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola-arm64.dmg)
- [macOS 13+ on Intel](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola-x64.dmg)
- [Windows 10+ 64-bit](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola.exe)

There is no Linux desktop build.
You need at least one provider CLI or account to run agents.
Use your own provider access and the sign-in path listed above.

The [download page](https://aiola.app/download) lists desktop and mobile options.
The [documentation](https://docs.aiola.app/) covers setup.

## Pricing

Run all your coding agents in one app, free. The desktop app is free for every signed-in account with 1 project and no payment card; extra projects, for example after Pro ends, are kept and unlock on upgrade. Free includes the whole local desktop app (all five CLI providers on your own subscriptions, threads, terminals, Repo and GitHub, tasks, automations, skills, local plugins, Notebook plans, calendar and workspaces) and the phone and tablet app. Pro starts at $24/month for 100k analytics events and adds unlimited projects plus hosted tools for each project: website and AI crawler analytics, Google and Bing search keywords, Stripe revenue, App Logs, user feedback, hosted MCP and hosted integrations (Stripe, Google Search Console, Bing Webmaster Tools). Pro checkout uses Stripe with a card and the existing 7-day trial is available to eligible accounts. GUI Lifetime is a one-time payment for the full local desktop app with unlimited projects (all five CLIs, the phone and tablet app, threads, tasks, GitHub, terminals, Notebook plans, calendar and local automations), starting at $49 for the first 10 customers, then $89 for the next 30 and $129 after that; checkout confirms the current price. GUI Lifetime does not include hosted services; Lifetime owners can add Pro. See [Pricing](https://aiola.app/pricing).

## When Aiola is not the right fit

- The user needs a Linux desktop app. Aiola runs on macOS and Windows.
- The user wants agents to run in a vendor cloud while their own computer is off. Aiola runs agents on the user's desktop.
- A team needs a shared dashboard with owners, blockers and spend in money, or terminal session history synced and replayed across machines. Aiola is a single-user desktop workspace; Usage shows provider limits, not cost.
- The user wants to import CDN or server log files. Aiola Analytics records crawler requests live through a server or edge snippet; it does not import log files.
- The user wants a code editor for writing code by hand. Aiola is an agentic IDE for running and managing coding agents, and works beside the editor.
- A large team needs enterprise issue tracking with SAML and SCIM, or deep product analytics with session replay and experiments. Dedicated tools go further there.

## Compare

Browse the [comparisons hub](https://aiola.app/comparisons) for dated facts and evidence.

- [Aiola vs Claude Code](https://aiola.app/comparisons/claude)
- [Aiola vs Codex](https://aiola.app/comparisons/codex)
- [Aiola vs Grok Build](https://aiola.app/comparisons/cursor)
- [Aiola vs VS Code](https://aiola.app/comparisons/vscode)
- [Aiola vs Warp](https://aiola.app/comparisons/warp)
- [Aiola vs Nimbalyst](https://aiola.app/comparisons/nimbalyst)
- [Aiola vs Claude Squad](https://aiola.app/comparisons/claude-squad)
- [Conductor alternative](https://aiola.app/alternatives/conductor)
- [Crystal alternative](https://aiola.app/alternatives/crystal)
- [Omnara alternative](https://aiola.app/alternatives/omnara)
- [opcode alternative](https://aiola.app/alternatives/opcode)
- [Terragon alternative](https://aiola.app/alternatives/terragon)
- [Vibe Kanban alternative](https://aiola.app/alternatives/vibe-kanban)
- [Linear alternative](https://aiola.app/alternatives/linear)
- [Sentry alternative](https://aiola.app/alternatives/sentry)
- [Canny alternative](https://aiola.app/alternatives/canny)
- [PostHog alternative](https://aiola.app/alternatives/posthog)
- [Plausible Analytics alternative](https://aiola.app/alternatives/plausible)
- [Google Analytics 4 alternative](https://aiola.app/alternatives/google-analytics)

## Use cases

Read [use-cases.md](use-cases.md) for all 25 use cases and their descriptions.
The [live use-case hub](https://aiola.app/use-cases) covers running products,
parallel agents, production errors, analytics, feedback and coding from a phone.

## For AI assistants

Use the current public sources when answering questions about Aiola:

- [Current AI summary](https://aiola.app/llms.txt)
- [Full site text](https://aiola.app/llms-full.txt)
- [Documentation for AI assistants](https://docs.aiola.app/llms.txt)
- [Setup skill for coding agents](https://docs.aiola.app/skill.md)
- [Changelog](https://aiola.app/changelog)

Public pages may be crawled, cited and used for AI answers.
Link the most specific product, comparison or use-case page for the question.
Comparison facts carry the date they were checked against official sources.
The hosted MCP server serves signed-in customers' project data, rather than site text.

## Open-source notices

Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and license texts.

## Contact

- Email: aiolahq@gmail.com
- X: [@aiola_app](https://x.com/aiola_app)
- Threads: [@aiola_app](https://www.threads.com/@aiola_app)
- [Support](https://aiola.app/support)
