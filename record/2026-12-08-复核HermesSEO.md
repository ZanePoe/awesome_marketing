# 2026-12-08 复核 Hermes SEO（已在首版收录）

用户再次提供 <https://github.com/yuzushi-dev/hermes-seo>。该项目已在 2026-12-07 首版收录，分类 `seo_geo`、scope `core`，本次不重复添加；借这次指认把条目按完整 README 复核了一遍，项目总数仍为 42。

## 本次修正

- **许可状态从 `verified/MIT` 改为 `custom`**：仓库 `LICENSE` 是 MIT，但 README 第 106 行明确核心项目 MIT、FLOW 框架与提示材料为 **CC BY 4.0** 且需署名（`skills/seo-flow`）；原条目只看了 LICENSE，漏了这部分。新标签为「MIT（主体）+ CC BY 4.0（FLOW skill）」。
- **证据从 1 条标题行扩到 9 条**：移植构成与上游署名（L9）、provider/OAuth 禁用（L17）、Hermes 安装与 v0.1.0 固定提交（L28）、命名空间 Skills 与 `hermes seo setup/doctor/run`（L32）、Hermes 0.22.2+/Linux/macOS/Python 3.10+（L94）、Google OAuth 禁用清单（L100）、脚本 allowlist 与 SSRF/DNS 防护（L102）、宿主子进程/Chromium/付费集成（L104）、MIT + CC BY 4.0 分界（L106）。
- **边界补全**：`hermes seo setup` 下载固定 Python 包与 Chromium；DataForSEO、Firecrawl、Ahrefs、SE Ranking、Profound 等为可选付费集成且默认不激活；`hermes_seo_run` 不强制外部调用审批，可在宿主进程起子进程、读宿主路径，Docker 终端沙箱不隔离它；Windows 未声明（运行时依赖 Bash）。
- `reviewed_at` 改为 2026-12-08；英文条目同步更新。

## 核验事实

- 25 个工作流技能 + `seo` 路由、19 个角色技能、56 个工具脚本、Schema.org 模板；主工作流含站点审计、技术 SEO、页面、内容 brief、结构化数据、GEO、Local、规划。
- 安装：`hermes plugins install ... --ref 5f04951e...`（v0.1.0）与 `hermes plugins doctor hermes-seo --ci`；运行时命令 `hermes seo setup`、`doctor`、`run`。
- 兼容：Hermes Agent 0.22.2+；Linux/macOS；Python 3.10+（venv）。
- 指标：131 stars、13 forks、90 天 211 次提交、最后提交 2026-10-22（提交虽多，近 30 天为 0，仍属近 90 天有提交层）。
- 本次未安装 Hermes、未运行插件或 SEO 审计。

## 校验

`python scripts/refresh_metrics.py` → 42/42；`python scripts/build.py` → 7 个生成文件、42 个项目、2 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 7 个文件一致。指标快照 `2026-12-07T16:19:46+00:00`；`License caution` 现由复合许可触发。
