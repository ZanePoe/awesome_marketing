🌐 [English](../../README.md) · **简体中文**

# Awesome Marketing

**开放营销 Skills、社媒数据 MCP、发布工具、SEO/GEO 系统、CRM、分析与电商基础设施的策展地图。**

本合集按工作流而不是按部门组织：收集信号、决定说什么、生产素材、发布、度量结果，再把学到的东西反馈回下一轮。收录可检查、可自托管或可被 coding agent 安装的 GitHub 仓库；纯托管 SaaS、代运营服务清单、通用 CMS 模板与 OSINT 工具不作为核心营销基础设施。

[分类索引](#分类索引) · [项目详情](docs/projects.md) · [排行](docs/rankings.md) · [选型指南](docs/selection.md) · [方法](docs/methodology.md) · [研究记录](docs/research.md) · [贡献指南](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[市场与受众信号] --> B[调研与定位]
    B --> C[文案、创意与视频]
    C --> D[排期与分发]
    D --> E[分析、归因与 CRM]
    E --> B
    E --> F[学习与调整]
```

首版收录 42 个仓库：用户提供的 star 调研中的 40 个，加上明确给出的两个 GEO/SEO 参考项目。调研称有效项目约 60 个，但只枚举了 40 个；本合集不虚构未列出的其余项目。定位均固定在 README 证据上；功能未安装、未实机运行。维护分只描述 GitHub 活跃度，不代表投放效果或增长结果。

范围边界：

- **收录**：营销 Skills 与 agent 工作流、社媒数据与监控、发布与排期、SEO/GEO、CRM 与生命周期邮件、分析与归因、电商与 PIM、内容生产。
- **相邻**：通用 SEO 库、监控工具、指南与渠道索引——支撑营销工作但不是营销系统。
- **暂不收录**：重复的商城分支、通用 CMS 与落地页模板、用户名搜索等纯 OSINT 工具、无可检查仓库的纯托管产品、联盟/垃圾营销工具。

许可判断按仓库逐条给出，不构成法律意见。多个条目为复合许可或源码可见许可；项目页会写明具体边界。

## 跳到分类

[营销 Skills 与 agent 工作流](#营销-skills-与-agent-工作流) · [社媒数据、监控与调研](#社媒数据监控与调研) · [排期、发布与分发](#排期发布与分发) · [SEO 与生成式引擎优化](#seo-与生成式引擎优化) · [CRM、生命周期与邮件](#crm生命周期与邮件) · [分析、归因与转化](#分析归因与转化) · [电商、PIM 与店面](#电商pim-与店面) · [内容生产与营销自动化](#内容生产与营销自动化) · [渠道库、手册与参考索引](#渠道库手册与参考索引)

## 当前收录

**首版收录 42 个项目。** 功能核验：2026-12-07；指标快照：`2026-12-11T18:42:53+00:00`（UTC）。

每个分类内先按维护状态分层，再按 Star（40%）、90 天默认分支提交（35%）与最后提交时间（25%）综合排序。维护分不代表营销效果、增长影响或生产可用性。

## 活跃核心项目一览

只列出开放许可已核验、且近 90 天有提交的核心候选；源码可见、条件许可、研究与相邻工具不进入此表。

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 |
| --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、TikTok 等平台的市场与舆情调研 agent skill，按最近 30 天窗口汇总讨论与信号。 | 83,498 | 526 | 2026-12-11 | 99.3 |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Claude Code、Codex 等 agent 的营销技能集合，覆盖 CRO、文案、SEO、分析与增长工程。 | 65,777 | 1,324 | 2026-12-11 | 98.5 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | 开源社媒排期与发布平台，支持多平台账号、团队协作与 agent/MCP 接入。 | 43,559 | 1,002 | 2026-12-11 | 97.0 |
| [Umami](https://github.com/umami-software/umami) | 隐私优先的 Web/产品分析平台：流量、campaign、行为、转化与留存。 | 40,734 | 389 | 2026-12-03 | 93.2 |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | 面向 Claude Code 的通用 SEO Skill：29 个子技能与 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO 与 llms.txt。 | 35,466 | 451 | 2026-12-01 | 93.0 |
| [Mautic](https://github.com/mautic/mautic) | 开源营销自动化平台：联系人、分群、邮件、落地页、campaign 与归因。 | 11,210 | 1,944 | 2026-12-11 | 92.3 |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | WordPress 上的开源电商插件，支持商品、订单、支付、配送与扩展生态。 | 10,629 | 1,925 | 2026-12-11 | 92.2 |
| [Plausible Analytics](https://github.com/plausible/analytics) | 开源、隐私优先、无 Cookie 的轻量 Web 分析，可自托管或使用云版。 | 30,079 | 234 | 2026-12-11 | 91.5 |
| [listmonk](https://github.com/knadh/listmonk) | 高性能自托管 Newsletter 与邮件列表管理器，单二进制部署。 | 24,662 | 351 | 2026-12-05 | 91.5 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | 自托管抖音/TikTok 数据采集与无水印视频下载 API，支持 MCP 与离线语音转文字。 | 21,871 | 336 | 2026-12-06 | 91.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | 让 agent 读取与搜索 X、Reddit、YouTube、GitHub、B 站、小红书等站点的 CLI/MCP。 | 119,581 | 163 | 2026-11-24 | 89.3 |
| [Easel](https://github.com/ZJU-REAL/Easel) | 社媒 AI agent：发现趋势、生成内容、跨平台发布并根据效果学习。 | 5,349 | 438 | 2026-12-07 | 87.8 |

## 分类索引

每个仓库只归入一个主分类；项目详情记录依赖、数据来源与法律边界。

| 分类 | 数量 | 维护分最高的项目 |
| --- | --- | --- |
| 营销 Skills 与 agent 工作流 | 7 | Marketing Skills、Digital Marketing Pro、Self-media Content Workflow |
| 社媒数据、监控与调研 | 7 | Last 30 Days、changedetection.io、Douyin/TikTok Download API |
| 排期、发布与分发 | 4 | Postiz、AiToEarn、social-auto-upload |
| SEO 与生成式引擎优化 | 7 | Claude SEO、GEOInflow、Hermes SEO |
| CRM、生命周期与邮件 | 4 | Twenty、Mautic、listmonk |
| 分析、归因与转化 | 3 | Umami、Dub Links、Plausible Analytics |
| 电商、PIM 与店面 | 5 | WooCommerce、Pimcore、Saleor |
| 内容生产与营销自动化 | 4 | OpenMotion、Short Video Factory、Social Media Agent |
| 渠道库、手册与参考索引 | 1 | 1000UserGuide |

### 营销 Skills 与 agent 工作流

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Claude Code、Codex 等 agent 的营销技能集合，覆盖 CRO、文案、SEO、分析与增长工程。 | 65,777 | 1,324 | 2026-12-11 | 98.5 | MIT |
| [Digital Marketing Pro](https://github.com/indranilbanerjee/digital-marketing-pro) | 开源数字营销操作系统 Skill：策略、SEO、AEO/GEO、付费媒体、内容、CRM 与分析。 | 1,022 | 112 | 2026-12-02 | 73.3 | AGPL-3.0 |
| [Self-media Content Workflow](https://github.com/yanhua1010/self-media-content-workflow) | 模块化、工具无关的自媒体内容 Skill：选题、趋势调研、平台原生文案、发布与分析。 | 771 | 23 | 2026-11-09 | 58.5 | MIT |
| [E-commerce Visual Copywriting](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) | 电商主图、PDP/A+ 页面视觉与文案 SOP 的 agent skill，面向商品图与详情页产出。 | 1,742 | 13 | 2026-10-30 | 56.4 | MIT |
| [Oil Tone](https://github.com/oil-oil/oil-tone) | 让中英文成稿与产品文案保持特定作者语气（真实、清楚、自然）的写作 Skill。 | 293 | 7 | 2026-11-28 | 52.9 | MIT |
| [Publish Precheck](https://github.com/yuwen-cool/yuwen-publish-precheck) | 发布前合规审查 Skill：在抖音、小红书、视频号发布前标出踩线句、引用官方规则并给改法。 | 825 | 4 | 2026-10-08 | 44.6 | MIT |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | 社媒调研 agent skills：异常爆款、评论挖掘、竞品拆解与广告库检索。 | 9,309 | 0 | 2026-08-26 | 39.4 | MIT |

### 社媒数据、监控与调研

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、TikTok 等平台的市场与舆情调研 agent skill，按最近 30 天窗口汇总讨论与信号。 | 83,498 | 526 | 2026-12-11 | 99.3 | MIT |
| [changedetection.io](https://github.com/dgtlmoon/changedetection.io) | 网页变更检测与提醒工具，可监控竞品页面、价格与补货，内置 MCP。 | 36,337 | 459 | 2026-12-11 | 96.0 | Apache-2.0 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | 自托管抖音/TikTok 数据采集与无水印视频下载 API，支持 MCP 与离线语音转文字。 | 21,871 | 336 | 2026-12-06 | 91.0 | Apache-2.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | 让 agent 读取与搜索 X、Reddit、YouTube、GitHub、B 站、小红书等站点的 CLI/MCP。 | 119,581 | 163 | 2026-11-24 | 89.3 | MIT |
| [Easel](https://github.com/ZJU-REAL/Easel) | 社媒 AI agent：发现趋势、生成内容、跨平台发布并根据效果学习。 | 5,349 | 438 | 2026-12-07 | 87.8 | Apache-2.0 |
| [XHS-Downloader](https://github.com/JoeanAmier/XHS-Downloader) | 小红书链接提取与作品采集工具，支持图文/视频与批量导出。 | 13,601 | 28 | 2026-12-09 | 76.3 | GPL-3.0 |
| [trendFinder](https://github.com/ericciarla/trendFinder) | 用 AI 跟踪社交媒体与 Web 热点话题的工具。 | 4,137 | 0 | 2025-02-17 | 28.9 | MIT |

### 排期、发布与分发

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Postiz](https://github.com/gitroomhq/postiz-app) | 开源社媒排期与发布平台，支持多平台账号、团队协作与 agent/MCP 接入。 | 43,559 | 1,002 | 2026-12-11 | 97.0 | AGPL-3.0 |
| [AiToEarn](https://github.com/yikart/AiToEarn) | 面向抖音、快手、视频号、小红书的 AI 内容发布与矩阵运营工具，提供 MCP。 | 29,242 | 73 | 2026-12-11 | 84.9 | MIT |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | 自动上传视频到抖音、小红书、视频号、TikTok、YouTube 与 B 站的工具，支持多账号与定时发布。 | 17,459 | 21 | 2026-11-27 | 72.6 | MIT |
| [MultiPost Extension](https://github.com/leaperone/MultiPost-Extension) | 浏览器扩展，一键把内容发布到多个社媒平台。 | 3,983 | 7 | 2026-10-24 | 55.1 | Apache-2.0 |

### SEO 与生成式引擎优化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | 面向 Claude Code 的通用 SEO Skill：29 个子技能与 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO 与 llms.txt。 | 35,466 | 451 | 2026-12-01 | 93.0 | MIT |
| [GEOInflow](https://github.com/yaojingang/GEOInflow) | 自托管的 Web 与 AI 爬虫分析，用于 GEO：跟踪访客、AI 搜索引用与内容表现。 | 901 | 522 | 2026-12-10 | 83.3 | MIT |
| [Hermes SEO](https://github.com/yuzushi-dev/hermes-seo) | Hermes 的 SEO 插件：移植 Claude SEO v2.4.2 的 25 个工作流技能、19 个角色技能与 56 个工具脚本。 | 131 | 99 | 2026-10-22 | 57.2 | MIT |
| [BeatGEO](https://github.com/BeatAPI/BeatGEO) | BeatAPI 开源的 GEO/AEO 工作台：跟踪品牌在 AI 答案中的提及与引用，生成问题集并复测。 | 68 | 19 | 2026-11-30 | 53.6 | MIT |
| [Next SEO](https://github.com/garmeeh/next-seo) | Next.js 的 SEO 管理插件：meta、Open Graph、JSON-LD、canonical 与 sitemap 辅助。 | 8,549 | 0 | 2026-07-29 | 37.0 | MIT |
| [geolook](https://github.com/aigclink/geolook) | 端到端 GEO 开源实现：现状分析、诊断、策略、任务、执行与验证。 | 851 | 0 | 2026-08-10 | 29.8 | MIT |
| [Google Indexing Script](https://github.com/goenning/google-indexing-script) | 通过 Google Indexing API 批量提交站点 URL、争取 48 小时内收录的脚本。 | 7,723 | 0 | 2024-10-10 | 31.1 | MIT |

### CRM、生命周期与邮件

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Twenty](https://github.com/twentyhq/twenty) · 许可需注意 | 开源 CRM（Salesforce 替代），面向 AI 与销售管道管理。 | 62,152 | 5,098 | 2026-12-11 | 98.3 | AGPL-3.0 + 企业文件商业许可 + 部分 MIT |
| [Mautic](https://github.com/mautic/mautic) | 开源营销自动化平台：联系人、分群、邮件、落地页、campaign 与归因。 | 11,210 | 1,944 | 2026-12-11 | 92.3 | GPL-3.0-or-later |
| [listmonk](https://github.com/knadh/listmonk) | 高性能自托管 Newsletter 与邮件列表管理器，单二进制部署。 | 24,662 | 351 | 2026-12-05 | 91.5 | AGPL-3.0 |
| [BillionMail](https://github.com/Billionmail/BillionMail) | 自托管邮件服务器 + Newsletter + 邮件营销一体化平台。 | 16,539 | 0 | 2026-06-11 | 37.0 | AGPL-3.0 |

### 分析、归因与转化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Umami](https://github.com/umami-software/umami) | 隐私优先的 Web/产品分析平台：流量、campaign、行为、转化与留存。 | 40,734 | 389 | 2026-12-03 | 93.2 | MIT |
| [Dub Links](https://github.com/dubinc/dub.link) · 许可需注意 | 开源短链与转化归因平台，支持链接管理、点击分析与联盟/转化追踪。 | 25,280 | 1,435 | 2026-12-03 | 93.1 | AGPL-3.0 + ee 目录商业许可 |
| [Plausible Analytics](https://github.com/plausible/analytics) | 开源、隐私优先、无 Cookie 的轻量 Web 分析，可自托管或使用云版。 | 30,079 | 234 | 2026-12-11 | 91.5 | AGPL-3.0 |

### 电商、PIM 与店面

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | WordPress 上的开源电商插件，支持商品、订单、支付、配送与扩展生态。 | 10,629 | 1,925 | 2026-12-11 | 92.2 | GPL-2.0 |
| [Pimcore](https://github.com/pimcore/pimcore) · 许可需注意 | 开放核心的 PIM/MDM/CDP/DAM/DXP 平台，统一管理产品数据与多渠道体验。 | 3,896 | 494 | 2026-12-11 | 88.6 | POCL（Pimcore Open Core License） |
| [Saleor](https://github.com/saleor/saleor) | 高性能、可组合的 headless commerce API（Saleor Core）。 | 23,654 | 84 | 2026-12-11 | 85.0 | BSD-3-Clause |
| [BeikeShop](https://github.com/beikeshop/beikeshop) · 许可需注意 | Laravel 跨境电商平台，含多语言/多币种、插件与 AI agent/MCP 集成。 | 2,004 | 26 | 2026-12-01 | 67.2 | 自定义商业限制 |
| [Next.js Commerce](https://github.com/vercel/commerce) · 已归档/历史 | 基于 Next.js 的电商前端模板，可对接多家 headless commerce 后端。 | 14,303 | 1 | 2026-10-19 | 51.0 | MIT |

### 内容生产与营销自动化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 把参考视频转成可编辑动态图形的开源工作台，面向品牌套件与 agent 工作流。 | 19,632 | 944 | 2026-12-11 | 94.2 | Apache-2.0 |
| [Short Video Factory](https://github.com/YILS-LIN/short-video-factory) | 一键生成产品营销与泛内容短视频的桌面工具，支持 AI 批量剪辑与多平台适配。 | 6,451 | 49 | 2026-12-11 | 77.5 | AGPL-3.0 |
| [Social Media Agent](https://github.com/langchain-ai/social-media-agent) | LangChain 的社媒 agent：采集素材、策划内容、人工审核后排期发布。 | 3,090 | 67 | 2026-12-09 | 76.1 | MIT |
| [ALwrity](https://github.com/ALwrity/ALwrity) · 许可需注意 | AI 数字营销平台：内容策略、SEO、多模态内容生成与分析。 | 1,239 | 21 | 2026-11-30 | 64.1 | MIT（仅 README 徽章，无 LICENSE 文件） |

### 渠道库、手册与参考索引

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [1000UserGuide](https://github.com/naxiaoduo/1000UserGuide) · 许可需注意 | 面向独立开发者与创业者的早期用户渠道库，整理 300+ 国内外推广渠道。 | 4,174 | 5 | 2026-11-19 | 58.6 | Apache-2.0（仅 README 徽章，无 LICENSE 文件） |

# 选型指南

按要完成的工作选，不要按 Star 选。

| 要做的事 | 先看 | 原因 |
| --- | --- | --- |
| 给 coding agent 营销判断与可复用检查清单 | Marketing Skills、Digital Marketing Pro、Self-media Content Workflow | Skills 编码流程与评审标准；不负责买量，也不保证结果 |
| 审查站点技术 SEO 与 AI 搜索可见性 | Claude SEO、Hermes SEO、Next SEO、Google Indexing Script | Skill 做诊断与草稿，库负责标签实现，脚本只提交 URL |
| 度量品牌在 AI 答案中的出现 | BeatGEO、GEOInflow、geolook | GEO/AEO 仍年轻且无统一指标；先比较方法再信数字 |
| 调研市场、创作者或竞品 | Last 30 Days、Agent Reach、Social Media Research Skills、trendFinder | 聚合公开信号；需核对原始帖与平台条款 |
| 监控竞品页面、价格或补货 | changedetection.io | 成熟的变更检测与 MCP；抓取频率要克制并遵守目标站点条款 |
| 跨平台发布或排期 | Postiz、social-auto-upload、AiToEarn、MultiPost Extension | 按平台覆盖、自托管/MCP/浏览器扩展需求选择 |
| 生命周期邮件与 campaign | Mautic、listmonk、BillionMail | Mautic 是完整营销自动化；listmonk 做 Newsletter；BillionMail 连邮件服务器一起给 |
| 归因流量与转化 | Dub Links、Umami、Plausible Analytics | 短链与产品分析回答不同问题；隐私规则仍适用 |
| 搭 CRM | Twenty | 开源 CRM + AI 功能；标记 Enterprise 的文件另有商业条款 |
| 上线或迁移店面 | Saleor、Next.js Commerce、WooCommerce、BeikeShop、Pimcore | Headless API、前端模板、WordPress 插件、Laravel 平台与 PIM/DXP 是不同起点 |
| 找早期用户 | 1000UserGuide | 渠道索引，不是增长保证；逐条核对渠道现状与政策 |
| 生产营销视频或动态素材 | Short Video Factory、OpenMotion | 视频生成与剪辑属于相邻能力；完整链路见姊妹 AI 视频合集 |

采用前：

1. 确认仓库仍在维护，许可覆盖你的用法；源码可见与复合许可已单独标注。
2. 检查数据路径。抓取、广告库与社媒 API 受平台条款、速率限制与著作权约束。
3. 检查交付路径。邮件要配 SPF/DKIM/DMARC 与反垃圾合规；电商要决定支付、税务与 PCI；分析要做隐私与同意审查。
4. 厂商 benchmark、Star 与增长数字都只是声明，除非你在自己的账号上复现。

## 数据与维护

- [项目说明与固定版本证据](docs/projects.md)
- [综合、Star、活跃度与最近提交排行](docs/rankings.md)
- [范围与收录/排除判断](../../research/README.md)
- [排序方法](docs/methodology.md)
- [贡献指南](CONTRIBUTING.md)

## 许可

本合集的策展与脚本使用 [MIT](../../LICENSE) 许可。被收录项目、托管服务、数据集、素材与字体遵循各自条款。部分维护脚本复用姊妹 AI 设计合集的 MIT 实现。

本合集的核验记录与收录判断保留核验当时的中文原文，便于审计每条结论的来源与措辞；`research/` 与变更记录不做机器翻译。
