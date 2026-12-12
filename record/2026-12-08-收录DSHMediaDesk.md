# 2026-12-08 收录 DSH Media Desk

- 项目:<https://github.com/woniuniuniu/dsh-media-desk>
- 分类:内容生产与营销自动化(`automation`),core
- 定位:DeepSeek Harness 自媒体工作台插件,灵感墙到成稿、排期与复盘
- 许可:MIT(Copyright 2026 woniuniuniu / 蜗牛的科技笔记)
- 证据提交:`d51464345705489b942bdcec242375ee3930c2b6`

## 收录理由

插件装在 DeepSeek Harness 侧栏,五页覆盖「灵感 · 内容 · 排期 · 复盘 · 风格」:一句话记灵感,点开后同时生成标题、口播脚本或文章、封面、配图与六格分镜,对话式修改可逐步撤销;成稿拖到日历排期;复盘页导入数据后把建议写成写作规则,规则还能导出为 DSH Skill。支持小红书、抖音、B 站、公众号,以及 TikTok、Instagram、YouTube、X。

归入内容生产自动化而非 publishing:它不直接发布,核心交付是选题到成稿与排期,发布仍需人工复制或导出。

## 边界与风险

- 社区插件,非 DeepSeek 官方;要求 DeepSeek Harness 0.2.x(`0.2.1-rc.5+`,已在 `0.2.2-rc.1` 桌面版和网页版测试)。
- 文字生成走用户已配置的模型;封面、配图、分镜需自备 OpenAI 兼容或阿里云百炼生图 Key,或适配的 DSH 订阅生图工具,否则只出纯文字封面。
- 导入自己的账号走第三方 Monid,按次计费(小红书约 0.02 美元/账号,其他平台不到 1 美分),只读公开内容;小红书与抖音读不到播放量,公众号、视频号、YouTube 暂不支持导入。链接会发给 Monid 及其数据服务商,需自行核对平台条款。
- 不能直接发布;数据只存本机 `~/.dsh/media-desk/`,无云端账号。
- 示例数据与成稿质量为作者演示,未独立验证;生成内容的事实、版权与平台合规需自行核对。

## 指标

1,894 stars、219 forks、30 天 19 次提交、90 天 43 次提交,最后提交 2026-11-18;维护分 67.6。

## 校验

`python scripts/refresh_metrics.py` → 47/47;`python scripts/build.py` → 7 个生成文件、47 个项目、2 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 7 个文件一致。英文 `locales/en/entries.json` 已同步,中文回落到 `data/projects.json`。
