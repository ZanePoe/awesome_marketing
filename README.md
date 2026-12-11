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

**42 projects in the first release.** Feature verification: 2026-12-07; metrics snapshot: `2026-12-11T18:42:53+00:00` (UTC).

Within each category, projects are first tiered by maintenance status, then ranked by a blend of stars (40%), 90-day default-branch commits (35%) and recency of the last commit (25%). The maintenance score does not represent marketing performance, growth impact or production readiness.

## Active core projects at a glance

Shows only core candidates with a verified open license and commits in the last 90 days; source-available, conditional-license, research and adjacent tools are excluded from this table.

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score |
| --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | An agent skill for market and sentiment research across Reddit, X, YouTube, TikTok and more, summarising the last 30 days of discussion. | 83,498 | 526 | 2026-12-11 | 99.3 |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | A marketing skill collection for Claude Code, Codex and other agents covering CRO, copywriting, SEO, analytics and growth engineering. | 65,777 | 1,324 | 2026-12-11 | 98.5 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | An open-source social scheduling and publishing platform with multi-platform accounts, team collaboration and agent/MCP access. | 43,559 | 1,002 | 2026-12-11 | 97.0 |
| [Umami](https://github.com/umami-software/umami) | A privacy-first web and product analytics platform for traffic, campaigns, behaviour, conversions and retention. | 40,734 | 389 | 2026-12-03 | 93.2 |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | A universal SEO skill for Claude Code: 29 sub-skills and 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO and llms.txt. | 35,466 | 451 | 2026-12-01 | 93.0 |
| [Mautic](https://github.com/mautic/mautic) | An open-source marketing automation platform for contacts, segments, email, landing pages, campaigns and attribution. | 11,210 | 1,944 | 2026-12-11 | 92.3 |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | An open-source e-commerce plugin for WordPress covering products, orders, payments, shipping and an extension ecosystem. | 10,629 | 1,925 | 2026-12-11 | 92.2 |
| [Plausible Analytics](https://github.com/plausible/analytics) | Open-source, privacy-first, cookie-free lightweight web analytics, self-hosted or as a paid cloud service. | 30,079 | 234 | 2026-12-11 | 91.5 |
| [listmonk](https://github.com/knadh/listmonk) | A high-performance self-hosted newsletter and mailing-list manager shipped as a single binary. | 24,662 | 351 | 2026-12-05 | 91.5 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | A self-hosted Douyin/TikTok data-collection and watermark-free download API with MCP and offline speech-to-text. | 21,871 | 336 | 2026-12-06 | 91.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | A CLI/MCP that lets agents read and search X, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu and more. | 119,581 | 163 | 2026-11-24 | 89.3 |
| [Easel](https://github.com/ZJU-REAL/Easel) | A social-media AI agent that discovers trends, creates content, publishes across platforms and learns from results. | 5,349 | 438 | 2026-12-07 | 87.8 |

## Category index

Each repository appears in one primary category only; the project details record dependencies, data sources and legal boundaries.

| Category | Count | Top projects by maintenance rank |
| --- | --- | --- |
| Marketing Skills and agent workflows | 7 | Marketing Skills, Digital Marketing Pro, Self-media Content Workflow |
| Social data, monitoring and research | 7 | Last 30 Days, changedetection.io, Douyin/TikTok Download API |
| Scheduling, publishing and distribution | 4 | Postiz, AiToEarn, social-auto-upload |
| SEO and generative-engine optimization | 7 | Claude SEO, GEOInflow, Hermes SEO |
| CRM, lifecycle and email | 4 | Twenty, Mautic, listmonk |
| Analytics, attribution and conversion | 3 | Umami, Dub Links, Plausible Analytics |
| Commerce, PIM and storefronts | 5 | WooCommerce, Pimcore, Saleor |
| Content production and marketing automation | 4 | OpenMotion, Short Video Factory, Social Media Agent |
| Playbooks, channel indexes and references | 1 | 1000UserGuide |

### Marketing Skills and agent workflows

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | A marketing skill collection for Claude Code, Codex and other agents covering CRO, copywriting, SEO, analytics and growth engineering. | 65,777 | 1,324 | 2026-12-11 | 98.5 | MIT |
| [Digital Marketing Pro](https://github.com/indranilbanerjee/digital-marketing-pro) | An open-source digital marketing operating-system skill covering strategy, SEO, AEO/GEO, paid media, content, CRM and analytics. | 1,022 | 112 | 2026-12-02 | 73.3 | AGPL-3.0 |
| [Self-media Content Workflow](https://github.com/yanhua1010/self-media-content-workflow) | A modular, tool-agnostic social content skill covering topic selection, trend research, platform-native copy, publishing and analysis. | 771 | 23 | 2026-11-09 | 58.5 | MIT |
| [E-commerce Visual Copywriting](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) | An e-commerce visual and copy SOP skill for product images, PDP and A+ pages. | 1,742 | 13 | 2026-10-30 | 56.4 | MIT |
| [Oil Tone](https://github.com/oil-oil/oil-tone) | A writing skill that keeps Chinese and English drafts and product copy in a specific author voice: truthful, clear and natural. | 293 | 7 | 2026-11-28 | 52.9 | MIT |
| [Publish Precheck](https://github.com/yuwen-cool/yuwen-publish-precheck) | A pre-publish compliance skill that flags risky lines for Douyin, Xiaohongshu and WeChat Channels, cites official rules and suggests fixes. | 825 | 4 | 2026-10-08 | 44.6 | MIT |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | Agent skills for social research: outlier posts, comment mining, competitor teardowns and ad-library lookup. | 9,309 | 0 | 2026-08-26 | 39.4 | MIT |

### Social data, monitoring and research

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | An agent skill for market and sentiment research across Reddit, X, YouTube, TikTok and more, summarising the last 30 days of discussion. | 83,498 | 526 | 2026-12-11 | 99.3 | MIT |
| [changedetection.io](https://github.com/dgtlmoon/changedetection.io) | A website change-detection and alerting tool for competitor pages, prices and restocks, with built-in MCP. | 36,337 | 459 | 2026-12-11 | 96.0 | Apache-2.0 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | A self-hosted Douyin/TikTok data-collection and watermark-free download API with MCP and offline speech-to-text. | 21,871 | 336 | 2026-12-06 | 91.0 | Apache-2.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | A CLI/MCP that lets agents read and search X, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu and more. | 119,581 | 163 | 2026-11-24 | 89.3 | MIT |
| [Easel](https://github.com/ZJU-REAL/Easel) | A social-media AI agent that discovers trends, creates content, publishes across platforms and learns from results. | 5,349 | 438 | 2026-12-07 | 87.8 | Apache-2.0 |
| [XHS-Downloader](https://github.com/JoeanAmier/XHS-Downloader) | A Xiaohongshu link extractor and post collector for images, videos and batch export. | 13,601 | 28 | 2026-12-09 | 76.3 | GPL-3.0 |
| [trendFinder](https://github.com/ericciarla/trendFinder) | A tool for tracking trending topics on social media and the web with AI. | 4,137 | 0 | 2025-02-17 | 28.9 | MIT |

### Scheduling, publishing and distribution

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Postiz](https://github.com/gitroomhq/postiz-app) | An open-source social scheduling and publishing platform with multi-platform accounts, team collaboration and agent/MCP access. | 43,559 | 1,002 | 2026-12-11 | 97.0 | AGPL-3.0 |
| [AiToEarn](https://github.com/yikart/AiToEarn) | An AI content-publishing and account-matrix tool for Douyin, Kuaishou, WeChat Channels and Xiaohongshu, with MCP. | 29,242 | 73 | 2026-12-11 | 84.9 | MIT |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | A tool for automatically uploading videos to Douyin, Xiaohongshu, WeChat Channels, TikTok, YouTube and Bilibili, with multi-account and scheduled publishing. | 17,459 | 21 | 2026-11-27 | 72.6 | MIT |
| [MultiPost Extension](https://github.com/leaperone/MultiPost-Extension) | A browser extension that publishes content to multiple social platforms in one click. | 3,983 | 7 | 2026-10-24 | 55.1 | Apache-2.0 |

### SEO and generative-engine optimization

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | A universal SEO skill for Claude Code: 29 sub-skills and 20 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO and llms.txt. | 35,466 | 451 | 2026-12-01 | 93.0 | MIT |
| [GEOInflow](https://github.com/yaojingang/GEOInflow) | Self-hosted web and AI-crawler analytics for GEO: track visitors, AI-search citations and content performance. | 901 | 522 | 2026-12-10 | 83.3 | MIT |
| [Hermes SEO](https://github.com/yuzushi-dev/hermes-seo) | An SEO plugin for Hermes porting Claude SEO v2.4.2: 25 workflow skills, 19 specialist role skills and 56 utility scripts. | 131 | 99 | 2026-10-22 | 57.2 | MIT |
| [BeatGEO](https://github.com/BeatAPI/BeatGEO) | An open-source GEO/AEO workspace from BeatAPI: track brand mentions and citations in AI answers, build question sets and rerun them for comparison. | 68 | 19 | 2026-11-30 | 53.6 | MIT |
| [Next SEO](https://github.com/garmeeh/next-seo) | A Next.js SEO plugin for meta tags, Open Graph, JSON-LD, canonical URLs and sitemap helpers. | 8,549 | 0 | 2026-07-29 | 37.0 | MIT |
| [geolook](https://github.com/aigclink/geolook) | An end-to-end open-source GEO implementation: status analysis, diagnosis, strategy, tickets, execution and verification. | 851 | 0 | 2026-08-10 | 29.8 | MIT |
| [Google Indexing Script](https://github.com/goenning/google-indexing-script) | A script that submits site URLs through the Google Indexing API in an attempt to get them indexed within 48 hours. | 7,723 | 0 | 2024-10-10 | 31.1 | MIT |

### CRM, lifecycle and email

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Twenty](https://github.com/twentyhq/twenty) · License caution | An open-source CRM positioned as a Salesforce alternative, built for AI-assisted sales pipeline management. | 62,152 | 5,098 | 2026-12-11 | 98.3 | AGPL-3.0 + commercial terms for Enterprise files + MIT packages |
| [Mautic](https://github.com/mautic/mautic) | An open-source marketing automation platform for contacts, segments, email, landing pages, campaigns and attribution. | 11,210 | 1,944 | 2026-12-11 | 92.3 | GPL-3.0-or-later |
| [listmonk](https://github.com/knadh/listmonk) | A high-performance self-hosted newsletter and mailing-list manager shipped as a single binary. | 24,662 | 351 | 2026-12-05 | 91.5 | AGPL-3.0 |
| [BillionMail](https://github.com/Billionmail/BillionMail) | A self-hosted all-in-one mail server, newsletter and email-marketing platform. | 16,539 | 0 | 2026-06-11 | 37.0 | AGPL-3.0 |

### Analytics, attribution and conversion

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [Umami](https://github.com/umami-software/umami) | A privacy-first web and product analytics platform for traffic, campaigns, behaviour, conversions and retention. | 40,734 | 389 | 2026-12-03 | 93.2 | MIT |
| [Dub Links](https://github.com/dubinc/dub.link) · License caution | An open-source short-link and conversion-attribution platform with link management, click analytics and affiliate/conversion tracking. | 25,280 | 1,435 | 2026-12-03 | 93.1 | AGPL-3.0 + commercial terms for ee directories |
| [Plausible Analytics](https://github.com/plausible/analytics) | Open-source, privacy-first, cookie-free lightweight web analytics, self-hosted or as a paid cloud service. | 30,079 | 234 | 2026-12-11 | 91.5 | AGPL-3.0 |

### Commerce, PIM and storefronts

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | An open-source e-commerce plugin for WordPress covering products, orders, payments, shipping and an extension ecosystem. | 10,629 | 1,925 | 2026-12-11 | 92.2 | GPL-2.0 |
| [Pimcore](https://github.com/pimcore/pimcore) · License caution | An open-core PIM/MDM/CDP/DAM/DXP platform for product data and multi-channel experience management. | 3,896 | 494 | 2026-12-11 | 88.6 | POCL (Pimcore Open Core License) |
| [Saleor](https://github.com/saleor/saleor) | A high-performance, composable headless commerce API (Saleor Core). | 23,654 | 84 | 2026-12-11 | 85.0 | BSD-3-Clause |
| [BeikeShop](https://github.com/beikeshop/beikeshop) · License caution | A Laravel cross-border e-commerce platform with multiple languages and currencies, plugins and AI agent/MCP integration. | 2,004 | 26 | 2026-12-01 | 67.2 | Custom commercial restrictions |
| [Next.js Commerce](https://github.com/vercel/commerce) · Archived/historical | A Next.js storefront template that can connect to several headless commerce backends. | 14,303 | 1 | 2026-10-19 | 51.0 | MIT |

### Content production and marketing automation

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMotion](https://github.com/nexu-io/openmotion) | An open-source workbench that turns a reference video into editable motion graphics for brand kits and agent workflows. | 19,632 | 944 | 2026-12-11 | 94.2 | Apache-2.0 |
| [Short Video Factory](https://github.com/YILS-LIN/short-video-factory) | A desktop tool for one-click product-marketing and general short videos with AI batch editing and multi-platform formats. | 6,451 | 49 | 2026-12-11 | 77.5 | AGPL-3.0 |
| [Social Media Agent](https://github.com/langchain-ai/social-media-agent) | A LangChain social-media agent that sources material, curates content and schedules posts with human-in-the-loop approval. | 3,090 | 67 | 2026-12-09 | 76.1 | MIT |
| [ALwrity](https://github.com/ALwrity/ALwrity) · License caution | An AI digital-marketing platform for content strategy, SEO, multimodal content generation and analytics. | 1,239 | 21 | 2026-11-30 | 64.1 | MIT (README badge only; no LICENSE file) |

### Playbooks, channel indexes and references

| Project | Positioning | Stars | 90-day commits | Last commit (UTC) | Maintenance score | License |
| --- | --- | --- | --- | --- | --- | --- |
| [1000UserGuide](https://github.com/naxiaoduo/1000UserGuide) · License caution | An early-user channel library for indie developers and founders, collecting 300+ domestic and international promotion channels. | 4,174 | 5 | 2026-11-19 | 58.6 | Apache-2.0 (README badge only; no LICENSE file) |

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
