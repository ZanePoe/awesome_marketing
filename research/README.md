# Research and inclusion decisions

This directory keeps the audit trail behind the catalogue. Generated project pages cite README evidence; this file records why a repository is in scope and what was left out.

## Seed

- User-provided survey of 6,197 starred repositories, filtered by name, description and topics for marketing relevance.
- 243 keyword hits, about 60 valid after removing proxies, models and downloaders; 40 enumerated in the survey.
- Two additional reference repositories: BeatAPI/BeatGEO and yuzushi-dev/hermes-seo.
- First release: all 42 enumerated repositories.

## Decisions

- Skills whose main output is social data (`last30days-skill`, `social-media-research-skills`) are categorised under `social_data`, not `skills`.
- SEO-focused skills (`claude-seo`, `hermes-seo`) are categorised under `seo_geo` so they compare with SEO libraries and GEO tools.
- Publishing tools and extensions (`Postiz`, `AiToEarn`, `MultiPost`) are categorised under `publishing`.
- `OpenMotion` is adjacent creative infrastructure; the full video pipeline belongs to the sibling AI video catalogue.
- `1000UserGuide` is an adjacent channel index, not a growth system.
- Duplicate mall forks, generic CMS/landing-page templates, pure OSINT tools and affiliate/spam tooling are excluded.
- Composite and source-available licenses are retained with explicit verdicts rather than dropped.

## Verification

- One README evidence link per project at a pinned default-branch commit.
- License read from the repository license file; GitHub `NOASSERTION` cases inspected manually.
- No project installed, deployed or run for this release.
- Metrics are refreshed separately and do not re-audit features or licenses.

See `docs/research.md` for the long-form English log and `locales/zh/docs/research.md` for the Chinese mirror.
