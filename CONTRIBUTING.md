# Contributing guide

Submissions of marketing Skills, social-data MCPs, publishing tools, SEO/GEO systems, CRMs, analytics, commerce infrastructure and channel playbooks are welcome.

1. Edit `data/projects.json`; do not edit generated README or ranking files by hand.
2. Provide the canonical GitHub repository, one primary category, purpose, limitations, and README evidence at a pinned commit.
3. State the license verdict: verified open license, composite/conditional, source-available or unverified. Check `LICENSE`, `NOTICE` and the separate terms of data sources, fonts, media and hosted services.
4. Keep the distinction between a Skill, an MCP/CLI, a publishing tool, a system and a reference index explicit.
5. Do not present vendor benchmarks, growth claims, indexing times or AI-citation results as independently tested conclusions.
6. Scraping, publishing and email entries must retain platform-terms, privacy, anti-spam and content-rights boundaries.
7. After adding a project, run:

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

Do not commit API keys, scraped private data, customer lists, personal data or unauthorized assets. Change records go under `record/` as `YYYY-MM-DD-<topic>.md`, in the language used at verification time.

## Languages

- `data/projects.json` is the canonical reviewed wording in Chinese; a fact changes there once.
- English wording lives in `locales/en/entries.json` (`name`, `description`, `boundary`, `license_label`, `license_note`) and `locales/en/ui.json`; Chinese UI wording lives in `locales/zh/ui.json`, while Chinese entries fall back to `data/projects.json`.
- The first release ships English and Simplified Chinese. Additional locales are welcome: add `locales/<lang>/{ui.json,entries.json}` plus the static documents under the same relative paths, then extend `MIRRORED` in `scripts/build.py`.
- Static prose: English lives at the repository root (`docs/`, `CONTRIBUTING.md`), Chinese under `locales/zh/`. Relative links inside a mirror resolve from that file's own directory; links from `locales/zh/docs/` to the repository root are written as `../../../`, and from `locales/zh/CONTRIBUTING.md` as `../../`. `docs/readme-intro.md` and `docs/selection.md` are inlined into the README and resolve from the locale root.
- Generated files (`README.md`, `docs/projects.md`, `docs/rankings.md`, `data/rankings.csv` and their mirrors) are never edited by hand; run `python scripts/build.py`.
