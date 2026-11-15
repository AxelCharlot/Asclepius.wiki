# Releases

## Steps for a release

1. Set the version in `api/app/__init__.py` and `web/package.json`.
2. Add a section `## [X.Y.Z] — YYYY-MM-DD` to `CHANGELOG.md`.
3. Commit with the message `release X.Y.Z`.
4. Create the tag `vX.Y.Z` and push it.

## The pipeline

Only a tag `vX.Y.Z` starts the pipeline. A push to a branch starts nothing.

| Stage | Jobs |
|---|---|
| test | API tests, web tests, version check (tag, code and changelog). |
| build | kaniko builds the image `ci:<short sha>`. |
| e2e | Playwright tests the image. |
| release | The image becomes `:vX.Y.Z` and `:latest`. A GitLab release gets the changelog section. |

The pipeline never deploys. Watchtower or a manual pull updates the homelab.

The registry deletes the old images each week. It keeps the 10 most recent tags.
