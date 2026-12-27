# Ensemble Marketplace Repository

Index repository for approved Ensemble `.er` plugins and `SKILL.md` agent skill repositories.

## Directory Layout

Entries are stored one file per submitted repository to avoid PR merge conflicts:

- `entries/plugins/<category>/<github_id>/<owner>--<repo>.json`
  - Allowed categories: `workskin`, `lore`, `export`, `proofing`, `improvements`, `optimizations`
- `entries/skills/<category>/<github_id>/<owner>--<repo>.json`
  - Allowed categories: `craft`, `canon`, `publishing`, `utility`, `lore`
  - Optional canonical `subcategory` field validated by `submit-repo.yml` against the Ensemble 5-category / 18-subcategory taxonomy.

Combined index manifests (`plugins.json`, `repos.json`, and `catalog.json`) are rebuilt automatically by `.github/workflows/build-index.yml` whenever `entries/**` changes on `main`. For approved skill repositories, `catalog.json` (`schemaVersion: 1`) pulls `bundle-manifest.json` and `skills-index.json` from each sealed GitHub Release (allowlisted GitHub hosts only) and preserves `category`, `subcategory`, `fandom`, and `tags` for Ensemble Desktop and the web marketplace.

## Automated Submission Workflow

1. Enable **Settings -> Actions -> General -> Workflow permissions -> Allow GitHub Actions to create and approve pull requests**.
2. Submissions dispatched via `.github/workflows/submit-repo.yml` validate:
   - Public, active, non-archived repository owned by the verified submitter (or an organization).
   - Official Ensemble CI workflow onboarded and passing (`ensemble-plugin-scan-ci@v1` for plugins, `ensemble-skillchecks-ci@v1` for skills).
   - Published GitHub Release with required manifest and audit assets (`plugin-manifest.json`, `behavioral-audit-report.json`, `SHA256SUMS.txt`, and `.er` file for plugins; sealed release tag, `bundle-manifest.json`, and `skills-index.json` for skills).
3. Validated entries are pushed to deterministic branch `submit/<package_type>/<owner>--<repo>` and opened as a Pull Request for maintainer review.
