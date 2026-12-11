# Development and releases

## Pull requests

Every change goes through a pull request on `main`, **squash-merged**: the pull request becomes one commit, and its
title becomes the commit message. So:

- give the pull request a **clear title**, saying what changes;
- add a **label**: `enhancement`, `bug`, `documentation`, ... The release notes are grouped by label.

Commit messages inside a branch can be anything: only the pull request title stays.

## Checks

Every pull request runs these checks (`.github/workflows/`), whatever files it changes:

| Check | What | Run it locally |
|---|---|---|
| `shellcheck` | `bash -n` and ShellCheck on every `*.sh` | `shellcheck *.sh` |
| `ruff` | Ruff lint and format check on `*.py` (settings in `ruff.toml`) | `ruff check . && ruff format --check .` (fix the format: `ruff format .`) |
| `actionlint` | The workflows, with ShellCheck on their `run:` scripts | `actionlint` |
| `gitleaks` | Secrets in the `*.example` templates, in every commit of the pull request (rules: gitleaks' defaults + `.gitleaks.toml`) | `gitleaks git --log-opts="origin/main..HEAD -- *.example"` |

Each tool runs from its official Docker image, pinned to an exact version, so the same version can be run
locally, e.g. `docker run --rm -v "$PWD":/mnt -w /mnt koalaman/shellcheck:v0.12.0 *.sh`.

To silence a false positive:

- ShellCheck: `# shellcheck disable=SCxxxx  # reason` on the line above the command. It covers only the first
  command of a line like `a; b || c`: for those, put it above the function;
- Ruff: `# noqa: <rule>` at the end of the line;
- gitleaks: `# gitleaks:allow` at the end of the line.

**Templates and secrets:** in a `*.example` file, a variable whose name contains `SECRET`, `PASSWORD`, `TOKEN`,
`API_KEY`, `PRIVATE_KEY` or `CREDENTIAL` must stay empty or hold a `<placeholder>`. A secret added and removed in a
later commit of the same pull request still fails: it would stay in the history.

## Automated maintenance

- **Pinned versions** (Mondays 06:00 UTC, or by hand): compares the image versions of the templates and of the CI
  tools with their latest releases, and keeps one issue open while any is behind. A new pinned image must be added
  to the `pins` list of `.github/workflows/pinned-versions.yml`.
- **Dependabot** (weekly): opens a pull request when a GitHub Action used by the workflows gets a new major version.

## Releases

Releases are made by hand: **Actions → Release → Run workflow**, on `main`, choosing the bump:

| Bump | When | From v1.1.0 |
|---|---|---|
| `patch` | Fixes only | v1.1.1 |
| `minor` | New features | v1.2.0 |
| `major` | Breaking changes (e.g. a config variable renamed or removed) | v2.0.0 |

The workflow tags `main` with the next version and publishes a GitHub release listing the pull requests merged
since the last tag, grouped by label (`.github/release.yml`). Tick **Dry run** to preview the version and the
notes first. It refuses to run on another branch, or when `main` has nothing new since the last tag.

The versions do not depend on commit messages: the bump is chosen when releasing.
