# Research log

## Scope of the first release

The seed was a user-provided survey of the account's 6,197 starred repositories, filtered by name, description and topics for marketing relevance. The survey reported 243 keyword hits, about 60 valid after removing proxies, models and downloaders, and enumerated 40 of them:

- 10 marketing agent Skills
- 9 MCP or social-data tools
- 21 marketing systems

Two repositories were supplied explicitly as references: BeatAPI/BeatGEO and yuzushi-dev/hermes-seo. All 42 enumerated repositories exist and are included.

The survey said 18 Skills and 12 MCPs were valid but listed only 10 and 9. The catalogue does not invent the missing entries; future additions can fill them with evidence.

## Inclusion rules

A repository is included when at least one of these is true:

- It is an installable marketing Skill or agent workflow.
- It provides social, search or competitor data to an agent through MCP, CLI or API.
- It schedules, publishes or distributes content.
- It implements SEO/GEO analysis or indexing.
- It is a self-hostable CRM, lifecycle email, analytics, attribution or commerce system used by marketing teams.
- It is a channel index or playbook that directly supports acquisition.

A repository is excluded when it is only a hosted service without inspectable source, a generic CMS or landing-page boilerplate, a duplicate mall fork, a pure OSINT utility, or affiliate/spam tooling.

## Category decisions

- `claude-seo` and `hermes-seo` are Skills, but their primary job is SEO; they live in `seo_geo` so SEO tools are compared together.
- `last30days-skill` and `social-media-research-skills` are Skills, but their output is market/social data; they live in `social_data`.
- `Postiz`, `AiToEarn` and `MultiPost` are systems or extensions, but their primary job is publishing; they live in `publishing`.
- `Pimcore` is commerce infrastructure but also PIM/MDM/DAM; it lives in `commerce` as the closest marketing job.
- `OpenMotion` is an adjacent creative workbench; the full video pipeline belongs to the sibling AI video catalogue.
- `1000UserGuide` is a channel index, so its scope is `adjacent` and its category is `resources`.

## Verification method

For every entry:

- Pinned default-branch commit and README path.
- One evidence link to the README at that commit.
- License read from the repository license file; GitHub `NOASSERTION` cases were inspected manually.
- Star and commit metrics collected separately by `scripts/refresh_metrics.py`.

No project was installed, deployed or run for this release. Product claims such as growth, conversion lift, indexing time or AI-citation coverage are recorded as vendor or author claims, not verified results.

## License notes that affect inclusion

- `twentyhq/twenty`, `dubinc/dub.link` and `beikeshop/beikeshop` have composite or custom terms; they are included with a `custom` license status.
- `pimcore/pimcore` uses the Pimcore Open Core License, which is source-available rather than OSI open source.
- `ALwrity/ALwrity` and `naxiaoduo/1000UserGuide` show license badges in the README but have no LICENSE file; both are marked `unverified`.

## Exclusions from the survey

The survey also matched generic e-commerce systems (`mall`, `mall4j`, `likeshop`, `django-oscar`), CMS/site builders (`microweber`, `landing-page-boilerplate`) and OSINT tools (`sherlock`, `social-analyzer`). These are out of scope for the first release because they either duplicate an included commerce category, are generic web infrastructure, or are surveillance tooling rather than marketing operations.
