# platform-kit

See README.md for what this module is and how to work here.

## Local validation

`.github/workflows/ci.yml` runs the checks on every pull request on GitHub-hosted runners, and `ci-ok` is the one check to wait for. Run `scripts/check.sh` before you push; it runs the same checks locally: `go build`, `go vet`, `go test -race` and golangci-lint v2.11.3, on the Go version in go.mod, then the `ts/edgeauth` checks (`npm ci`, types, a committed `dist` that matches the source, vitest under Node and Bun), so it needs `npm` and `bun`. The tests start a service on ports 8080, 8081 and 9464, so those must be free. There is no `--full` mode. The pull request title must be a conventional commit (`feat:`, `fix:`, `chore:` ...) because release-please reads it; `.github/workflows/pr-title.yml` checks it.

The pre-push hook in `.githooks/pre-push` runs `scripts/check.sh` before every push, and `git push --no-verify` skips it. Claude Code sessions turn the hook on through `.claude/settings.json`; people turn it on once per clone with `git config core.hooksPath .githooks`.
