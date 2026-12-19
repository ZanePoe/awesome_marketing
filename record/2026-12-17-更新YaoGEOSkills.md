# 2026-12-17 更新 Yao GEO Skills 至 v2.0 内容生产技能

- 项目：<https://github.com/yaojingang/yao-geo-skills>
- 分类：SEO / GEO（`seo_geo`）
- 证据提交：`c90ecd774f3d03c5e63f105ec3255cac0ae2ce6c`
- 许可：MIT（版权 2026 Yao）

## 事实依据

按 @yaojingang 帖子（<https://x.com/yaojingang/status/2133385382490427601>）核对仓库 HEAD 与 6 个 `geo-content-production` Skill：

- `yao-geo-title-optimizer`：GEO 标题库、加权评分、合规/蚕食检测、头部元数据与四格式报告（SKILL.md L18、L35、L47）。
- `yao-geo-explainer-builder`：8 大证据块、首屏直答、Key Facts、步骤与 FAQ 控制，渲染 MD/HTML/DOCX/PDF 与 JSON-LD @graph（L20、L24）。
- `yao-geo-comparison-builder`：同口径对比表、四格式渲染、DOCX 溢出门禁与 quality-report（L30、L40）。
- `yao-geo-ranking-article-builder`：GEO-RANK-SC v2.0 流程、来源分层、URL 存活审计与 Article+ItemList+FAQPage @graph（L22、L31）。
- `yao-geo-content-refiner`：旧文 4 项技术与合规改造、并排对比 HTML 与前后复检（L40、L43）。
- `yao-geo-article-friendly`：单文件轻量改写、保留原标题与对题标题/Meta/JSON-LD、三类来源标签（L36、L44）。

仓库仍为 24 个 Skill；`skills/registry.json` 在 2026-12-16 更新。6 个 Skill 的 manifest 版本仍为 0.2.0–0.5.0，与帖子 v2.0 命名不一致，已在条目边界注明。确定性 Python 体检脚本 `check_geo_readiness.py` 仅依赖标准库，已定位到证据行；未安装、未实跑。

## 边界补充

- 帖子中的 r=0.432、+61.6%/+57.3%/+55.3%/+41.2%、FAQ≤25%/-5.7% 与“83 项检测规则”来自作者引用的 GEOLab / GEO Citation Lab（602 Prompt / 23,745 引用 / 72 特征）口径；已在边界注明相关性不等于因果。
- 脚本只检查结构、阈值与格式，不验证事实真伪，也不保证 AI 引用、排名、流量或转化。
- 生成内容仍需人工核验事实、数据、竞品对比、合规与引用授权；不得编造数据、承诺排名或贬损竞品。
- 平台登录类 Skill 依赖真实浏览器/平台账号，条款、频率与账号风险由使用者承担；MIT 只覆盖仓库内容，第三方数据、模型服务、字体/素材与商标另计。

## 校验

更新 `data/projects.json` 与 `locales/en/entries.json` 后运行 `python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`。
