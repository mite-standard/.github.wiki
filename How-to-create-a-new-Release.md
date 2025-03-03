This is a protocol on how to create a new release for `mite_data` and deploy it on `mite_web`

## Step-by-step guide

- Announce downtime of webpage in the [Discussions](https://github.com/orgs/mite-standard/discussions/5).
- Create a new release branch following semantic versioning (every release is a "minor" version).
- From reviewed submissions, create new MITE entries (if necessary, replacing the `pending` tag with `active` and `MITE9999999` with incremental count).
- Bump version in `pyproject.toml`, add to `CHANGELOG.md`.
- Create pull request into `main` using the CHANGELOG for the current release as commit message. Request a review. The CI/CD pipeline must pass.
- Once approved, merge into main.
- Create a new Release -> webhook pulls data to Zenodo.
- Rebuild the MITE web app (`docker-compose stop` -> `docker-compose build --no-cache` -> `docker-compose up -d`). The newest release of `mite_data` is automatically pulled from Zenodo.