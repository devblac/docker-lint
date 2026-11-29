# Maintaining docker-lint

## Development

Go 1.22 or later (the `go` directive in `go.mod`).

```bash
go build -o docker-lint ./cmd/docker-lint
go test ./...
go vet ./...
gofmt -l .
```

```
cmd/docker-lint/     CLI entry point
internal/ast/        Dockerfile model
internal/parser/     BuildKit parse result to model
internal/rules/      rule implementations and registry
internal/analyzer/   runs the rules over a Dockerfile
internal/config/     .docker-lint.yaml
internal/files/      path, directory and pattern expansion
internal/formatter/  text, JSON, SARIF and GitHub output
testdata/            fixtures and the real-world corpus
```

### Tests

- Unit tests are table-driven; parser and rule invariants also have property-based tests (gopter).
- `internal/analyzer/detection_test.go` holds one real-world example per rule that the rule must report.
- `testdata/corpus` holds real Dockerfiles with snapshots of their findings, to catch false positives. After
  changing a rule or the parser, regenerate them and review the diff, where every changed line is a finding
  that appeared, disappeared or moved:

  ```bash
  go test ./internal/analyzer -run TestCorpus -update-corpus
  ```

  The sources are listed in `testdata/corpus/SOURCES.md`.

### Adding a rule

1. Implement the `Rule` interface in `internal/rules/`, in the file for its category.
2. Register it in `internal/rules/registry.go`.
3. Add unit tests, an entry in `detection_test.go`, and regenerate the corpus snapshots.
4. Document it in the README's rule table and in `CHANGELOG.md`.

## Releasing

GoReleaser builds a release from a pushed tag as a **draft**, so nothing is public until it is published.

1. Make sure `main` is green. CI also runs `goreleaser release --snapshot --clean` on every pull request.
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD` (the day the tag will be
   pushed), add an empty `## [Unreleased]` above it and update the links at the bottom. Point the
   `docker-lint-docker` hook in `.pre-commit-hooks.yaml` and the version examples in `README.md` at the new
   version. Merge that to `main`. The Release workflow fails if the hook names another version's image.
3. Tag the merge commit and push the tag:

   ```bash
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```

4. The Release workflow runs the tests, takes the release notes from the version's `CHANGELOG.md` section
   (it fails if there is none) and uploads the binaries and `checksums.txt` to a draft release.
5. Review the draft: check its notes, download an archive and verify it against `checksums.txt`. Edit the
   draft itself rather than creating a new release from the tag, then publish it. Tick "Publish this Action
   to the GitHub Marketplace" (categories: Code quality, Security). Do not run `go install ...@vX.Y.Z`
   before publishing: the Go module proxy caches a tag permanently, so it can no longer be moved.
6. Publishing runs two workflows:
   - **Image** pushes `ghcr.io/devblac/docker-lint` for linux/amd64 and linux/arm64.
   - **Version tags** moves `vX` and `vX.Y` to the release when it is the newest in its line. Never push
     those tags by hand.
