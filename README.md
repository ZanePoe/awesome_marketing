🌐 **English** · [简体中文](locales/zh/README.md)

# Awesome Marketing

**A curated map of open marketing Skills, social-data MCPs, publishing tools, SEO/GEO systems, CRMs, analytics and commerce infrastructure.**

This catalogue follows the work rather than the org chart: collect signals, decide what to say, produce the asset, publish it, measure the result and feed the learning back. It lists repositories that can be inspected, self-hosted or installed by a coding agent; hosted-only SaaS, agency service lists, generic CMS templates and OSINT tooling are not treated as core marketing infrastructure.

[Category index](#category-index) · [Project details](docs/projects.md) · [Rankings](docs/rankings.md) · [Selection guide](docs/selection.md) · [Method](docs/methodology.md) · [Research log](docs/research.md) · [Contributing](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Market and audience signals] --> B[Research and positioning]
    B --> C[Copy, creative and video]
    C --> D[Scheduling and distribution]
    D --> E[Analytics, attribution and CRM]
    E --> B
    E --> F[Learn and adjust]
```

The first release covers 42 repositories: 40 from the user-provided star survey plus the two explicitly supplied GEO/SEO references. The survey found roughly 60 valid marketing-related repositories but enumerated only 40 of them, so the catalogue does not pretend to include the unnamed remainder. Descriptions are pinned to README evidence; features were not installed or run. Maintenance scores describe GitHub activity, not campaign performance or growth outcomes.

Scope boundaries:

- **Included:** marketing Skills and agent workflows, social data and monitoring, publishing and scheduling, SEO/GEO, CRM and lifecycle email, analytics and attribution, commerce and PIM, content production.
- **Adjacent:** generic SEO libraries, monitoring utilities, guides and channel indexes that support marketing work without being a marketing system.
- **Excluded for now:** duplicate mall/e-commerce forks, generic CMS and landing-page boilerplates, pure OSINT tools such as username search, hosted-only products without a verifiable repository, and affiliate/spam tooling.

License verdicts are per repository and are not legal advice. Several entries have composite or source-available terms; the project page names the exact boundary.

## Jump to a category

[Marketing Skills and agent workflows](#marketing-skills-and-agent-workflows) · [Social data, monitoring and research](#social-data-monitoring-and-research) · [Scheduling, publishing and distribution](#scheduling-publishing-and-distribution) · [SEO and generative-engine optimization](#seo-and-generative-engine-optimization) · [CRM, lifecycle and email](#crm-lifecycle-and-email) · [Analytics, attribution and conversion](#analytics-attribution-and-conversion) · [Commerce, PIM and storefronts](#commerce-pim-and-storefronts) · [Content production and marketing automation](#content-production-and-marketing-automation) · [Playbooks, channel indexes and references](#playbooks-channel-indexes-and-references)

## Current coverage

**66 projects in the first release.** Feature verification: 2026-12-26; metrics snapshot: `2026-12-26T08:04:23+00:00` (UTC).

Within each category, projects are first tiered by maintenance status, then ranked by a blend of stars (40%), 90-day default-branch commits (35%) and recency of the last commit (25%). The maintenance score does not represent marketing performance, growth impact or production readiness.

## Active core projects at a glance

Shows only core candidates with a verified open license and commits in the last 90 days; source-available, conditional-license, research and adjacent tools are excluded from this table.

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score |
| --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | An agent skill for market and sentiment research across Reddit, X, YouTube, TikTok and more, summarising the last 30 days of discussion. | 87,688 | 633 | 2026-12-21 | 98.3 |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | A marketing skill collection for Claude Code, Codex and other agents covering CRO, copywriting, SEO, analytics and growth engineering. | 68,514 | 1,341 | 2026-12-22 | 97.5 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | An open-source social scheduling and publishing platform with multi-platform accounts, team collaboration and agent/MCP access. | 44,520 | 888 | 2026-12-23 | 96.4 |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | A universal SEO skill for Claude Code: 29 sub-skills and 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO and llms.txt. | 36,916 | 449 | 2026-12-24 | 95.4 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | A CLI/MCP that lets agents read and search X, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu and more. | 123,723 | 220 | 2026-12-24 | 94.9 |
| [listmonk](https://github.com/knadh/listmonk) | A high-performance self-hosted newsletter and mailing-list manager shipped as a single binary. | 24,849 | 395 | 2026-12-25 | 93.7 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | A self-hosted Douyin/TikTok data-collection and watermark-free download API with MCP and offline speech-to-text. | 22,175 | 340 | 2026-12-25 | 92.4 |
| [Matomo](https://github.com/matomo-org/matomo) | The leading free/libre open digital analytics platform, positioned as a free-software alternative to Google Analytics, installed on your own server so you keep your data, privacy built-in, with e-commerce, goal and campaign tracking and more. | 22,125 | 392 | 2026-12-22 | 92.4 |
| [Mautic](https://github.com/mautic/mautic) | An open-source marketing automation platform for contacts, segments, email, landing pages, campaigns and attribution. | 11,283 | 4,846 | 2026-12-24 | 92.0 |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | An open-source e-commerce plugin for WordPress covering products, orders, payments, shipping and an extension ecosystem. | 10,646 | 1,887 | 2026-12-24 | 91.8 |
| [Plausible Analytics](https://github.com/plausible/analytics) | Open-source, privacy-first, cookie-free lightweight web analytics, self-hosted or as a paid cloud service. | 30,228 | 235 | 2026-12-24 | 91.2 |
| [Libredesk](https://github.com/abhinavxd/libredesk) | An open-source, self-hosted customer support desk distributed as a single binary that unifies email, live chat and WhatsApp conversations with CSAT and agent analytics. | 5,747 | 690 | 2026-12-24 | 89.5 |

## Category index

Each repository appears in one primary category only; the project details record dependencies, data sources and legal boundaries.

| Category | Count | Top projects by maintenance rank |
| --- | --- | --- |
| Marketing Skills and agent workflows | 10 | Agentic Awesome Skills, Marketing Skills, Digital Marketing Pro |
| Social data, monitoring and research | 8 | Last 30 Days, changedetection.io, Agent Reach |
| Scheduling, publishing and distribution | 8 | Postiz, AiToEarn, Postmill |
| SEO and generative-engine optimization | 16 | Claude SEO, GEOInflow, NiubiGEO |
| CRM, lifecycle and email | 9 | Twenty, listmonk, Mautic |
| Analytics, attribution and conversion | 4 | Dub Links, Matomo, Plausible Analytics |
| Commerce, PIM and storefronts | 5 | WooCommerce, Pimcore, Saleor |
| Content production and marketing automation | 5 | OpenMotion, Short Video Factory, DSH Media Desk |
| Playbooks, channel indexes and references | 1 | 1000UserGuide |

### Marketing Skills and agent workflows

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) · License caution | Installable skill library with 3,967+ skills, including a 17-skill Marketing, SEO, and Growth pack. Original code is MIT, original writing is CC BY 4.0, and third-party skills remain under their own terms. Not installed or run. | 55,104 | 1,085 | 2026-12-25 | 97.8 | MIT (code); CC BY 4.0 (original writing); third-party terms |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | A marketing skill collection for Claude Code, Codex and other agents covering CRO, copywriting, SEO, analytics and growth engineering. | 68,514 | 1,341 | 2026-12-22 | 97.5 | MIT |
| [Digital Marketing Pro](https://github.com/indranilbanerjee/digital-marketing-pro) | An open-source digital marketing operating-system skill covering strategy, SEO, AEO/GEO, paid media, content, CRM and analytics. | 1,052 | 115 | 2026-12-22 | 75.0 | AGPL-3.0 |
| [Self-media Content Workflow](https://github.com/yanhua1010/self-media-content-workflow) | A modular, tool-agnostic social content skill covering topic selection, trend research, platform-native copy, publishing and analysis. | 796 | 42 | 2026-12-20 | 67.7 | MIT |
| [E-commerce Visual Copywriting](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) | An e-commerce visual and copy SOP skill for product images, PDP and A+ pages. | 1,946 | 14 | 2026-12-22 | 65.4 | MIT |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | Agent skills for social research: outlier posts, comment mining, competitor teardowns and ad-library lookup. | 10,158 | 2 | 2026-12-11 | 59.5 | MIT |
| [AI Cross-Border Ecommerce Agent Toolkit](https://github.com/heqiangdiao-wq/AI-Cross-Border-Ecommerce-Agent-Toolkit) | Turns a cross-border ecommerce SOP into seven reusable agent workflows: market research, product strategy, listing copy, product images, short video, advertising optimisation and review analysis; each module has a SKILL.md, prompts, input/output templates, examples and deterministic scripts, usable alone or as a closed loop, with Shopee and Mercado Livre as first-class platforms. | 1,685 | 18 | 2026-10-18 | 54.0 | MIT |
| [Oil Tone](https://github.com/oil-oil/oil-tone) | A writing skill that keeps Chinese and English drafts and product copy in a specific author voice: truthful, clear and natural. | 310 | 6 | 2026-12-17 | 53.6 | MIT |
| [Publish Precheck](https://github.com/yuwen-cool/yuwen-publish-precheck) | A pre-publish compliance skill that flags risky lines for Douyin, Xiaohongshu and WeChat Channels, cites official rules and suggests fixes. | 841 | 2 | 2026-10-08 | 40.0 | MIT |
| [open-gtm](https://github.com/NabilEarly/open-gtm) | Nine open-source go-to-market skills for B2B, for agents that read AGENTS.md such as Claude Code, Codex, Cursor and Gemini CLI: finding companies with the problem today, proving it with a checkable fact, writing outreach, getting named when buyers ask AI, keeping pages indexed and attributing which channel drove signups. | 1 | 13 | 2026-12-08 | 37.7 | MIT |

### Social data, monitoring and research

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | An agent skill for market and sentiment research across Reddit, X, YouTube, TikTok and more, summarising the last 30 days of discussion. | 87,688 | 633 | 2026-12-21 | 98.3 | MIT |
| [changedetection.io](https://github.com/dgtlmoon/changedetection.io) | A website change-detection and alerting tool for competitor pages, prices and restocks, with built-in MCP. | 36,658 | 506 | 2026-12-25 | 96.3 | Apache-2.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | A CLI/MCP that lets agents read and search X, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu and more. | 123,723 | 220 | 2026-12-24 | 94.9 | MIT |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | A self-hosted Douyin/TikTok data-collection and watermark-free download API with MCP and offline speech-to-text. | 22,175 | 340 | 2026-12-25 | 92.4 | Apache-2.0 |
| [Easel](https://github.com/ZJU-REAL/Easel) | A social-media AI agent that discovers trends, creates content, publishes across platforms and learns from results. | 5,621 | 370 | 2026-12-21 | 87.0 | Apache-2.0 |
| [XHS-Downloader](https://github.com/JoeanAmier/XHS-Downloader) | A Xiaohongshu link extractor and post collector for images, videos and batch export. | 13,768 | 26 | 2026-12-12 | 73.1 | GPL-3.0 |
| [Reverse Engineer Marketing](https://github.com/dansugc/reverse-engineer-marketing) | Paste a link and reverse-engineer a company's full marketing machine: Meta/Google/LinkedIn/Apple ad libraries, organic social, SEO and AI crawlers, Reddit, founders, pixels and stack, funnel and Wayback positioning history; every claim carries E1…En evidence and unknowns are listed separately. Ships a CLI, an MCP server, a local web app and report writing through a Claude Code/Codex subscription. | 1,706 | 34 | 2026-12-11 | 67.0 | MIT |
| [trendFinder](https://github.com/ericciarla/trendFinder) | A tool for tracking trending topics on social media and the web with AI. | 4,137 | 0 | 2025-02-17 | 28.9 | MIT |

### Scheduling, publishing and distribution

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Postiz](https://github.com/gitroomhq/postiz-app) | An open-source social scheduling and publishing platform with multi-platform accounts, team collaboration and agent/MCP access. | 44,520 | 888 | 2026-12-23 | 96.4 | AGPL-3.0 |
| [AiToEarn](https://github.com/yikart/AiToEarn) | An AI content-publishing and account-matrix tool for Douyin, Kuaishou, WeChat Channels and Xiaohongshu, with MCP. | 31,161 | 79 | 2026-12-21 | 84.2 | MIT |
| [Postmill](https://github.com/postmill-ai/postmill-app) | An open-source, AI-native social media management, design and scheduling platform for agencies and multi-brand teams, with a visual publishing calendar, 45+ channels, 46 built-in media tools and bring-your-own-key AI across 31 providers. | 379 | 9,508 | 2026-12-24 | 80.2 | AGPL-3.0 |
| [TryPost](https://github.com/trypostit/trypost) | Open-source social media scheduler built for humans and AI agents: Claude, ChatGPT, Cursor or any MCP client can create, schedule and publish posts to every network through MCP or the REST API, while teams keep a composer, calendar and pre-publish approval flow; most posts, per the README, already come from agents and scripts. | 1,748 | 144 | 2026-12-25 | 78.8 | AGPL-3.0 |
| [OpenQuok](https://github.com/Ratimon/openquok-monorepo) | An agent-native Content OS for social scheduling and directory launch: draft and schedule posts with human sign-off before publish, autofill directory forms with the browser extension, and use the dashboard, CLI, MCP and public API while self-hosting. | 125 | 342 | 2026-12-21 | 73.5 | AGPL-3.0 |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | A tool for automatically uploading videos to Douyin, Xiaohongshu, WeChat Channels, TikTok, YouTube and Bilibili, with multi-account and scheduled publishing. | 17,825 | 21 | 2026-11-27 | 69.5 | MIT |
| [MultiPost Extension](https://github.com/leaperone/MultiPost-Extension) | A browser extension that publishes content to multiple social platforms in one click. | 4,019 | 6 | 2026-10-24 | 52.2 | Apache-2.0 |
| [TokPortal](https://github.com/tokportal/tokportal-mcp) | Official TokPortal MCP server. Schedule posts and track results on TikTok and Instagram accounts operated by human managers. | 2 | 30 | 2026-12-22 | 47.1 | MIT |

### SEO and generative-engine optimization

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | A universal SEO skill for Claude Code: 29 sub-skills and 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO and llms.txt. | 36,916 | 449 | 2026-12-24 | 95.4 | MIT |
| [GEOInflow](https://github.com/yaojingang/GEOInflow) | Self-hosted web and AI-crawler analytics for GEO: track visitors, AI-search citations and content performance. | 915 | 526 | 2026-12-14 | 80.6 | MIT |
| [NiubiGEO](https://github.com/Albert-Weasker/niubigeo) | A self-hosted GEO and AI-visibility research tool: enter a domain, compare how multiple models describe the brand, name competitors and cite sources, then retest, schedule hourly/daily/weekly monitoring and compare changes in Diff View; ships 20 real cases with the evidence behind them, under Apache-2.0. | 11,319 | 43 | 2026-12-25 | 78.5 | Apache-2.0 |
| [Yao GEO Skills](https://github.com/yaojingang/yao-geo-skills) | 24 GEO workflow Skill packages covering strategy diagnosis, page technique, content production, knowledge assets, measurement/attribution, research/keyword mining and GEOFlow operations; six `geo-content-production` Skills were upgraded on 2026-12-16 to what the author calls the v2.0 evidence standard: title/head metadata optimization, GEO explainer/tutorial articles, brand comparison reviews, ranking articles, deep evidence-page rewrites of old articles/PR pieces and lightweight single-file AI-friendliness editing; includes deterministic Python check/render scripts, four-format delivery (MD/HTML/DOCX/PDF), JSON-LD @graph, L1/L2/L3 named-quote hallucination gates and bilingual domestic/global content adaptation. | 966 | 12 | 2026-12-16 | 60.8 | MIT |
| [Search Console MCP](https://github.com/saurabhsharma2u/search-console-mcp) | An MCP server that unifies Google Search Console, Bing Webmaster Tools, GA4 and AdSense in one context window so an AI agent can answer questions about your traffic, rankings and revenue instead of CSV exports; v2.1.5 adds Google's official generativeAi GSC scope (AI Overviews, AI Mode, Discover AI) and GA4 AI-assistant referral traffic. | 347 | 14 | 2026-12-25 | 60.2 | MIT |
| [Self-driving SEO](https://github.com/KylonAI/self-driving-seo) | An open-source SEO loop packaged as Agent Skills, stdlib Python scripts, Automation templates and Kylon custom App source: Find (pull GSC queries/pages, filter brand terms, surface position 4–15 pages with rising impressions and log gaps in Keyword Desk) → Draft (consolidate title/meta, canonical, FAQ/Breadcrumb JSON-LD and internal links into one daily rolling draft) → You publish (a human reviews the combined diff and clicks Publish once; agents do not change robots.txt, delete live URLs or ship unverified tracking) → Watch (check HTTP 200 and tags and compare GSC clicks/impressions for 14 days with rollback alerts); includes a four-track weekly scoreboard. December 2026 adds Google Search Console scope=generativeAi reporting for AI Overviews and AI Mode clicks, impressions, CTR, site-impression share, top AI pages, AI tracks, trends and 14-day Watch, with explicit brand-indistinguishability, no-query/no-position, missing/partial-week, API rejection and failed-source handling; also a V3 live SEO & AI visibility audit entry (separate SEO health and AI readiness, five crawler probes, 12 search-grounded ChatGPT/Gemini buyer answers split into cited-with-link vs named-without-link) plus install-seo/seo-template-source: install the Self-driving SEO Kylon App, import the free audit, confirm goal/brand/competitors/publishing on one prefilled card, and Start to turn on four Automations (Monday check, Monday plan, daily drive, Monday report). | 103 | 22 | 2026-12-23 | 58.0 | MIT |
| [Hermes SEO](https://github.com/yuzushi-dev/hermes-seo) · License caution | A native Hermes SEO plugin porting Claude SEO v2.4.2: 25 workflow skills plus the `seo` router, 19 specialist role skills, 56 utility scripts and Schema.org templates, covering site audits, technical SEO, page/content work, structured data, GEO, local SEO and planning. | 132 | 69 | 2026-11-18 | 57.4 | MIT (core) + CC BY 4.0 (FLOW skill) |
| [BeatGEO](https://github.com/BeatAPI/BeatGEO) | An open-source GEO/AEO workspace from BeatAPI: track brand mentions and citations in AI answers, build question sets and rerun them for comparison. | 70 | 20 | 2026-12-24 | 56.3 | MIT |
| [Sonjoo SEO Audit](https://github.com/sajaddp/sonjoo-seo-audit) | Rust-based local SEO crawler and log analyzer with a CLI, HTTP API, and MCP server. The README states no account or crawler ban and includes AEO, GEO, and E-E-A-T checks. Local audit results do not prove actual AI citations and require human review. | 5 | 82 | 2026-12-26 | 56.1 | MIT |
| [Screaming Frog SEO Spider MCP (headless)](https://github.com/bzsasson/screaming-frog-mcp) | A headless MCP server that drives the Screaming Frog SEO Spider command line and saved crawl database so Claude and other MCP clients can run crawls, exports and analysis with the GUI closed, suited to scheduled audits and CI. | 99 | 13 | 2026-12-16 | 53.3 | MIT |
| [Agentic SEO](https://github.com/dalroot/agentic-seo) | An autonomous AI SEO and GEO engine: one command audits the site with deterministic code checks instead of LLM guesswork, covering technical SEO, Core Web Vitals, Schema.org validation, AI-search (GEO/AEO) optimization and continuous Google Search Console sync; ships on PyPI and deploys to Cloudflare Workers or DigitalOcean. | 30 | 17 | 2026-12-20 | 51.5 | MIT |
| [GSC - Bing - Yandex Dashboard](https://github.com/chainepic/gsc-bing-yandex-dashboard) | Self-hosted search-performance dashboard: connect Google Search Console, Bing Webmaster and Yandex Webmaster (any one to three), sync 28/56/90 days of clicks, impressions, positions and queries into one SQLite database, and get a cross-engine overview, site and keyword comparisons, per-site detail and a daily Markdown/JSON digest over webhook or SMTP. | 91 | 8 | 2026-10-12 | 39.0 | MIT (code) + trademarks/brand excluded |
| [Next SEO](https://github.com/garmeeh/next-seo) | A Next.js SEO plugin for meta tags, Open Graph, JSON-LD, canonical URLs and sitemap helpers. | 8,552 | 0 | 2026-07-29 | 36.2 | MIT |
| [geolook](https://github.com/aigclink/geolook) | A self-hosted end-to-end GEO implementation platform: sample 17 engines for mention rate, rank and citation share, run a four-layer site audit and gap diagnosis, generate structured tickets with acceptance criteria and risk grades, work content and deployment assets, auto-verify before/after, and produce client delivery packages; includes a Chrome sampling assistant and a China/global engine matrix. | 861 | 0 | 2026-08-10 | 28.9 | MIT |
| [GEOrank](https://github.com/yaojingang/GEORank) · License caution | An open-source GEO workbench: diagnose a website or brand's visibility in AI search, then produce structured Q&A, 30/60/90-day plans, keyword expansion, JSON-LD/llms.txt tools and a content knowledge base; includes a FastAPI + Next.js front end and admin, plus Docker Compose deployment. | 571 | 0 | 2026-08-12 | 27.6 | Apache-2.0 (code) + additional public-data rights |
| [Google Indexing Script](https://github.com/goenning/google-indexing-script) | A script that submits site URLs through the Google Indexing API in an attempt to get them indexed within 48 hours. | 7,722 | 0 | 2024-10-10 | 31.1 | MIT |

### CRM, lifecycle and email

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Twenty](https://github.com/twentyhq/twenty) · License caution | An open-source CRM positioned as a Salesforce alternative, built for AI-assisted sales pipeline management. | 62,730 | 5,455 | 2026-12-25 | 98.2 | AGPL-3.0 + commercial terms for Enterprise files + MIT packages |
| [listmonk](https://github.com/knadh/listmonk) | A high-performance self-hosted newsletter and mailing-list manager shipped as a single binary. | 24,849 | 395 | 2026-12-25 | 93.7 | AGPL-3.0 |
| [Mautic](https://github.com/mautic/mautic) | An open-source marketing automation platform for contacts, segments, email, landing pages, campaigns and attribution. | 11,283 | 4,846 | 2026-12-24 | 92.0 | GPL-3.0-or-later |
| [Libredesk](https://github.com/abhinavxd/libredesk) | An open-source, self-hosted customer support desk distributed as a single binary that unifies email, live chat and WhatsApp conversations with CSAT and agent analytics. | 5,747 | 690 | 2026-12-24 | 89.5 | AGPL-3.0 |
| [Sellbird (formerly Harvey)](https://github.com/ethanplusai/sellbird) | Open-source outreach platform that lives inside your agent and runs on your existing Claude or ChatGPT plan: it finds companies that need what you sell and the people who decide, checks their email addresses, writes each recipient a personal cold email, sends nothing until you approve by default, and keeps handling the replies on your own machine. | 12,757 | 531 | 2026-12-11 | 89.0 | AGPL-3.0 |
| [Warmbly](https://github.com/warmbly/warmbly) | Open-source agentic cold email and warmup platform: a self-hosted B2B cold outreach service covering multi-mailbox management, AI-generated email sequences, automated warmup and reply tracking; the README bills it as the largest open-source B2B cold outreach and warmup service. | 1,297 | 2,654 | 2026-12-25 | 84.7 | Apache-2.0 |
| [Jason AI GTM Harness](https://github.com/reply-team/jason-ai) | An open-source AI SDR by Reply.io that runs inside the AI agent you already use (Claude Code, Codex and more), finding prospects, planning outreach, writing and sending cold email and LinkedIn messages, and reading replies. | 336 | 330 | 2026-12-25 | 77.5 | MIT |
| [EmailKit](https://github.com/kulwantnagi/emailkit) | Self-hosted email marketing automation on Cloudflare Workers, Next.js, and Prisma, supporting Amazon SES, Resend, and Brevo, with multi-tenancy and analytics. The README states pre-send DMARC, domain, unsubscribe, and double opt-in checks. Not deployed or used to send email. | 16 | 73 | 2026-12-26 | 59.0 | MIT |
| [BillionMail](https://github.com/Billionmail/BillionMail) | A self-hosted all-in-one mail server, newsletter and email-marketing platform. | 16,578 | 0 | 2026-06-11 | 36.5 | AGPL-3.0 |

### Analytics, attribution and conversion

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Dub Links](https://github.com/dubinc/dub.link) · License caution | An open-source short-link and conversion-attribution platform with link management, click analytics and affiliate/conversion tracking. | 25,356 | 1,179 | 2026-12-26 | 95.2 | AGPL-3.0 + commercial terms for ee directories |
| [Matomo](https://github.com/matomo-org/matomo) | The leading free/libre open digital analytics platform, positioned as a free-software alternative to Google Analytics, installed on your own server so you keep your data, privacy built-in, with e-commerce, goal and campaign tracking and more. | 22,125 | 392 | 2026-12-22 | 92.4 | GPL-3.0 |
| [Plausible Analytics](https://github.com/plausible/analytics) | Open-source, privacy-first, cookie-free lightweight web analytics, self-hosted or as a paid cloud service. | 30,228 | 235 | 2026-12-24 | 91.2 | AGPL-3.0 |
| [Umami](https://github.com/umami-software/umami) | A privacy-first web and product analytics platform for traffic, campaigns, behaviour, conversions and retention. | 41,044 | 321 | 2026-12-03 | 88.7 | MIT |

### Commerce, PIM and storefronts

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | An open-source e-commerce plugin for WordPress covering products, orders, payments, shipping and an extension ecosystem. | 10,646 | 1,887 | 2026-12-24 | 91.8 | GPL-2.0 |
| [Pimcore](https://github.com/pimcore/pimcore) · License caution | An open-core PIM/MDM/CDP/DAM/DXP platform for product data and multi-channel experience management. | 3,903 | 506 | 2026-12-23 | 88.0 | POCL (Pimcore Open Core License) |
| [Saleor](https://github.com/saleor/saleor) | A high-performance, composable headless commerce API (Saleor Core). | 23,680 | 85 | 2026-12-22 | 84.0 | BSD-3-Clause |
| [BeikeShop](https://github.com/beikeshop/beikeshop) · License caution | A Laravel cross-border e-commerce platform with multiple languages and currencies, plugins and AI agent/MCP integration. | 2,011 | 30 | 2026-12-21 | 69.4 | Custom commercial restrictions |
| [Next.js Commerce](https://github.com/vercel/commerce) · Archived/historical | A Next.js storefront template that can connect to several headless commerce backends. | 14,302 | 1 | 2026-10-19 | 48.9 | MIT |

### Content production and marketing automation

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMotion](https://github.com/nexu-io/openmotion) | An open-source workbench that turns a reference video into editable motion graphics for brand kits and agent workflows. | 20,958 | 950 | 2026-12-24 | 94.0 | Apache-2.0 |
| [Short Video Factory](https://github.com/YILS-LIN/short-video-factory) | A desktop tool for one-click product-marketing and general short videos with AI batch editing and multi-platform formats. | 6,552 | 63 | 2026-12-25 | 78.7 | AGPL-3.0 |
| [DSH Media Desk](https://github.com/woniuniuniu/dsh-media-desk) | A DeepSeek Harness self-media workbench plugin: an inspiration wall turns one line into titles, a spoken script, cover, illustrations and a six-panel storyboard, with chat-based edits, drag-and-drop scheduling and analytics that become writing rules; five pages cover inspiration, content, schedule, review and style, for Xiaohongshu, Douyin, Bilibili, WeChat Official Accounts plus TikTok, Instagram, YouTube and X. | 2,007 | 92 | 2026-12-14 | 73.9 | MIT |
| [ALwrity](https://github.com/ALwrity/ALwrity) · License caution | An AI digital-marketing platform for content strategy, SEO, multimodal content generation and analytics. | 1,250 | 21 | 2026-11-30 | 60.9 | MIT (README badge only; no LICENSE file) |
| [Social Media Agent](https://github.com/langchain-ai/social-media-agent) · Archived/historical | A LangChain social-media agent that sources material, curates content and schedules posts with human-in-the-loop approval. | 3,097 | 57 | 2026-12-09 | 71.6 | MIT |

### Playbooks, channel indexes and references

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [1000UserGuide](https://github.com/naxiaoduo/1000UserGuide) · License caution | An early-user channel library for indie developers and founders, collecting 300+ domestic and international promotion channels. | 4,188 | 5 | 2026-11-19 | 55.7 | Apache-2.0 (README badge only; no LICENSE file) |

# Selection guide

Choose by the job you need to finish, not by star count.

| Job | Start with | Why |
| --- | --- | --- |
| Give a coding agent marketing judgement and repeatable checklists | Marketing Skills, Digital Marketing Pro, Self-media Content Workflow | Skills encode process and review criteria; they do not buy media or guarantee outcomes |
| Audit a site for technical SEO and AI-search visibility | Claude SEO, Hermes SEO, Next SEO, Google Indexing Script | Skills diagnose and draft; libraries implement tags; the script only submits URLs |
| Measure brand presence in AI answers | BeatGEO, GEOInflow, geolook | GEO/AEO tooling is young and has no shared metric standard; compare methods before trusting numbers |
| Research a market, creator or competitor | Last 30 Days, Agent Reach, Social Media Research Skills, trendFinder | They aggregate public signals; verify source posts and platform terms |
| Monitor competitor pages, prices or restocks | changedetection.io | Mature change detection with MCP; schedule politely and respect target-site terms |
| Publish or schedule across platforms | Postiz, social-auto-upload, AiToEarn, MultiPost Extension | Pick by platform coverage and whether you need self-hosting, MCP or a browser extension |
| Run lifecycle email and campaigns | Mautic, listmonk, BillionMail | Mautic is full marketing automation; listmonk is newsletters; BillionMail bundles the mail server |
| Attribute traffic and conversions | Dub Links, Umami, Plausible Analytics | Short links and product analytics answer different questions; privacy rules still apply |
| Stand up a CRM | Twenty | Open-source CRM with AI features; enterprise-marked files carry commercial terms |
| Launch or migrate a storefront | Saleor, Next.js Commerce, WooCommerce, BeikeShop, Pimcore | Headless API, front-end template, WordPress plugin, Laravel platform and PIM/DXP are different starting points |
| Find early users | 1000UserGuide | A channel index, not a growth guarantee; validate each channel and its current policy |
| Produce marketing video or motion assets | Short Video Factory, OpenMotion | Video generation and editing are adjacent to this catalogue; check the sibling AI video catalogue for the full pipeline |

Before adopting anything:

1. Confirm the repository is still maintained and the license covers your use; source-available and composite licenses are labeled.
2. Check the data path. Scrapers, ad libraries and social APIs are governed by platform terms, rate limits and copyright.
3. Check the delivery path. Email needs SPF/DKIM/DMARC and anti-spam compliance; commerce needs payment, tax and PCI decisions; analytics needs a privacy and consent review.
4. Treat vendor benchmarks, star counts and growth claims as claims until you reproduce them on your own accounts.

## Data and maintenance

- [Project notes and pinned-version evidence](docs/projects.md)
- [Balanced, stars, activity and recent-commit rankings](docs/rankings.md)
- [Scope, inclusion and exclusion decisions](research/README.md)
- [Ranking method](docs/methodology.md)
- [Contributing guide](CONTRIBUTING.md)

## Licenses

Original curation and scripts in this catalogue use the [MIT](LICENSE) license. Linked projects, hosted services, datasets, assets and fonts follow their own terms. Some maintenance scripts reuse the MIT implementation from the sibling AI design catalogue.

Verification records and inclusion decisions keep the wording used at verification time (Chinese), so the source and original phrasing of every judgement stay auditable; the `research/` directory and change records are not machine-translated.
