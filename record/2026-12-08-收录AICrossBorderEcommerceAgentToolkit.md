# 2026-12-08 收录 AI Cross-Border Ecommerce Agent Toolkit

- 项目:<https://github.com/heqiangdiao-wq/AI-Cross-Border-Ecommerce-Agent-Toolkit>
- 分类:营销 Skills 与 Agent 工作流(`skills`),core
- 定位:把跨境电商运营 SOP 拆成 7 个可复用 Agent 工作流,交付 Prompt、输入/输出模板、真实案例与确定性脚本
- 许可:MIT(版权 2026 AI Cross-Border Ecommerce Agent Toolkit Contributors)
- 证据提交:`cec98a9cab382d28dfe5b4ed0de444f33c455cb5`

## 收录理由

仓库不是电商系统,也不是 SaaS,而是按运营链路组织的 Skill/Agent 工具箱:根 `SKILL.md` 可整体安装,`Agents/01-07` 各自带 `SKILL.md`、`prompts/`、`templates/`、`examples/` 和可选 `scripts/`,可单模块调用,也可按「01 市场 → 02 策略 → 03/04/05 素材 → 上架 → 06 广告 / 07 评论 → 回流 03/04」闭环运行。指标计算、标题字符校验、图片像素合规、广告盈亏线等交给脚本,模型只做解读。

平台:Shopee、Mercado Livre 一等支持;Amazon、TikTok Shop、Shopify 仅字段适配。标题/主图/视频硬指标以平台后台实时规则为准。

## 边界与风险

- 无需 API key,但把 Prompt + 模板交给任意 LLM;部分模块依赖本地 Python 脚本与输入数据,不是开箱即用的自动化系统。
- 原始 38 页 SOP PDF 含刷单、诱导评价、虚假举报、参数虚标等平台禁止做法;仓库声明只实现合规替代,未实现项登记在 `docs/05_SOP_Gap_Register.md`。使用前仍须逐条核对平台规则与事实。
- 示例与复测为作者案例,未独立验证;当前 v0.3 beta,完整素材包在 v1.0 路线图。
- 许可只覆盖仓库代码/文档;SOP PDF、示例数据、平台规则、LLM 服务与商标各自条款,贡献案例须脱敏。

## 指标

1,560 stars、1,172 forks、30 天 0 次提交、90 天 18 次提交,最后提交 2026-10-18;维护分 56.4。GitHub 许可识别为 MIT。

## 校验

`python scripts/refresh_metrics.py` → 46/46;`python scripts/build.py` → 7 个生成文件、46 个项目、2 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 7 个文件一致。
