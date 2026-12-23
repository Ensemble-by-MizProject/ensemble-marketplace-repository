# Local Test Fixtures (Do Not Publish)

These JSON files are synthetic local test data for `mizproject-web` and must never be pushed to `main`.
In production, CI excludes revoked skills from `catalog.json` before publishing.
These fixtures deliberately include revoked entries so the client-side kill switch can be exercised locally.
