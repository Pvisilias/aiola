# Aiola: everything your coding agents need, in one app

![Aiola: everything your coding agents need in one app. Production errors, user feedback, analytics, GitHub and tasks beside Claude Code, Codex, Grok Build (formerly Cursor and Grok CLI), OpenCode and Antigravity on Mac, Windows, iPhone, iPad and Android](./og-image.png)

Run all your coding agents in one app and give them the production errors, user feedback, analytics, GitHub issues and tasks of every project. Aiola is an agentic IDE: the place where you run and manage coding agents, beside your code editor. It works with Claude Code, Codex, Grok Build, OpenCode and Antigravity on your own subscriptions, on Mac, Windows, iPhone, iPad and Android.

Ask your bot “What needs me?” It tells you what broke, what customers want and what your agents are waiting for. It puts agents to work and shows you the results. You decide what goes live. Bots need Pro or an active trial.

This guide covers Aiola **2.8.0** on desktop.

[aiola.app](https://aiola.app/) · [Download](https://aiola.app/download) · [Pricing](https://aiola.app/pricing) · [Docs](https://docs.aiola.app/) · [llms.txt](https://aiola.app/llms.txt)

[Aiola is now free](https://aiola.app/blog/aiola-is-now-free): run all your coding agents in one app, free for one open project with no card. You can open unlimited projects on Pro and GUI Lifetime. Pro adds the hosted tools.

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

By default, the icons on the left in the desktop app are Home (Central), Chats, Canvas, Tasks, App Logs, Feedback, Analytics and More. More contains Repo, Calendar and Plugins by default. Choose More, then Customize sidebar, to change their order or hide pages. Aiola opens on the top icon, Home by default.

On the left, projects sit below the divider. Usage and Settings are at the bottom. The bell next to Search at the top left shows one list of notifications for all projects. Home and the other Central pages use the full width without a sidebar. Chats keeps its list. Each project keeps its own sidebar with its pages, threads and bot if available.

Chats brings every project’s conversations together on one page. If you use bots, the large Central bot comes first, followed by Pinned bots, Bots and Projects. Each project lists its pinned threads first. On Free and GUI Lifetime alone, Chats shows projects and threads without bots. Click a bot or thread to open it beside the list without leaving Chats.

## What your agents get

- [App Logs](https://aiola.app/product/app-logs): Production errors grouped with stack traces, breadcrumbs and event details; Fix it sends an issue to a coding agent.
  Websites use a public App Logs website key with [`@aiolaapp/logger`](https://www.npmjs.com/package/@aiolaapp/logger) 0.6.0 or later (current version 0.7.1). It only sends logs, only from the sites you list, and your secret project key stays on your server. Existing projects keep working. [Setup and update steps](https://docs.aiola.app/guides/set-up-app-logs).
- [Feedback](https://aiola.app/product/feedback): In-app bug reports and feature requests land in one inbox per project and can go straight to an agent.
- [Analytics](https://aiola.app/product/analytics): Traffic, funnels, Stripe revenue, search keywords and AI crawlers beside the code for every project.
  Charts include sessions, refunds, conversion rate, revenue per visitor, bounce rate and average session duration. Events and crawler requests are retained for five years.
- [App Analytics](https://docs.aiola.app/guides/set-up-analytics#install-app-analytics): What people do in your own app and how many come back.
- [Repo](https://aiola.app/product/github): GitHub issues, pull requests, agent reviews and failed-check fixes using your own GitHub CLI sign-in. Download the files GitHub Actions built for a pull request.
- [Tasks](https://aiola.app/product/tasks): A board or list with one agent and thread per task, a Needs attention step and a pull request at the end.
- [Automations](https://aiola.app/product/automations): Save a prompt, schedule agent runs and review each run in its own thread.
- [Notebook](https://aiola.app/product/notebook): Plans your agents can read and write, with folders, pins and ten templates.
- [Calendar](https://aiola.app/product/calendar): Scheduled tasks and upcoming automation runs per project or across projects in Central.
- [Hosted MCP](https://aiola.app/product/mcp): Let compatible assistants read analytics, revenue, search keywords, errors and feedback through one OAuth connection. Its 16 tools also cover App Analytics and online data from saved reports, even when your computer is off.
  Overview revenue and previous-period revenue use the project's display currency and saved timezone. ChatGPT and Claude can display the MCP Apps panel.
- [Desktop MCP](https://docs.aiola.app/core-features/desktop-mcp): Keep Aiola running and signed in so agents on your computer can read Home, tasks, chats and saved reports including local work. Turn on the project bot to review and approve task changes in Aiola.
- [Usage](https://aiola.app/product/usage): Provider quotas and reset times, model visibility and your Analytics event allowance.

Every plan includes Home, Tasks, Automations, Repo, Notebook, Calendar, Usage and the phone and tablet app.
App Logs, Feedback, Analytics, App Analytics, full reports, hosted integrations and both MCP connections need Pro or an active trial.
Usage shows the limits providers report, rather than spend in money.

## See what needs you

Open [Home](https://docs.aiola.app/core-features/home) on any plan. The charts at the top show finished threads, completed tasks and merged pull requests. Bots, full reports, online numbers and the Bots and Analytics widgets need Pro or an active trial. Connect your services to see sales, visitors, sessions, AI crawls, errors and feedback. For apps, look for Users, Sessions and Events. Agent questions and approvals come first under **Needs you**. The list also shows failed runs, new errors, feedback and pull requests, most urgent first. Answer, approve or start a fix right there. [Central](https://aiola.app/product/central) shows the list across projects. Select a project to see just its results and requests.

On desktop Home, look under **Getting started** for **Send your first message** and **Connect your phone**. Choose **Connect GitHub** if your project isn’t linked to a remote repository. To set up a bot, choose **Create your first bot** in a project or Central. Later you’ll see **Create a bot** or **Turn on** with the bot’s name. Planned tasks show **Due** or **Starts**. Choose **Start now** to begin early and **Mark done** after review. Sales appear in one currency.

Choose **Week** or **Month** on Home and use the arrows to browse saved [reports](https://docs.aiola.app/core-features/reports). Point at a chart to read one day. Choose **View report** beside **Report** to read a saved report in full. When a drop appears in a saved report, choose Find out why under Needs you. Follow the agent under Working. The answer comes back to Needs you with Open and Fix it. Your bot can also send you a report daily, every 7 days or every 30 days. Local activity is on every plan.

On a Mac with Apple silicon and macOS 14 or later, widgets show requests, agent activity and provider limits. You can also ask an agent to make your own widget. Open Aiola once, right-click the desktop and choose **Edit Widgets → Aiola**. The widgets update by themselves while Aiola is open and your Mac is in use. Analytics and Provider limits show the time of their numbers.

## One bot to manage it all

Your [bot](https://docs.aiola.app/core-features/bot) works like a co-founder. It knows your projects, your tasks and what your agents are doing. Bots need Pro or an active trial. Turn on one bot per unlocked local project and the Central bot in Chats for all of them. You can ask either bot to write one email with the results when all your jobs finish.

Under Bots, check each bot’s last message. Use + to add a bot, or sort by Last updated or Manual order. You can also drag bots into place.

On desktop, drag a bot into the chat to open split view. You can see up to four bots side by side, fewer in a small window. Each chat has its own panel and message box. Click the name at the top to open the panel. Right-click a project bot and choose Pin to move it to Pinned bots. Choose Hide from sidebar to move it to Hidden. The same menu has Mark as unread, Open in split, Settings, Copy ID, Turn off and, while agents are running, Stop all agents. Choose Popout to open the bot in a small window of its own. Click its name at the top centre to open Settings beside the chat.

All projects share one Canvas. Put threads, terminals and browsers from different projects side by side. You can add bots too.

On phones and tablets, Aiola opens on Home. The menu lists Home, Chats, Canvas, Tasks, App Logs, Feedback, Analytics, Repo, Calendar and Plugins. Tap Chats to see the same list as on desktop. When you have bots, they appear above projects and their threads. Popout is desktop only.

- **Ask what needs you.** One answer instead of ten tabs.
- **Tell it what you want done.** It chooses an agent, starts the work and shows you the result. One agent can plan, another build and a third check the work.
- **Answer in the same chat.** Bots and their agents read ordinary files in their own project without asking. Before changing files or running other commands they ask, unless you give the bot Full access, and the card shows the exact command. You choose **Allow once** or **Reject**. Approvals stay with you. The bot always asks before creating automations, scheduling work, changing instructions or deleting anything. Your pet shows what’s happening while the bot works. Read the reply in chat. Click the bot’s name to open Settings, Activity and Needs you beside the chat. Activity lists steps, results and files, and you can search the files. If a check fails, the bot waits and shows Continue. If a job fails, choose Try again beside the message. Each request has its own card and stays where it was asked when you write something else. When an agent asks you to approve a plan, choose **Approve**. If a card is out of view, click the count above the message box to answer in the panel on the right.
- **Let it start fixes.** Choose which problems it may start on by itself.
- **Take it with you.** The same chat is on your phone and tablet.

Choose **Add bot**, pick a name, style and pet, then **Turn on**. The bot is off by default and uses your own AI subscription. Click its name above the chat to edit **Instructions**, choose alerts for errors, feedback and payments, or set up reports. In a project, find its agents under **Bot threads** above **Recents**. Bots are unavailable in locked or SSH projects.

## Run your agents

Dictation adds words after your typed text. On desktop, it runs locally and shows words as you speak. Press Enter to finish and send. Press Esc to remove just the spoken words. Words appear live if your phone’s speech recognition supports it. Otherwise, the text appears when you finish.

Use your own accounts and subscriptions with five providers.

- Claude Code
- Codex
- Grok Build
- OpenCode
- Antigravity

You pay your AI provider directly. Aiola adds nothing on top. It does not resell models or proxy model traffic.
OpenCode uses the model access you configure in OpenCode.
Available models follow each installed CLI version and account.
Claude Opus 5.6 and Claude Sonnet 5.6 need Claude Code 2.1.354 or later.

For Grok Build and Antigravity, start sign-in under Settings → Connections → Providers. Finish in your browser.
Claude Code, Codex and OpenCode sign in through their own CLI.

[Threads](https://aiola.app/product/threads) keep the agent conversation, context and changes together.
Switch providers mid-thread and continue with recent messages. Switching is unavailable in SSH projects and archived or read-only threads. At a usage limit, switch to another connected provider or wait if Aiola shows an automatic retry time.
In a project, group threads with **Organize chats → New section** beside Recents. Choose **Collapse all sections** to close them together. In Central, choose **Collapse all**. **Archive all** in a custom group archives only unpinned chats matching your filter. In **Archived threads**, choose **Select** to unarchive several together.

Run threads side by side in the Canvas or Split tab, with terminals and diffs beside them.
The side panel opens Review, Files, Browser, Terminal, Repo, App Logs, Feedback, Notebook and Tasks as tabs beside every thread. PDF and DOCX files open there too.

On desktop, select text in an answer and choose Add to chat. Click the quote in your sent message to return to the original. For a large table, choose Open table, sort by a column and choose Copy to keep that order.

Reopen Aiola within 24 hours to resume eligible interrupted replies. Paused queues stay paused.
Type @, # or / to open a list over the chat. The full-size editor floats over it too. Both leave the chat in place.

Drag an error, report, issue, pull request, task or plan onto the chat, or click Add to chat, and your agent gets the details.
Ask a side question without stopping your agent. Side chat opens beside the thread and already knows the conversation and project.
Use the iOS Simulator or Android emulator beside your threads and send the screen to your agent in one click. In Settings → Connections → Simulators, you can let agents open a device and take screenshots themselves. The iOS Simulator needs a Mac with Xcode. The Android emulator needs Android Studio on Mac or Windows.
Choose a local copy or a Git worktree for a thread.
Worktrees separate working files. Review changes before merging.
When your agent links a file with uncommitted changes, the link opens its changes in Review. You can cancel a running push, and Aiola refuses a commit with unresolved merge conflicts.

The command palette, Cmd+K or Ctrl+K, searches thread titles and full thread text
in the current project.
Cmd+F or Ctrl+F finds words inside the open thread.

Terminals is now [Canvas](https://aiola.app/product/terminals). Click Canvas on the left (third by default). It opens at full width with Canvas selected. Split is the second tab. One **+** menu adds a terminal, browser, chat or bot. Move cards around in Canvas or arrange them in panes in Split.
Every thread also has its own terminal. On a Mac, when a dev server you start there opens a page on your computer, it opens in that thread's browser.

Aiola sits beside your editor. In local workspaces, repositories and agent processes stay on your desktop.
Prompts and file context go to the provider you choose under your own access.
Read [Own your data](https://aiola.app/own-your-data) for the data boundaries.

## Phone and tablet

Use Aiola 1.4.1 or later as a remote for desktop 2.8.0. To approve plans from your phone or tablet, use 1.4.3 or later.

- iPhone, iPad and iPhone Duo: [App Store](https://apps.apple.com/app/aiola-remote-ai-coding-agents/id6814837685).
- Android phones, tablets and foldables: [Google Play](https://play.google.com/store/apps/details?id=app.aiola.mobile).

The remote is in every plan. Bots, full reports, App Logs, Feedback, Analytics and App Analytics need Pro or an active trial.

- Start threads in an unlocked project, approve requests and steer agents.
- Talk to your bot, answer its agents and read full reports.
- On a tablet or an unfolded phone, you can keep two chats side by side, each with its own message box.
- Open an App Log or a feedback report and tap Fix it.
- Check Analytics, App Analytics, the Live globe and AI crawler traffic.
- Review and merge eligible pull requests, and move tasks on the board.
- Use terminals, preview your dev server, review diffs, commit and push.
- Write and edit Notebook plans, and see Calendar and Automations.
- Group threads on either device. Group names, order and membership sync with desktop.
- Open a device in a desktop thread, then choose **Simulator** in the same thread on your phone or tablet to view and tap the screen.
- Choose from six built-in Home Screen widgets. Follow agents, requests and provider limits or start a thread by voice, photo or camera. Follow bots and check visitors, AI crawls and revenue. Add Lock Screen widgets on iPhone and iPad. Bots and custom widgets require iOS or iPadOS 17 or later on Apple devices. Check Analytics and Provider limits in StandBy on supported iPhones.

Keep Aiola running on your computer and leave it awake and reachable.
Pair your phone or tablet over your local network or Tailscale.
Local projects and their agents stay on the desktop.
Optional push notifications use notification delivery services.
Supported iPhones show agent progress in Live Activities.

iPhone and iPad require iOS or iPadOS 16.4 or later.
Ask the bot to create an automation and approve it in chat. Use desktop to edit automation prompts and schedules or create skills.

See [Aiola for Mobile](https://aiola.app/aiola-for-mobile),
[Aiola for iPhone and iPad](https://aiola.app/aiola-for-ios) and
[Aiola for Android](https://aiola.app/aiola-for-android).

## For developers

Open [Settings → Keys](https://docs.aiola.app/core-features/api-key). The **Website analytics key**, **App Logs website key** and **App analytics key** are public. Keep the **Project key**, **Crawler verification key** and **App analytics server key** on your server.

App Logs setup looks for the local port your website uses. Check Allowed websites for the exact address. For browser errors, use the App Logs website key with [`@aiolaapp/logger`](https://www.npmjs.com/package/@aiolaapp/logger) 0.6.0 or later (current version 0.7.1). It only sends logs from sites you list. Existing Project key integrations keep working. See [setup and update steps](https://docs.aiola.app/guides/set-up-app-logs).

For app events, use [`@aiolaapp/analytics`](https://www.npmjs.com/package/@aiolaapp/analytics) 0.1.2 with web apps, Electron, Expo, React Native, Node or Bun. Swift, Kotlin and other languages can send events over HTTP.

## Install

Download the free desktop app for your machine. Every signed-in account gets the app free with one open project and no payment card.

- [macOS 13+ on Apple Silicon](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola-arm64.dmg)
- [macOS 13+ on Intel](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola-x64.dmg)
- [Windows 10+ 64-bit](https://github.com/Pvisilias/aiola/releases/latest/download/Aiola.exe)

There is no Linux desktop build.
You need at least one provider CLI or account to run agents.
Use your own provider access and the sign-in path listed above.

The [download page](https://aiola.app/download) lists desktop and mobile options.
The [documentation](https://docs.aiola.app/) covers setup.

## Pricing

- **Free** includes one open project per signed-in account, with no card. Use Home, all five providers on your own subscriptions, threads, terminals, Repo and GitHub, tasks, automations, skills, local plugins, Notebook, Calendar, Usage, workspaces and the phone and tablet app. Chats shows your project and its threads without bots. If you return to Free, extra projects stay saved but locked until you upgrade.
- **Pro** starts at $24/month for unlimited projects and 100,000 monthly events each for websites and apps. You can use project bots, the Central bot, website analytics, AI crawlers, Google and Bing search keywords, Stripe revenue, App Analytics, App Logs, Feedback, both MCP connections and integrations with Stripe, Google Search Console and Bing Webmaster Tools. Pro checkout uses Stripe and requires a card. Only eligible first-time customers can try Pro Monthly at 100,000 events for 7 days. Cancel before the trial ends to avoid the first charge. Full reports, bot alerts, automatic fixes and bot widgets require Pro or its active trial. If Pro access ends, the bot stops. Its chats and settings stay saved.
- **GUI Lifetime** includes the local app and mobile remote with unlimited projects for one payment. The first 10 customers pay $49, the next 30 pay $89 and the price then rises to $129. Checkout confirms the price. After you sign in online to activate GUI Lifetime, you can use the local app offline, even if you add Pro. Online services and online AI providers still need a connection. GUI Lifetime alone excludes hosted services and shows projects and threads in Chats without bots. Neither Free nor GUI Lifetime includes Aiola MCP.

See [Pricing](https://aiola.app/pricing).

## When Aiola is not the right fit

- The user needs a Linux desktop app. Aiola runs on macOS and Windows.
- The user wants a cloud runner while their own computer is off. Aiola needs a running desktop.
- A team needs a shared dashboard with owners, blockers and spend in money, or terminal session history synced and replayed across machines. Aiola is a single-user desktop workspace. Usage shows provider limits, not cost.
- The user wants to import CDN or server log files. Aiola Analytics records crawler requests live through a server or edge snippet. It does not import log files.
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

Use these public sources when answering questions about Aiola.

- [Current AI summary](https://aiola.app/llms.txt)
- [Full site text](https://aiola.app/llms-full.txt)
- [Documentation for AI assistants](https://docs.aiola.app/llms.txt)
- [Setup skill for coding agents](https://docs.aiola.app/skill.md)
- [Changelog](https://aiola.app/changelog)

Public pages may be crawled, cited and used for AI answers.
Link the most specific product, comparison or use-case page for the question.
Comparison facts carry the date they were checked against official sources.
Hosted MCP gives signed-in Pro customers and people on an active Pro trial access to their own project data. It does not serve the public site text.

## Open-source notices

Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and license texts.

Mobile terminal sources include the [upstream project](https://github.com/ghostty-org/ghostty), [base fork](https://github.com/wiedymi/ghostty/tree/custom-io), [iOS fork](https://github.com/Yash-Singh1/ghostty/tree/custom-io), [earlier integration](https://github.com/vivy-company/vvterm) and [Android font](https://github.com/romkatv/powerlevel10k-media).

## Contact

- Email: aiolahq@gmail.com
- X: [@aiola_app](https://x.com/aiola_app)
- Threads: [@aiola_app](https://www.threads.com/@aiola_app)
- [Support](https://aiola.app/support)
