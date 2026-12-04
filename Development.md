
### Development

```bash
make test                 # go vet + unit/integration tests
go run ./cmd/improvearr   # backend on :7979
cd web && npm run dev     # UI with hot reload on :5173, proxies /api to :7979
                          # put VITE_API_KEY=<key> in web/.env.local
```

The *Vulnerability scan* workflow runs `govulncheck` and `npm audit` on every push to `main`, on pull requests, and every Monday. It fails when the Go code calls something with a known vulnerability, or when a package bundled into the UI has one. Findings in build tools such as `vite` are listed without failing it. To run the same checks locally:

```bash
go tool govulncheck ./...
cd web && npm audit --omit=dev
```

#### Database changes

The database's layout has a version number (SQLite's `user_version`), and `internal/store/migrate.go` lists the steps that upgrade it, one per version. To change the layout, append a step there (an `ALTER TABLE`, a new index, ...). Never edit a step that has been released, or the schema in `schemaV1`: existing databases have already run them. Each step runs in a transaction with its version number, and improvearr saves a copy of the database before upgrading one.

#### Releasing

1. In new branch from main, move the *Unreleased* entries in [CHANGELOG.md](CHANGELOG.md) under the new version and date. Add links to bottom of CHANGELOG.md.
2. Also update version numbers in `web/package.json` and `package-lock.json`, and merge the branch to `main`.
2. Tag the merge commit and push the tag:
   ```bash
   git checkout main && git pull
   ```
   ```bash
   git tag -a v0.1.1 -m "v0.1.1"
   ```
   ```bash
   git push origin v0.1.1
   ```

The *Release* workflow then runs the tests, builds the binaries with [GoReleaser](https://goreleaser.com) (`.goreleaser.yaml`), publishes the GitHub Release with checksums and build provenance, and pushes the Docker image to `ghcr.io/retalak/improvearr` with the version tags. A tag with a suffix, such as `v0.2.0-rc.1`, is published as a pre-release and doesn't move `latest` or `0.2`. Every push to `main` also publishes the `edge` image.

To try the release build locally without publishing anything: `goreleaser release --snapshot --clean` (archives land in `dist/`).

## Layout

```
cmd/improvearr/        entrypoint
internal/config/       YAML config, per-instance rule overrides, schedule windows
internal/reload/       live config reloads, and saving from the Settings page
internal/settings/     config.yml ⇄ Settings page document (keeps comments, masks secrets)
internal/arr/          Sonarr/Radarr API: parse, profiles, files, push, manual import
internal/download/     qBittorrent + SABnzbd clients, torrent info-hash, path mapping
internal/engine/       evaluation, hold/delay, download → import lifecycle, gates
internal/sources/      Prowlarr poller
internal/tracearr/     Tracearr public API client
internal/store/        SQLite (pure Go, no CGO): releases, upgrade history, blocklist
internal/api/          REST API, autobrr endpoints, embedded UI, login and setup pages
internal/auth/         web UI login, stored hashed in the database
web/                   React + Vite UI (built into internal/web/dist)
```