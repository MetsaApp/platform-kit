# platform-kit

See README.md for what this module is and how to work here.

## CI

CI runs on GitHub Actions: `.github/workflows/ci.yml` runs the checks on every pull request on GitHub-hosted runners, and `ci-ok` is the one check to wait for. It runs `go build`, `go vet`, `go test -race` and golangci-lint v2.11.3 on the Go version in go.mod, then the `ts/edgeauth` checks (`npm ci`, types, a committed `dist` that matches the source, vitest under Node and Bun). The tests start a service on ports 8080, 8081 and 9464. The pull request title must be a conventional commit (`feat:`, `fix:`, `chore:` ...) because release-please reads it; `.github/workflows/pr-title.yml` checks it.
