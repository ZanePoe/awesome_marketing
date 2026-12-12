# 2026-12-11 收录 Self-driving SEO
- 项目:<https://github.com/KylonAI/self-driving-seo>
- 分类:SEO 与生成式引擎优化(seo_geo)
- 定位:Agent Skill + Python 脚本 + Automation 模板组成的 SEO 闭环,人工保留发布权
- 许可:MIT(Copyright 2026 Pure Reason Inc.)
- 证据提交:`d6e0cb4580a8b6cca5810a7416a24442ace42813`

## 功能摘要
- 四步循环 **Find → Draft → You publish → Watch**:
  - Find:拉取 Search Console 查询/页面,过滤品牌词,找平均排名 4–15 且 impressions 上升的页面。
  - Draft:把标题/meta、canonical、FAQ/Breadcrumb JSON-LD、内链等安全机械修复合并成**每天一个滚动 draft**,不堆几十个 PR。
  - You publish:人工审核合并 diff,点一次 Publish;Agent 不改 `robots.txt`、不删在线 URL、不上未验证 tracking。
  - Watch:发布后 14 天检查 HTTP 200、title、meta、canonical、JSON-LD,并对比 GSC 点击/曝光,跌流量则告警。
- 四轨周报:分类/竞品页、模板/任务页、站外引用与 AI 答案可见度、已在 4–15 名的存量页。
- 交付:`skills/self-driving-seo/SKILL.md`、`four-tracks.md`、Keyword Desk JSON schema、`weekly_scoreboard.py`、`watch_guardrail.py`、两个 Automation 模板与单元测试。
- Python 3.10+,仅标准库,无需第三方包。

## 边界
- **8x 是作者自测**:README 称 kylon.io 在 2026-11-09 至 12-06 的四周非品牌 GSC 点击为 8x,未独立复现。
- 脚本只在 synthetic `example.com` fixture 上跑过单元测试；Skill 与 automations 是从生产环境参数化出的模板,**未从这个新仓库实跑**。
- 不会自动发布:人工审核并点 Publish；GSC 有 2–3 天延迟,不完整窗口返回 `waiting_for_data`,失败数据源返回 `ok: false` 而不是写 0。
- 仍需域名、品牌正则、GSC 导出/连接与发布工作流(PR/CMS/preview)；真实排名与流量受站点、内容、竞争和算法更新影响,不保证增长。
- MIT 只覆盖代码；GSC 数据、Kylon/Claude/Codex 平台、第三方内容与商标另计。
- 未安装、未连接 GSC、未实跑；仓库创建于 2026-12-08,很小(86 stars)。

## 校验
- `python scripts/refresh_metrics.py` → 50/50 仓库；86 stars / 11 forks / 2 commits(90d)。
- `python scripts/build.py` → 7 个生成文件、50 个项目、2 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 7 个文件一致。
