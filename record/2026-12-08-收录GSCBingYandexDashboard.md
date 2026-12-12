# 2026-12-08 收录 GSC · Bing · Yandex Dashboard

- 项目:<https://github.com/chainepic/gsc-bing-yandex-dashboard>
- 分类:SEO 与生成式引擎优化(`seo_geo`),core
- 定位:GSC、Bing Webmaster、Yandex Webmaster 三引擎自托管搜索表现看板
- 许可:MIT(代码)+ Chainepic/产品商标与平台商标除外
- 证据提交:`ae81e4b40a73d704a8195edb51ba070d1527c158`

## 收录理由

单一 SQLite 库接三个官方 webmaster API(可任选 1–3 个),同步 28/56/90 天点击、曝光、排名与查询;提供跨引擎总览、站点周环比、站点详情的 query 涨跌、统一关键词表,以及每日 Markdown/JSON 日报(webhook 或 SMTP),默认 09:00 按所选时区跑。凭证用 APP_SECRET AES-256-GCM 加密存本机 `./data`。

归入 SEO/GEO 而非 analytics:核心数据源与用途都是搜索表现与站点/关键词诊断,不是通用漏斗或广告归因。

## 边界与风险

- 自托管,需 Node.js 20+/pnpm 9+ 或 Docker Compose;迁移/恢复必须使用同一 APP_SECRET,否则旧凭证无法解密。
- GSC 推荐 OAuth(`webmasters.readonly`),服务账号需逐资源加用户;Bing 用 API Key;Yandex 走 OAuth(`webmaster:hostinfo` + `webmaster:verify`)。
- 公网部署需 PANEL_PASSWORD 或反向代理 Basic Auth;未设置时面板对本机/局域网开放。
- v1 不含 GA4、Yandex Metrica、sitemap 提交、多租户与多登录席位;导出与可选 BYOK Report AI 只是辅助。
- 平台 API 配额、限流、数据归属与商标条款各自适用;截图是 example.com 假数据。
- 仓库最后提交 2026-10-12,近 30 天无提交,未独立部署验证。

## 指标

88 stars、14 forks、30 天 0 次提交、90 天 8 次提交,最后提交 2026-10-12;维护分 41.3。GitHub 许可识别为 MIT。

## 校验

`python scripts/refresh_metrics.py` → 49/49;`python scripts/build.py` → 7 个生成文件、49 个项目、2 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 7 个文件一致。英文 `locales/en/entries.json` 已同步,中文回落到 `data/projects.json`。
