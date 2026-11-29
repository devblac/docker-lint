# docker-lint

[![CI](https://img.shields.io/github/actions/workflow/status/devblac/docker-lint/ci.yml?branch=main&logo=github)](https://github.com/devblac/docker-lint/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/devblac/docker-lint?sort=semver)](https://github.com/devblac/docker-lint/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/devblac/docker-lint.svg)](https://pkg.go.dev/github.com/devblac/docker-lint)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

docker-lint checks Dockerfiles for problems that make images larger, slower to build or less secure. It
reads files only and never runs a build. Dockerfiles are parsed with BuildKit, the same parser `docker build`
uses, so heredocs, parser directives and `RUN --mount` are read the way Docker reads them.

```console
$ docker-lint Dockerfile
Dockerfile:1:1: [warning] DKL103: Image 'node' is a large base image for the final image
  Suggestion: Consider using node:*-slim or node:*-alpine for smaller image size
Dockerfile:3:1: [warning] DKL203: COPY/ADD of the whole build context before installing dependencies reruns the install on every source change
  Suggestion: Copy only the dependency manifests first (e.g. package.json and its lock file), install, then copy the rest
Dockerfile:5:1: [warning] DKL301: ENV instruction contains key 'API_TOKEN' which may contain a secret
  Suggestion: Use Docker secrets, build-time secrets (--secret), or runtime environment variables instead
```

It runs as a single static binary, a container image, a GitHub Action or a pre-commit hook, and writes text,
JSON, SARIF or GitHub annotations.

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Rules](#rules)
- [Output formats](#output-formats)
- [GitHub Action](#github-action)
- [Other CI systems](#other-ci-systems)
- [Contributing](#contributing)

## Installation

**Release binaries** for Linux, macOS and Windows on amd64 and arm64 are attached to each
[release](https://github.com/devblac/docker-lint/releases) with a `checksums.txt`:

```bash
VERSION=0.1.2
curl -sSLO "https://github.com/devblac/docker-lint/releases/download/v${VERSION}/docker-lint_${VERSION}_linux_amd64.tar.gz"
curl -sSLO "https://github.com/devblac/docker-lint/releases/download/v${VERSION}/checksums.txt"
sha256sum --check --ignore-missing checksums.txt
tar -xzf "docker-lint_${VERSION}_linux_amd64.tar.gz" docker-lint
sudo mv docker-lint /usr/local/bin/
```

Archives are named `docker-lint_<version>_<os>_<arch>`, with `.zip` for Windows and `.tar.gz` elsewhere.

**Go** 1.22 or later:

```bash
go install github.com/devblac/docker-lint/cmd/docker-lint@latest
```

**Docker**: a 2.5 MB distroless image for linux/amd64 and linux/arm64 that runs as a non-root user:

```bash
docker run --rm -i ghcr.io/devblac/docker-lint:0.1.2 < Dockerfile
docker run --rm -v "$PWD:/work" ghcr.io/devblac/docker-lint:0.1.2 .
```

**pre-commit**: add to `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/devblac/docker-lint
    rev: v0.1.2
    hooks:
      - id: docker-lint          # builds docker-lint with Go
      # - id: docker-lint-docker # runs the container image instead (needs Docker, not Go)
```

Both hooks read the project's `.docker-lint.yaml` and skip Dockerfile templates.

## Usage

```
docker-lint [flags] [path ...]
```

A path can be a file, a directory or a glob pattern:

```bash
docker-lint Dockerfile                  # one file
docker-lint .                           # every Dockerfile in the repository
docker-lint 'services/**/Dockerfile'    # a pattern; quote it so every shell passes it unchanged
docker-lint < Dockerfile                # standard input, also with -
```

Directories are searched recursively for `Dockerfile`, `Containerfile`, `Dockerfile.*` and `*.Dockerfile`.
`.git` and `node_modules` are skipped, and so are templates, backups and docs such as `Dockerfile.j2`,
`Dockerfile.template` or `Dockerfile.bak`; name one explicitly to lint it. A directory or pattern that matches
no Dockerfile is an error, so a CI job cannot pass without linting anything.

| Flag | Description |
|------|-------------|
| `-f`, `--format <fmt>` | Output format: `text` (default), `json`, `sarif` or `github` |
| `-j`, `--json` | Same as `--format json` |
| `-s`, `--strict` | Fail on warnings as well as errors |
| `-q`, `--quiet` | Hide informational findings |
| `--ignore <ids>` | Comma-separated rule IDs to skip |
| `-c`, `--config <file>` | Configuration file (default: the nearest `.docker-lint.yaml`) |
| `--no-config` | Do not read a configuration file |
| `--rules` | List the rules |
| `-v`, `--version` | Print the version |
| `-h`, `--help` | Print help |

Flags may come before or after the paths. Use `--` before a path that starts with `-`.

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | No errors (warnings are allowed unless `--strict` is set) |
| 1 | Errors found, or warnings with `--strict` |
| 2 | Invalid arguments or configuration, or a file that cannot be read or parsed |

When several files are linted, a file that cannot be read or parsed is reported, the rest are still linted,
and the exit code is 2.

## Configuration

docker-lint reads `.docker-lint.yaml` (or `.docker-lint.yml`) from the current directory or the nearest parent
directory, up to the repository root:

```yaml
ignore:              # rules that are never reported
  - DKL103

severity:            # error, warning, info, or off to disable the rule
  DKL303: error
  DKL404: off

strict: true         # same as --strict
quiet: false         # same as --quiet

exclude:             # files skipped when a directory or pattern is expanded
  - vendor           # without a slash: a file or directory name anywhere, as in .gitignore
  - "examples/**"    # relative to this file's directory
```

Command-line flags take precedence: `--strict=false` overrides `strict: true`, and `--ignore` adds to the
ignored rules. Unknown keys and invalid severities are errors, so a typo cannot silently disable a setting.
A file named on the command line is linted even if it matches `exclude`.

To skip a rule on a single instruction, put a comment on the line above it:

```dockerfile
# docker-lint ignore: DKL102
FROM ubuntu:latest
```

## Rules

Rule IDs are grouped by category: `DKL0xx` structure, `DKL1xx` base images, `DKL2xx` layers, `DKL3xx`
security and `DKL4xx` best practices.

| ID | Default | Checks for |
|----|---------|------------|
| DKL001 | error | An instruction other than `ARG` before the first `FROM`, which Docker refuses to build |
| DKL101 | warning | A base image without a tag |
| DKL102 | warning | A base image tagged `latest` |
| DKL103 | warning | A large base image (such as `ubuntu` or `node`) in the final stage, where a slim or alpine variant exists |
| DKL201 | warning | A package install that leaves the package manager's cache in the layer. `apt-get dist-clean`, `PIP_NO_CACHE_DIR` and cache mounts count as cleaning it |
| DKL202 | info | Consecutive `RUN` instructions that could be one layer |
| DKL203 | warning | Source files copied before dependencies are installed, which reruns the install on every change. Copying only the manifests (`package.json`, `go.mod`, `requirements.txt`, ...) first is fine |
| DKL204 | warning | A package index update without an install in the same `RUN` |
| DKL301 | warning | An `ENV` whose name suggests a secret. The value is never printed |
| DKL302 | warning | An `ARG` whose name suggests a secret |
| DKL303 | warning | A final stage that runs as root. Build stages are not checked |
| DKL304 | warning | `ADD` of a URL without `--checksum`. Git repositories are allowed |
| DKL305 | warning | `ADD` of a local file that is not an archive, where `COPY` is enough |
| DKL401 | warning | More than one `CMD` in a stage; only the last one applies |
| DKL402 | warning | More than one `ENTRYPOINT` in a stage; only the last one applies |
| DKL403 | warning | A relative `WORKDIR` path |
| DKL404 | info | No `HEALTHCHECK`. Kubernetes ignores it in favor of its own probes; disable the rule there |
| DKL405 | info | A wildcard in a `COPY` or `ADD` source, other than one that selects only dependency manifests |

Versions before v0.1.1 used `DLxxxx` IDs, which clash with [hadolint](https://github.com/hadolint/hadolint)'s.
They are no longer accepted; passing one to `--ignore` prints its replacement, and the
[changelog](CHANGELOG.md) has the full mapping.

## Output formats

**text** is the default, shown above.

**json** prints one object per file, or an array of them when several files are linted:

```json
{
  "file": "Dockerfile",
  "findings": [
    {
      "rule_id": "DKL102",
      "severity": "warning",
      "line": 1,
      "column": 1,
      "message": "Using 'latest' tag for image 'ubuntu' is not recommended",
      "suggestion": "Pin to a specific version like 'ubuntu:<version>' for reproducible builds"
    }
  ],
  "summary": { "total": 1, "errors": 0, "warnings": 1, "info": 0 }
}
```

**sarif** writes [SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) with the
metadata of every rule, for GitHub code scanning and other dashboards.

**github** prints workflow commands that GitHub shows as annotations on the pull request diff. Unlike code
scanning, they need no GitHub Advanced Security on private repositories.

## GitHub Action

The action downloads a release binary, verifies its checksum, lints and annotates the pull request:

```yaml
- uses: actions/checkout@v7
- uses: devblac/docker-lint@v0.1.2
```

To also send the findings to the repository's Security tab:

```yaml
permissions:
  contents: read
  security-events: write

steps:
  - uses: actions/checkout@v7
  - uses: devblac/docker-lint@v0.1.2
    with:
      dockerfile: |
        Dockerfile
        services/**/Dockerfile
      strict: true
      upload-sarif: true
```

| Input | Default | Description |
|-------|---------|-------------|
| `dockerfile` | `Dockerfile` | Files, directories or patterns to lint, one per line |
| `config` | | Configuration file (default: `.docker-lint.yaml` at the repository root, if present) |
| `version` | the action's tag | docker-lint release to install: a tag such as `v0.1.2`, a line such as `v0`, or `latest` |
| `format` | `github` | Log output: `github`, `text`, `json` or `sarif` |
| `strict` | `false` | Fail on warnings as well as errors |
| `quiet` | `false` | Hide informational findings |
| `ignore` | | Comma-separated rule IDs to skip |
| `sarif-file` | | Also write a SARIF report to this path (`docker-lint.sarif` when uploading) |
| `upload-sarif` | `false` | Upload the SARIF report to code scanning |
| `github-token` | `github.token` | Token used to download the release |

| Output | Description |
|--------|-------------|
| `exit-code` | docker-lint's exit code |
| `sarif-file` | Path of the SARIF report, if one was written |

The action's tag selects the linter version: `@v0.1.2` installs docker-lint 0.1.2, and `@v0` or `@v0.1`
install the newest release in that line. A floating tag picks up new rules, which can fail a build that passed
before. If you pin the action to a commit SHA, set `version` too; otherwise it installs the latest release.

The step fails with docker-lint's exit code. The SARIF report is still written and uploaded when it does.

## Other CI systems

Install a release binary as shown above, or use `go install`, then run docker-lint like any other command.
In GitLab CI, for example:

```yaml
docker-lint:
  image: golang:1.22
  script:
    - go install github.com/devblac/docker-lint/cmd/docker-lint@v0.1.2
    - docker-lint --strict .
```

The container image has no shell, so it suits `docker run` but not CI systems that run scripts inside the
job's image.

## Contributing

docker-lint does not accept pull requests. Bug reports and suggestions are welcome as
[issues](https://github.com/devblac/docker-lint/issues).

## License

[MIT](LICENSE)
