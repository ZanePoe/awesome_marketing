# 贡献指南

欢迎提交营销 Skills、社媒数据 MCP、发布工具、SEO/GEO 系统、CRM、分析、电商基础设施与渠道手册。

1. 编辑 `../../data/projects.json`；不要手工修改生成的 README 或排行文件。
2. 提供规范 GitHub 仓库、一个主分类、用途、限制，以及固定提交的 README 证据。
3. 写明许可判断：开放许可已核验、复合/条件许可、源码可见或许可待核验。核对 `LICENSE`、`NOTICE`，以及数据源、字体、媒体与托管服务的单独条款。
4. 明确区分 Skill、MCP/CLI、发布工具、系统与参考索引。
5. 不要把厂商 benchmark、增长数字、收录时间或 AI 引用结果写成独立验证过的结论。
6. 抓取、发布与邮件条目必须保留平台条款、隐私、反垃圾与内容权利边界。
7. 新增项目后运行：

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

不要提交 API key、抓取的私有数据、客户名单、个人数据或未授权素材。变更记录放在 `../../record/`，命名为 `YYYY-MM-DD-<主题>.md`，使用核验时的语言。

## 语言

- `data/projects.json` 是中文权威措辞；事实只在这里改一次。
- 英文措辞在 `../en/entries.json`（`name`、`description`、`boundary`、`license_label`、`license_note`）与 `../en/ui.json`；中文界面措辞在 `../zh/ui.json`，中文条目回落到 `data/projects.json`。
- 首版提供英文与简体中文。新增语言时，添加 `locales/<lang>/{ui.json,entries.json}` 与同相对路径的静态文档，并扩展 `../../scripts/build.py` 的 `MIRRORED`。
- 静态文档：英文在仓库根（`../../docs/`、`../../CONTRIBUTING.md`），中文在 `locales/zh/` 下。镜像内的相对链接从该文件所在目录解析；从 `locales/zh/docs/` 指向仓库根要写 `../../../`，从 `locales/zh/CONTRIBUTING.md` 要写 `../../`。`docs/readme-intro.md` 与 `docs/selection.md` 会内联进 README，从语言根解析。
- 生成文件（`README.md`、`docs/projects.md`、`docs/rankings.md`、`data/rankings.csv` 及镜像）不得手改；运行 `python scripts/build.py`。
