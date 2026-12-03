# setup-mkcert

Composite GitHub Action, all logic in `action.yml` (one bash step). `.github/workflows/test.yml` runs it on Linux and
macOS runners and fetches a mkcert-signed `https://localhost` with and without `--cacert`.

- mkcert is pinned to one release; the per-platform SHA-256 table in `action.yml` is the only source of trust.
  Bumping mkcert: download every binary, `shasum -a 256`, update version + table together.
- Releases: semver tags (`v1.2.3`) plus a moving major tag (`v1`) force-updated to the latest release.
- No `apt-get update` / Homebrew: the action exists to stay fast on fresh runners.
