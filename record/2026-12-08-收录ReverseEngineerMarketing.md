# 2026-12-08 收录 Reverse Engineer Marketing

- 项目:<https://github.com/dansugc/reverse-engineer-marketing>
- 分类:社媒数据、监测与研究(`social_data`),core
- 定位:贴一个链接,反向拆解目标公司的整套营销并给出带证据的 playbook
- 许可:MIT(Copyright 2026 Daniel Hangan / DansUGC)
- 证据提交:`5b78198b2578997412853ab0858b10670fa74984`

## 收录理由

REM 把竞品营销拆成可核验的证据包:Meta/Google/LinkedIn/Apple 广告库、自然社媒(TikTok/Instagram/YouTube/X/LinkedIn)、SEO/sitemap 与程序化页面、llms.txt 与 AI 爬虫、Reddit、创始人、像素/GTM/归因 SDK、漏斗与定价、Wayback 定位历史。每条结论标 E1…En,看不见的列为 unknown;确定性 scorecard 先算,再由 Claude 或宿主 Agent 写报告,validator 检查引用与 grounding。

交付形态完整:CLI(`rem`)、MCP server(7 个工具 + 5 个引导 prompt)、本地 Web app(`rem web`,可用 Claude Code/Codex 订阅)、`rem diff` 追踪变化、bundled `SKILL.md`。归入社媒数据与研究而非 Skills:核心价值是跨渠道证据采集与竞品研究,Skill 只是接入方式之一。

## 边界与风险

- 需要 Node.js ≥22。无 Key 可跑官网、像素/GTM、SEO/sitemap、llms.txt、Wayback、App Store/Google Play 与 Hacker News;广告库、社媒、创始人补全与 Reddit 需 Scrape Creators Key(约 25–50 credits/次);写报告需 Anthropic Key 或已登录的 Claude Code/Codex 订阅。
- 只读公开页面与广告透明库,不登录、不碰私有数据。Apple Search Ads 仅 EU;TikTok/X 无全球广告库;Reddit 广告库已关;广告计数来自样本首页;创始人/TikTok/Product Hunt 匹配可能出错;服务端追踪与邮件工具不可见。
- 报告是观察加推断:像素只代表意图、不代表当前花费,金额不臆造;未知项不等于「没做」。
- 竞品广告、文案、画面与品牌资产是对方 IP,只能学策略不能转载;平台条款与当地法律需自行遵守。
- 作者示例报告与评分为自测,未独立复现;仓库最后提交 2026-10-18,近 30 天无提交。

## 指标

1,500 stars、203 forks、30 天 0 次提交、90 天 6 次提交,最后提交 2026-10-18;维护分 50.6。

## 校验

`python scripts/refresh_metrics.py` → 48/48;`python scripts/build.py` → 7 个生成文件、48 个项目、2 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 7 个文件一致。英文 `locales/en/entries.json` 已同步,中文回落到 `data/projects.json`。
