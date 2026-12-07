# 研究记录

## 首版范围

种子是用户提供的 star 调研：账号共 6,197 个 star，按名称、描述与 topics 过滤出 243 个营销相关命中，去掉代理、模型与下载器后约 60 个有效，其中枚举了 40 个：

- 10 个营销 agent Skills
- 9 个 MCP 或社媒数据工具
- 21 个营销系统

用户另外明确给出两个参考项目：BeatAPI/BeatGEO 与 yuzushi-dev/hermes-seo。42 个被枚举的仓库均存在并已收录。

调研称有效 Skills 18 个、MCP 12 个，但只列出 10 与 9 个。本合集不虚构缺失条目；后续可按证据补充。

## 收录规则

满足任一条件即收录：

- 可安装的营销 Skill 或 agent 工作流。
- 通过 MCP、CLI 或 API 向 agent 提供社媒、搜索或竞品数据。
- 排期、发布或分发内容。
- 实现 SEO/GEO 分析或索引提交。
- 可自托管的 CRM、生命周期邮件、分析、归因或营销团队使用的电商系统。
- 直接服务获客的渠道索引或手册。

纯托管且源码不可检查、通用 CMS/落地页模板、重复商城分支、纯 OSINT 工具、联盟/垃圾营销工具不收录。

## 分类判断

- `claude-seo` 与 `hermes-seo` 是 Skills，但主职是 SEO，放入 `seo_geo` 便于与 SEO 工具同表比较。
- `last30days-skill` 与 `social-media-research-skills` 是 Skills，但产出是市场/社媒数据，放入 `social_data`。
- `Postiz`、`AiToEarn`、`MultiPost` 是系统或扩展，但主职是发布，放入 `publishing`。
- `Pimcore` 同时是 PIM/MDM/DAM，按最接近的营销工作放入 `commerce`。
- `OpenMotion` 是相邻创意工作台；完整视频链路归姊妹 AI 视频合集。
- `1000UserGuide` 是渠道索引，scope 为 `adjacent`，分类为 `resources`。

## 核验方式

每个条目：

- 固定默认分支提交与 README 路径。
- 一条指向该提交 README 的证据链接。
- 许可从仓库许可文件读取；GitHub 显示 `NOASSERTION` 的已人工检查。
- Star 与提交指标由 `scripts/refresh_metrics.py` 单独采集。

本次没有安装、部署或运行任何项目。增长、转化提升、收录时间、AI 引用覆盖等产品声明按厂商或作者说法记录，不视为已验证结果。

## 影响收录的许可说明

- `twentyhq/twenty`、`dubinc/dub.link`、`beikeshop/beikeshop` 为复合或自定义条款，以 `custom` 状态收录。
- `pimcore/pimcore` 使用 Pimcore Open Core License，属源码可见而非 OSI 开源。
- `ALwrity/ALwrity` 与 `naxiaoduo/1000UserGuide` 只在 README 展示许可徽章、没有 LICENSE 文件，标记为 `unverified`。

## 调研中的排除项

调研还命中通用电商系统（`mall`、`mall4j`、`likeshop`、`django-oscar`）、CMS/建站（`microweber`、`landing-page-boilerplate`）与 OSINT 工具（`sherlock`、`social-analyzer`）。首版不收录：它们要么与已收录电商分类重复，要么是通用 Web 基础设施，要么属于监控工具而非营销运营。
