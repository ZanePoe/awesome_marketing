# Ranking method

The rankings answer one narrow question: how active and visible is the GitHub repository? They do not measure marketing effectiveness, code quality, deliverability, attribution accuracy or fitness for a regulated industry.

## Data source

- GitHub GraphQL API through an authenticated `gh` client.
- Fields: stars, forks, archived/disabled state, license metadata, default branch, head commit date, commits in the last 30 and 90 days, latest release.
- Snapshots are stored in `data/metrics.json`. Reactivating a snapshot does not re-audit features or licenses.
- If a repository disappears, the previous record is carried forward and marked `missing_upstream` instead of silently dropping the row.

## Tiers

1. Commits within the last 90 days.
2. No commits for 91–365 days.
3. No commits for more than 365 days.
4. Archived or historical.

Tiering happens before scoring, so a famous but archived repository cannot outrank an active one.

## Score

Within a tier, the balanced view uses:

- stars: 40%
- commits in the last 90 days: 35%
- recency of the last default-branch commit: 25%

All components are normalized and bounded to 0–100. The star component is logarithmic, so a 100k-star repository does not score ten times a 10k-star repository. Alternate views prioritize stars, 90-day activity or recency alone; they still tier first.

## Known limits

- Stars can be bought, inherited from a fork or inflated by a launch spike.
- Commit counts include documentation and dependency bumps.
- A frozen repository can still be the best tool for a stable job; a very active repository can be a poor fit for regulated data.
- GitHub license detection is a starting point. Composite, source-available and custom licenses were reviewed manually and recorded per project.
- Metrics refreshes are automated; inclusion and boundary decisions are not. The two dates are reported separately.
