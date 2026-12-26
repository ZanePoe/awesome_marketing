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

**首版收录 66 个项目。** 功能核验：2026-12-26；指标快照：`2026-12-26T08:04:23+00:00`（UTC）。

每个分类内先按维护状态分层，再按 Star（40%）、90 天默认分支提交（35%）与最后提交时间（25%）综合排序。维护分不代表营销效果、增长影响或生产可用性。

## 活跃核心项目一览

只列出开放许可已核验、且近 90 天有提交的核心候选；源码可见、条件许可、研究与相邻工具不进入此表。

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 |
| --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、TikTok 等平台的市场与舆情调研 agent skill，按最近 30 天窗口汇总讨论与信号。 | 87,688 | 633 | 2026-12-21 | 98.3 |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Claude Code、Codex 等 agent 的营销技能集合，覆盖 CRO、文案、SEO、分析与增长工程。 | 68,514 | 1,341 | 2026-12-22 | 97.5 |
| [Postiz](https://github.com/gitroomhq/postiz-app) | 开源社媒排期与发布平台，支持多平台账号、团队协作与 agent/MCP 接入。 | 44,520 | 888 | 2026-12-23 | 96.4 |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | 面向 Claude Code 的通用 SEO Skill：29 个子技能与 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO 与 llms.txt。 | 36,916 | 449 | 2026-12-24 | 95.4 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | 让 agent 读取与搜索 X、Reddit、YouTube、GitHub、B 站、小红书等站点的 CLI/MCP。 | 123,723 | 220 | 2026-12-24 | 94.9 |
| [listmonk](https://github.com/knadh/listmonk) | 高性能自托管 Newsletter 与邮件列表管理器，单二进制部署。 | 24,849 | 395 | 2026-12-25 | 93.7 |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | 自托管抖音/TikTok 数据采集与无水印视频下载 API，支持 MCP 与离线语音转文字。 | 22,175 | 340 | 2026-12-25 | 92.4 |
| [Matomo](https://github.com/matomo-org/matomo) | 领先的自由开源数字分析平台，定位为 Google Analytics 的自由软件替代，装在自有服务器上、数据自持，内置隐私友好且支持电商/目标/活动跟踪等能力。 | 22,125 | 392 | 2026-12-22 | 92.4 |
| [Mautic](https://github.com/mautic/mautic) | 开源营销自动化平台：联系人、分群、邮件、落地页、campaign 与归因。 | 11,283 | 4,846 | 2026-12-24 | 92.0 |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | WordPress 上的开源电商插件，支持商品、订单、支付、配送与扩展生态。 | 10,646 | 1,887 | 2026-12-24 | 91.8 |
| [Plausible Analytics](https://github.com/plausible/analytics) | 开源、隐私优先、无 Cookie 的轻量 Web 分析，可自托管或使用云版。 | 30,228 | 235 | 2026-12-24 | 91.2 |
| [Libredesk](https://github.com/abhinavxd/libredesk) | 开源、自托管的客服支持台，用单个二进制分发，统一处理邮件、实时聊天与 WhatsApp 会话，并带 CSAT 与坐席分析。 | 5,747 | 690 | 2026-12-24 | 89.5 |

## 分类索引

每个仓库只归入一个主分类；项目详情记录依赖、数据来源与法律边界。

| 分类 | 数量 | 维护分最高的项目 |
| --- | --- | --- |
| 营销 Skills 与 agent 工作流 | 10 | Agentic Awesome Skills、Marketing Skills、Digital Marketing Pro |
| 社媒数据、监控与调研 | 8 | Last 30 Days、changedetection.io、Agent Reach |
| 排期、发布与分发 | 8 | Postiz、AiToEarn、Postmill |
| SEO 与生成式引擎优化 | 16 | Claude SEO、GEOInflow、NiubiGEO |
| CRM、生命周期与邮件 | 9 | Twenty、listmonk、Mautic |
| 分析、归因与转化 | 4 | Dub Links、Matomo、Plausible Analytics |
| 电商、PIM 与店面 | 5 | WooCommerce、Pimcore、Saleor |
| 内容生产与营销自动化 | 5 | OpenMotion、Short Video Factory、DSH Media Desk |
| 渠道库、手册与参考索引 | 1 | 1000UserGuide |

### 营销 Skills 与 agent 工作流

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) · 许可需注意 | 可安装技能库，含 3,967+ 技能；包含 Marketing、SEO 与 Growth 技能包（17 个）。仓库 README 声明原代码 MIT、原写作 CC BY 4.0、第三方技能受各自条款约束。未实际安装或运行该库中的技能。 | 55,104 | 1,085 | 2026-12-25 | 97.8 | MIT (code); CC BY 4.0 (original writing); third-party terms |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Claude Code、Codex 等 agent 的营销技能集合，覆盖 CRO、文案、SEO、分析与增长工程。 | 68,514 | 1,341 | 2026-12-22 | 97.5 | MIT |
| [Digital Marketing Pro](https://github.com/indranilbanerjee/digital-marketing-pro) | 开源数字营销操作系统 Skill：策略、SEO、AEO/GEO、付费媒体、内容、CRM 与分析。 | 1,052 | 115 | 2026-12-22 | 75.0 | AGPL-3.0 |
| [Self-media Content Workflow](https://github.com/yanhua1010/self-media-content-workflow) | 模块化、工具无关的自媒体内容 Skill：选题、趋势调研、平台原生文案、发布与分析。 | 796 | 42 | 2026-12-20 | 67.7 | MIT |
| [E-commerce Visual Copywriting](https://github.com/feichanggege/ecommerce-visual-copywriting-skill) | 电商主图、PDP/A+ 页面视觉与文案 SOP 的 agent skill，面向商品图与详情页产出。 | 1,946 | 14 | 2026-12-22 | 65.4 | MIT |
| [Social Media Research Skills](https://github.com/ScrapeCreators/social-media-research-skills) | 社媒调研 agent skills：异常爆款、评论挖掘、竞品拆解与广告库检索。 | 10,158 | 2 | 2026-12-11 | 59.5 | MIT |
| [AI Cross-Border Ecommerce Agent Toolkit](https://github.com/heqiangdiao-wq/AI-Cross-Border-Ecommerce-Agent-Toolkit) | 把跨境电商运营 SOP 拆成 7 个可复用 Agent 工作流：市场分析、产品策略、Listing 内容、主图、短视频、广告优化、评论分析；每个模块含 SKILL.md、Prompt、输入/输出模板、示例与确定性脚本，可单独调用或按闭环顺序跑，覆盖 Shopee、Mercado Livre 等平台。 | 1,685 | 18 | 2026-10-18 | 54.0 | MIT |
| [Oil Tone](https://github.com/oil-oil/oil-tone) | 让中英文成稿与产品文案保持特定作者语气（真实、清楚、自然）的写作 Skill。 | 310 | 6 | 2026-12-17 | 53.6 | MIT |
| [Publish Precheck](https://github.com/yuwen-cool/yuwen-publish-precheck) | 发布前合规审查 Skill：在抖音、小红书、视频号发布前标出踩线句、引用官方规则并给改法。 | 841 | 2 | 2026-10-08 | 40.0 | MIT |
| [open-gtm](https://github.com/NabilEarly/open-gtm) | 九个面向 B2B 的开源 GTM 技能，供 Claude Code、Codex、Cursor、Gemini CLI 等读取 AGENTS.md 的代理使用：找有问题的公司、用可验证事实佐证、写触达、在 AI 问答中被点名、保页面收录并归因渠道。 | 1 | 13 | 2026-12-08 | 37.7 | MIT |

### 社媒数据、监控与调研

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、TikTok 等平台的市场与舆情调研 agent skill，按最近 30 天窗口汇总讨论与信号。 | 87,688 | 633 | 2026-12-21 | 98.3 | MIT |
| [changedetection.io](https://github.com/dgtlmoon/changedetection.io) | 网页变更检测与提醒工具，可监控竞品页面、价格与补货，内置 MCP。 | 36,658 | 506 | 2026-12-25 | 96.3 | Apache-2.0 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | 让 agent 读取与搜索 X、Reddit、YouTube、GitHub、B 站、小红书等站点的 CLI/MCP。 | 123,723 | 220 | 2026-12-24 | 94.9 | MIT |
| [Douyin/TikTok Download API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API) | 自托管抖音/TikTok 数据采集与无水印视频下载 API，支持 MCP 与离线语音转文字。 | 22,175 | 340 | 2026-12-25 | 92.4 | Apache-2.0 |
| [Easel](https://github.com/ZJU-REAL/Easel) | 社媒 AI agent：发现趋势、生成内容、跨平台发布并根据效果学习。 | 5,621 | 370 | 2026-12-21 | 87.0 | Apache-2.0 |
| [XHS-Downloader](https://github.com/JoeanAmier/XHS-Downloader) | 小红书链接提取与作品采集工具，支持图文/视频与批量导出。 | 13,768 | 26 | 2026-12-12 | 73.1 | GPL-3.0 |
| [Reverse Engineer Marketing](https://github.com/dansugc/reverse-engineer-marketing) | 贴一个链接，反向拆解目标公司的整套营销：Meta/Google/LinkedIn/Apple 广告库、自然社媒、SEO 与 AI 爬虫、Reddit、创始人、像素与技术栈、漏斗与 Wayback 定位历史；每条结论带 E1…En 证据，未知项单独列出。提供 CLI、MCP server、本地 Web app，并可用 Claude Code/Codex 订阅写报告。 | 1,706 | 34 | 2026-12-11 | 67.0 | MIT |
| [trendFinder](https://github.com/ericciarla/trendFinder) | 用 AI 跟踪社交媒体与 Web 热点话题的工具。 | 4,137 | 0 | 2025-02-17 | 28.9 | MIT |

### 排期、发布与分发

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Postiz](https://github.com/gitroomhq/postiz-app) | 开源社媒排期与发布平台，支持多平台账号、团队协作与 agent/MCP 接入。 | 44,520 | 888 | 2026-12-23 | 96.4 | AGPL-3.0 |
| [AiToEarn](https://github.com/yikart/AiToEarn) | 面向抖音、快手、视频号、小红书的 AI 内容发布与矩阵运营工具，提供 MCP。 | 31,161 | 79 | 2026-12-21 | 84.2 | MIT |
| [Postmill](https://github.com/postmill-ai/postmill-app) | 开源、AI 原生的社媒管理、设计与调度平台，面向代理与多品牌团队：可视化发布日历、45+ 渠道、46 个内置媒体工具，跨 31 家模型自带密钥 AI。 | 379 | 9,508 | 2026-12-24 | 80.2 | AGPL-3.0 |
| [TryPost](https://github.com/trypostit/trypost) | 面向人与 AI Agent 的开源社媒调度器：通过 MCP 或 REST API 让 Claude、ChatGPT、Cursor 等 Agent 用自然语言创作、排期并把帖子发布到各社交平台，同时为团队保留编辑器、日历与发布前审批流；README 称多数帖子已由 Agent 与脚本产生。 | 1,748 | 144 | 2026-12-25 | 78.8 | AGPL-3.0 |
| [OpenQuok](https://github.com/Ratimon/openquok-monorepo) | Agent 原生的社媒调度与目录发布 Content OS：写排社媒帖、发布前人工审阅、用浏览器扩展自动填目录表单，支持仪表盘、CLI、MCP 与公共 API 并自托管。 | 125 | 342 | 2026-12-21 | 73.5 | AGPL-3.0 |
| [social-auto-upload](https://github.com/dreammis/social-auto-upload) | 自动上传视频到抖音、小红书、视频号、TikTok、YouTube 与 B 站的工具，支持多账号与定时发布。 | 17,825 | 21 | 2026-11-27 | 69.5 | MIT |
| [MultiPost Extension](https://github.com/leaperone/MultiPost-Extension) | 浏览器扩展，一键把内容发布到多个社媒平台。 | 4,019 | 6 | 2026-10-24 | 52.2 | Apache-2.0 |
| [TokPortal](https://github.com/tokportal/tokportal-mcp) | TokPortal 官方 MCP 服务器，可为人工运营的 TikTok 和 Instagram 账号安排发帖并跟踪效果。 | 2 | 30 | 2026-12-22 | 47.1 | MIT |

### SEO 与生成式引擎优化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | 面向 Claude Code 的通用 SEO Skill：29 个子技能与 20 个子 agent，覆盖技术 SEO、E-E-A-T、schema、GEO/AEO 与 llms.txt。 | 36,916 | 449 | 2026-12-24 | 95.4 | MIT |
| [GEOInflow](https://github.com/yaojingang/GEOInflow) | 自托管的 Web 与 AI 爬虫分析，用于 GEO：跟踪访客、AI 搜索引用与内容表现。 | 915 | 526 | 2026-12-14 | 80.6 | MIT |
| [NiubiGEO](https://github.com/Albert-Weasker/niubigeo) | 自托管的 GEO/AI 可见性研究工具：输入域名，比较多模型对品牌的描述、竞品、关键词与引用证据，可复测、按小时/日/周监控并用 Diff View 对比变化；自带 20 个真实案例，Apache-2.0。 | 11,319 | 43 | 2026-12-25 | 78.5 | Apache-2.0 |
| [Yao GEO Skills](https://github.com/yaojingang/yao-geo-skills) | 24 个 GEO 工作流 Skill 包，覆盖战略诊断、页面技术、内容生产、知识资产、监测归因、研究拓词与 GEOFlow 运营；2026-12-16 起其中 6 个 `geo-content-production` Skill 升级为作者所称 v2.0 实证标准版：标题与头部元数据优化、GEO 科普/教程长文生成、品牌对比评测、榜单评测、旧文/公关稿深度证据页重构与单文件轻量 AI 友好化；含确定性 Python 体检/渲染脚本、四格式交付（MD/HTML/DOCX/PDF）、JSON-LD @graph、L1/L2/L3 具名引语安全阀与中英双平台内容适配。 | 966 | 12 | 2026-12-16 | 60.8 | MIT |
| [Search Console MCP](https://github.com/saurabhsharma2u/search-console-mcp) | 把 Google Search Console、Bing Webmaster Tools、GA4 与 AdSense 合并进同一个上下文窗口的 MCP 服务器：让 AI Agent 直接回答站点流量、排名与收入问题，v2.1.5 起支持 GSC 官方 generativeAi 口径（AI Overviews、AI Mode 与 Discover AI）及 GA4 的 AI 助手引荐流量分析。 | 347 | 14 | 2026-12-25 | 60.2 | MIT |
| [Self-driving SEO](https://github.com/KylonAI/self-driving-seo) | 开源 SEO 闭环系统，含 Agent Skill、标准库 Python 脚本、Automation 模板与 Kylon 自定义 App 源码：Find（GSC 查查询/页面、过滤品牌词、找 position 4–15 且曝光上升页并记入 Keyword Desk）→ Draft（把标题/meta、canonical、FAQ/Breadcrumb JSON-LD、内链合并为每日一个滚动草稿）→ You publish（人工审合并 diff 后点一次 Publish；不改 robots.txt、不删在线 URL、不上未验证 tracking）→ Watch（发布后 14 天检查 HTTP 200 与标签，并以 GSC 点击/曝光做回归告警）；含四轨周报。2026-12 新增 Google Search Console `scope=generativeAi` 的 AI Overviews / AI Mode 点击、曝光、CTR、占站点曝光比、Top AI 页面、AI 分轨、趋势与 14 天 Watch，并显式处理品牌词不可分、无 query/position、缺周、部分窗口、API 拒绝与失败源；另有 V3 live SEO & AI visibility 审计入口（SEO health 与 AI readiness 分开、探测 5 类爬虫、12 个搜索增强 ChatGPT/Gemini 买家问答，区分 cited-with-link 与 named-without-link）及 `install-seo` / `seo-template-source`：安装自驱动 SEO Kylon App，从免费审计导入、用一张预填卡确认目标/品牌/竞品/发布方式，Start 后启用 Monday check、Monday plan、daily drive、Monday report 四个 Automations。 | 103 | 22 | 2026-12-23 | 58.0 | MIT |
| [Hermes SEO](https://github.com/yuzushi-dev/hermes-seo) · 许可需注意 | Hermes 的原生 SEO 插件，移植 Claude SEO v2.4.2：25 个工作流技能加 `seo` 路由、19 个角色技能、56 个工具脚本与 Schema.org 模板；覆盖站点审计、技术 SEO、页面与内容、结构化数据、GEO、Local SEO 与规划。 | 132 | 69 | 2026-11-18 | 57.4 | MIT（主体）+ CC BY 4.0（FLOW skill） |
| [BeatGEO](https://github.com/BeatAPI/BeatGEO) | BeatAPI 开源的 GEO/AEO 工作台：跟踪品牌在 AI 答案中的提及与引用，生成问题集并复测。 | 70 | 20 | 2026-12-24 | 56.3 | MIT |
| [Sonjoo SEO Audit](https://github.com/sajaddp/sonjoo-seo-audit) | Rust 本地 SEO 爬虫与日志分析工具，含 CLI、HTTP API 与 MCP server；README 声明无需账号与爬虫封禁，并包含 AEO/GEO/E-E-A-T 检查。本地审计不等于实际 AI 引用，须人工复核。 | 5 | 82 | 2026-12-26 | 56.1 | MIT |
| [Screaming Frog SEO Spider MCP (headless)](https://github.com/bzsasson/screaming-frog-mcp) | 驱动 Screaming Frog SEO Spider 命令行与已存爬取库的无头 MCP 服务器，让 Claude 等 MCP 客户端在 GUI 关闭时运行爬取、导出并分析，适合定时审计与 CI。 | 99 | 13 | 2026-12-16 | 53.3 | MIT |
| [Agentic SEO](https://github.com/dalroot/agentic-seo) | 自主式 AI SEO 与 GEO 引擎：一条命令完成全站审计，用确定性代码审计替代 LLM 幻觉，覆盖技术 SEO、Core Web Vitals、Schema.org 校验、AI 搜索（GEO/AEO）优化与 Google Search Console 持续同步，以 PyPI 包发布并可一键部署到 Cloudflare Workers/DigitalOcean。 | 30 | 17 | 2026-12-20 | 51.5 | MIT |
| [GSC · Bing · Yandex Dashboard](https://github.com/chainepic/gsc-bing-yandex-dashboard) | 自托管搜索表现看板：连接 Google Search Console、Bing Webmaster、Yandex Webmaster（可任选 1–3 个），同步 28/56/90 天点击、曝光、排名与查询，SQLite 单库；提供跨引擎总览、站点与关键词对比、站点详情，以及每日 Markdown/JSON 日报（webhook 或 SMTP）。 | 91 | 8 | 2026-10-12 | 39.0 | MIT（代码）+ 商标/品牌除外 |
| [Next SEO](https://github.com/garmeeh/next-seo) | Next.js 的 SEO 管理插件：meta、Open Graph、JSON-LD、canonical 与 sitemap 辅助。 | 8,552 | 0 | 2026-07-29 | 36.2 | MIT |
| [geolook](https://github.com/aigclink/geolook) | 自托管的端到端 GEO 实施平台：17 个引擎的提及率/排名/引用份额采样 → 四层站点审计与差距诊断 → 结构化任务（含验收标准与风险等级）→ 内容工作台与部署资产 → 自动复验与前后对比 → 客户交付包；含 Chrome 采样助手与中英文引擎矩阵。 | 861 | 0 | 2026-08-10 | 28.9 | MIT |
| [GEOrank](https://github.com/yaojingang/GEORank) · 许可需注意 | 面向 GEO 的开源工作台：诊断网站/品牌在 AI 搜索中的可见性，生成结构化问答、30/60/90 天方案、拓词、JSON-LD/llms.txt 工具与内容知识库；含 FastAPI + Next.js 前后台、管理后台与 Docker Compose 部署。 | 571 | 0 | 2026-08-12 | 27.6 | Apache-2.0（代码）+ 公共数据附加权利 |
| [Google Indexing Script](https://github.com/goenning/google-indexing-script) | 通过 Google Indexing API 批量提交站点 URL、争取 48 小时内收录的脚本。 | 7,722 | 0 | 2024-10-10 | 31.1 | MIT |

### CRM、生命周期与邮件

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Twenty](https://github.com/twentyhq/twenty) · 许可需注意 | 开源 CRM（Salesforce 替代），面向 AI 与销售管道管理。 | 62,730 | 5,455 | 2026-12-25 | 98.2 | AGPL-3.0 + 企业文件商业许可 + 部分 MIT |
| [listmonk](https://github.com/knadh/listmonk) | 高性能自托管 Newsletter 与邮件列表管理器，单二进制部署。 | 24,849 | 395 | 2026-12-25 | 93.7 | AGPL-3.0 |
| [Mautic](https://github.com/mautic/mautic) | 开源营销自动化平台：联系人、分群、邮件、落地页、campaign 与归因。 | 11,283 | 4,846 | 2026-12-24 | 92.0 | GPL-3.0-or-later |
| [Libredesk](https://github.com/abhinavxd/libredesk) | 开源、自托管的客服支持台，用单个二进制分发，统一处理邮件、实时聊天与 WhatsApp 会话，并带 CSAT 与坐席分析。 | 5,747 | 690 | 2026-12-24 | 89.5 | AGPL-3.0 |
| [Sellbird（原 Harvey）](https://github.com/ethanplusai/sellbird) | 开源冷邮件触达平台，运行在你已有的 Agent 与 Claude/ChatGPT 会员计划内：自动查找符合你产品需求的公司与决策人、验证邮箱地址、逐封撰写个性化冷邮件，默认在你确认后才发出，并持续处理回信；数据与执行都留在本机。 | 12,757 | 531 | 2026-12-11 | 89.0 | AGPL-3.0 |
| [Warmbly](https://github.com/warmbly/warmbly) | 开源 agentic 冷邮件与邮箱预热（warmup）平台：自托管的 B2B 冷触达服务，覆盖多邮箱管理、AI 生成邮件序列、自动化预热与回复跟踪，README 自称是目前最大的开源 B2B 冷邮件外联与预热服务。 | 1,297 | 2,654 | 2026-12-25 | 84.7 | Apache-2.0 |
| [Jason AI GTM Harness](https://github.com/reply-team/jason-ai) | Reply.io 出品的开源 AI SDR，运行在你已用的 AI 代理（Claude Code、Codex 等）内，负责找线索、规划触达、写发冷邮件与 LinkedIn 并读回复。 | 336 | 330 | 2026-12-25 | 77.5 | MIT |
| [EmailKit](https://github.com/kulwantnagi/emailkit) | 自托管邮件营销自动化：Cloudflare Workers + Next.js + Prisma，支持 Amazon SES、Resend、Brevo，含多租户与分析；README 声明发信前 DMARC、域名、退订与双因素检查。未实际部署或发送邮件。 | 16 | 73 | 2026-12-26 | 59.0 | MIT |
| [BillionMail](https://github.com/Billionmail/BillionMail) | 自托管邮件服务器 + Newsletter + 邮件营销一体化平台。 | 16,578 | 0 | 2026-06-11 | 36.5 | AGPL-3.0 |

### 分析、归因与转化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [Dub Links](https://github.com/dubinc/dub.link) · 许可需注意 | 开源短链与转化归因平台，支持链接管理、点击分析与联盟/转化追踪。 | 25,356 | 1,179 | 2026-12-26 | 95.2 | AGPL-3.0 + ee 目录商业许可 |
| [Matomo](https://github.com/matomo-org/matomo) | 领先的自由开源数字分析平台，定位为 Google Analytics 的自由软件替代，装在自有服务器上、数据自持，内置隐私友好且支持电商/目标/活动跟踪等能力。 | 22,125 | 392 | 2026-12-22 | 92.4 | GPL-3.0 |
| [Plausible Analytics](https://github.com/plausible/analytics) | 开源、隐私优先、无 Cookie 的轻量 Web 分析，可自托管或使用云版。 | 30,228 | 235 | 2026-12-24 | 91.2 | AGPL-3.0 |
| [Umami](https://github.com/umami-software/umami) | 隐私优先的 Web/产品分析平台：流量、campaign、行为、转化与留存。 | 41,044 | 321 | 2026-12-03 | 88.7 | MIT |

### 电商、PIM 与店面

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [WooCommerce](https://github.com/woocommerce/woocommerce) | WordPress 上的开源电商插件，支持商品、订单、支付、配送与扩展生态。 | 10,646 | 1,887 | 2026-12-24 | 91.8 | GPL-2.0 |
| [Pimcore](https://github.com/pimcore/pimcore) · 许可需注意 | 开放核心的 PIM/MDM/CDP/DAM/DXP 平台，统一管理产品数据与多渠道体验。 | 3,903 | 506 | 2026-12-23 | 88.0 | POCL（Pimcore Open Core License） |
| [Saleor](https://github.com/saleor/saleor) | 高性能、可组合的 headless commerce API（Saleor Core）。 | 23,680 | 85 | 2026-12-22 | 84.0 | BSD-3-Clause |
| [BeikeShop](https://github.com/beikeshop/beikeshop) · 许可需注意 | Laravel 跨境电商平台，含多语言/多币种、插件与 AI agent/MCP 集成。 | 2,011 | 30 | 2026-12-21 | 69.4 | 自定义商业限制 |
| [Next.js Commerce](https://github.com/vercel/commerce) · 已归档/历史 | 基于 Next.js 的电商前端模板，可对接多家 headless commerce 后端。 | 14,302 | 1 | 2026-10-19 | 48.9 | MIT |

### 内容生产与营销自动化

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMotion](https://github.com/nexu-io/openmotion) | 把参考视频转成可编辑动态图形的开源工作台，面向品牌套件与 agent 工作流。 | 20,958 | 950 | 2026-12-24 | 94.0 | Apache-2.0 |
| [Short Video Factory](https://github.com/YILS-LIN/short-video-factory) | 一键生成产品营销与泛内容短视频的桌面工具，支持 AI 批量剪辑与多平台适配。 | 6,552 | 63 | 2026-12-25 | 78.7 | AGPL-3.0 |
| [DSH Media Desk](https://github.com/woniuniuniu/dsh-media-desk) | DeepSeek Harness 自媒体工作台插件：灵感墙 → 一句话生成标题、口播脚本、封面、配图与六格分镜，对话修改，拖拽排期，复盘数据提炼写作规则；覆盖灵感、内容、排期、复盘、风格五页，支持小红书、抖音、B 站、公众号与 TikTok、Instagram、YouTube、X。 | 2,007 | 92 | 2026-12-14 | 73.9 | MIT |
| [ALwrity](https://github.com/ALwrity/ALwrity) · 许可需注意 | AI 数字营销平台：内容策略、SEO、多模态内容生成与分析。 | 1,250 | 21 | 2026-11-30 | 60.9 | MIT（仅 README 徽章，无 LICENSE 文件） |
| [Social Media Agent](https://github.com/langchain-ai/social-media-agent) · 已归档/历史 | LangChain 的社媒 agent：采集素材、策划内容、人工审核后排期发布。 | 3,097 | 57 | 2026-12-09 | 71.6 | MIT |

### 渠道库、手册与参考索引

| 项目 | 定位 | Stars | 90 天提交 | 最后提交（UTC） | 维护分 | 许可 |
| --- | --- | --- | --- | --- | --- | --- |
| [1000UserGuide](https://github.com/naxiaoduo/1000UserGuide) · 许可需注意 | 面向独立开发者与创业者的早期用户渠道库，整理 300+ 国内外推广渠道。 | 4,188 | 5 | 2026-11-19 | 55.7 | Apache-2.0（仅 README 徽章，无 LICENSE 文件） |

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
