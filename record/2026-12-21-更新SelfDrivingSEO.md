# 2026-12-21 更新 Self-driving SEO

- 项目：<https://github.com/KylonAI/self-driving-seo>
- 既有位置：`awesome_marketing` / `seo_geo` / `core`（2026-12-11 收录）
- 旧证据提交：`d6e0cb4580a8b6cca5810a7416a24442ace42813`
- 新证据提交：`f7e969cda0c6dc96d77540ae599240b147c19d4d`
- 指标快照：101 stars / 11 forks；最近推送 2026-12-20

## 与旧条目相比的新增内容

- 新增 **AI Overviews / AI Mode 数据**：通过 GSC `searchanalytics.query` 的 `scope=generativeAi`（2026-12 起可用）读取点击、曝光、CTR、占同周站点总曝光比、Top AI 页面、AI 轨、趋势与 Watch；`weekly_scoreboard.py` 增加 `ai_search`、`ai_search_trend`、`ai_errors`、`tracks_ai`，`watch_guardrail.py` 增加 `ai_traffic_check`。
  - 数据从 2026-05-18 起；无 query 拆分与 position；包含品牌搜索，不能分品牌/非品牌；GSC 界面里的 AI query groups 与每组 impression share 不在仓库内。
  - AI 总计必须用无维度查询，加总页面行会高估站点曝光；`allowed_hosts` 只过滤页面行，总计覆盖整个属性；图片/Lens 在 `webMultimodal`；按 query/searchAppearance/brandedClassification 或 type:image 查询会被 Google 400 拒绝。
  - 无行若完整窗口为真实零；请求失败为 `data_error`/`ok:false`，不写零；缺失或不完整窗口 `waiting_for_data`。
- 新增 **V3 live SEO & AI visibility 审计入口**（托管在 kylon.io）：SEO health 与 AI readiness 分开、实时探测 5 类爬虫（Googlebot/Bingbot/OAI-SearchBot/Claude-SearchBot/PerplexityBot）、12 个搜索增强 ChatGPT/Gemini 买家问答（cited with link vs named without link），可从审计一键交接进闭环。
- 新增 **Kylon 自定义 App 源码与两个 Skill**：`seo-template-source`（基于 Data App 模板，Next.js/React/PostgreSQL/Kylon automations；数据库初始为空，不塞样例站点）与 `install-seo`（导入免费审计、一张预填卡确认目标/品牌/竞品/发布方式、Start 后启用 Monday check、Monday plan、daily drive、Monday report 四个 Automations；改站点与发邮件仍等人工）。
- 接入 **Antigravity CLI (`agy`)** 与原有 Claude Code、Codex；支持通过 Invite your agent 连接本地 Agent，同时保留本地文件与 provider 订阅。
- 新增 Guardrails 文档：每日一个滚动草稿、人工发布、禁静默零、速度编辑前先看 CrUX。

## 边界补充

- 8x 仍是作者在 kylon.io 的 4 周自测（2026-11-09 至 12-06，线性刻度；带点击的非品牌查询 9→51），未独立复现。
- 脚本测试为 synthetic fixture 单元测试 + 作者称真实 GSC 域名属性 `scope=generativeAi` 端到端通过；未独立复现。Skills/Automations 模板未实跑；新增 App 源码/install-seo 未列在 README 测试表，本条目未安装、未连 GSC。
- V3 审计和 App 是仓库外的 kylon.io 托管服务；5 个爬虫探针与 12 个 AI 答案只是有限快照，受外网、WAF、模型变化影响，非完整抽样，不保证排名或 AI 引用。
- App 依赖 Kylon 账号/Room/平台 API，不是独立 SaaS；需 Node ≥20.9、pnpm 10.8、PostgreSQL，按 build-app/deploy-app 部署；新建 Automations 默认暂停。
- 许可仍为 MIT（Copyright 2026 Pure Reason Inc.），但 GSC/Google API、Kylon 平台/模板/商标、Claude Code/Codex/Antigravity 客户端、第三方 npm 依赖、AI 服务、站点/竞品内容及真实审计/房间/邮件数据与隐私各有条款；仓库 fixture 使用 synthetic example.com 数据。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
