# 2026-12-08 收录 Yao GEO Skills 与 GEOrank

来源：用户提供的两个仓库 <https://github.com/yaojingang/yao-geo-skills>、<https://github.com/yaojingang/GEORank>。本合集 43 → 45 个项目。

## Yao GEO Skills

- 项目：<https://github.com/yaojingang/yao-geo-skills>
- 分类：SEO 与生成式引擎优化
- 定位：24 个 GEO 工作流 Skill 包，从战略诊断、页面技术、内容生产到监测归因与 GEOFlow 运营
- 许可：MIT

仓库把 GEO 重复工作整理成可复用、可验证的 Skill 包：`geo-operations` 3、`geo-strategy` 2、`geo-page-technical` 2、`geo-content-production` 6、`geo-knowledge-assets` 2、`geo-measurement` 5、`geo-research` 4。每个正式 skill 至少含 `SKILL.md`、`manifest.json`、`templates/brief-template.md`、`evals/trigger_cases.json` 与 `evals/expected_artifacts.json`、`docs/skills/<id>.md`；`agents/interface.yaml` 定义接口，`registry/skills.json` 登记清单，`scripts/validate_repository.py` 做结构校验。

边界：部分 skill 依赖真实浏览器/平台登录（百度、小红书、抖音、DeepSeek/豆包/ChatGPT 采样）或外部模型/API，平台条款、频率与账号风险由使用者承担；公开示例为合成或脱敏内容，不代表真实经营结论。MIT 只覆盖仓库，平台数据、模型服务与商标另计。

指标：943 stars、178 forks、90 天 8 次提交、最后提交 2026-10-01（91–365 天层）。

## GEOrank

- 项目：<https://github.com/yaojingang/GEORank>
- 分类：SEO 与生成式引擎优化
- 定位：GEO 开源工作台：AI 搜索可见性诊断 → 结构化问答 → 30/60/90 天方案 → 拓词 → JSON-LD/llms.txt 工具 → 内容知识库
- 许可：Apache-2.0（代码）+ 公共数据附加权利（`DATA_LICENSE.md`）

技术栈为 monorepo：Next.js 前台/管理台、FastAPI + SQLAlchemy + Alembic + Celery 后端、PostgreSQL/Redis/Qdrant/Neo4j/MinIO、OpenAI 兼容模型 Provider 池；Docker Compose 部署，先跑 migrate 服务再启动 API/worker。AI 功能需自有模型 API key，成本、隐私与合规自担。

仓库只含代码、配置模板与 demo 数据，不含真实 key、生产库、客户方案/问答历史、拓词包与私有教程。`DATA_LICENSE.md` 说明专家资料、姓名、肖像、书籍封面、品牌与内置首页内容不在 Apache-2.0 内，需额外权利；项目声明不出售排名、不保证 AI 推荐、不代表任何 AI 搜索平台。

指标：559 stars、132 forks、90 天 0 次提交、最后提交 2026-08-12（91–365 天层）。

## 分类理由

两者都以 SEO/GEO 为主职：Yao GEO Skills 虽是 Skill 包，但与 Claude SEO/Hermes SEO 同归 `seo_geo`；GEOrank 是可自托管的 GEO 工作台，与 GEOInflow、NiubiGEO 同列。

功能判断固定到提交 `d21bfc1a`（Yao GEO Skills）与 `424a0cf9`（GEOrank）的 README、LICENSE/DATA_LICENSE 与目录树；未安装、未部署、未实机运行。

## 校验

`python scripts/refresh_metrics.py` → 45/45；`python scripts/build.py` → 7 个生成文件、45 个项目、2 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 7 个文件一致。英文条目同步补齐；指标快照 `2026-12-08T01:03:19+00:00`。
