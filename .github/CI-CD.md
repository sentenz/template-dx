# CI/CD workflows

The DX template validates development tooling rather than deploying an application.
The workflows follow the conventions in [percent](https://github.com/sentenz/percent),
[crypto](https://github.com/sentenz/crypto), and
[template-k8s](https://github.com/sentenz/template-k8s).

## Continuous integration

- Dev Container: builds the C++, .NET, Go and Python configurations without publishing images.
- Conftest and Regal: enforce and lint policies under `tests/policy`.
- Semgrep and TruffleHog: scan source code and Git history.
- Trivy: scans the filesystem, configuration and licenses; generates CycloneDX and SPDX
  SBOMs, retains both as workflow artifacts and scans them for vulnerabilities.

SARIF reports are retained as workflow artifacts for 30 days. Set the repository
Actions variables `TRIVY_UPLOAD_SARIF` and `SEMGREP_UPLOAD_SARIF` to control
GitHub code scanning uploads. Public repositories upload by default unless the
corresponding variable is `false`; private repositories require explicit `true`
and enabled code scanning.
Scanner failures remain blocking independently of these variables.

## Continuous delivery

Semantic-Release runs on `main` using Conventional Commits and the existing
unprefixed `MAJOR.MINOR.PATCH` tag format. Configure the repository Actions
secret `RELEASE_TOKEN` with a repository-scoped fine-grained PAT granting
Contents, Issues and Pull requests read/write access. The identity must be
allowed to push release commits and tags. Native tag pushes invoke
`trivy-sbom-sigstore.yml`; the built-in `GITHUB_TOKEN` suppresses them.
Generated release commits are excluded by a job condition rather than `[skip ci]`.

The SBOM workflow checks the release tag, generates and scans both formats,
signs and verifies them with Sigstore using GitHub OIDC, then attaches the
SBOMs and their adjacent `.sigstore.json` verification bundles to the existing
release. On a tag push it waits approximately five minutes for release
publication, then retains signed files as workflow artifacts if no release exists.
To retry publication, run `gh workflow run trivy-sbom-sigstore.yml --ref <tag>`
with an existing release tag. Public Sigstore exposes signing metadata; review
confidentiality requirements before signing private artifacts.

Release SBOMs describe the checked-out repository, not the contents of built
Dev Container images. Application-specific Go tests, Kubernetes deployment,
and registry publishing are deliberately excluded.

## Dependency automation

Renovate retains its default-branch guard and requires `RENOVATE_TOKEN`.
Dependabot auto-merge retains its verified single-commit patch-only checks
and respects repository auto-merge settings. No signing key is required.
Configure branch protection and required CI checks
separately before enabling auto-merge.
