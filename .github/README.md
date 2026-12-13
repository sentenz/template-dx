# CI/CD workflows

The workflows validate this development-experience template without requiring an
application language, deployment cluster, or container registry.

| Workflow | Purpose |
| --- | --- |
| `devcontainer.yml` | Build C++, .NET, Go and Python dev containers independently; never push images. |
| `conftest.yml`, `regal.yml` | Validate repository configuration and lint Rego policies. |
| `semgrep.yml`, `trufflehog.yml` | Static security analysis and Git secret scanning. |
| `trivy.yml` | Filesystem, configuration, license and CycloneDX/SPDX SBOM vulnerability scans. |
| `semantic-release.yml` | Release from main using Conventional Commits and the existing unprefixed semantic-version tag format. |
| `trivy-sbom-sigstore.yml` | Generate, scan, keylessly sign, verify and publish both SBOM formats and their Sigstore bundles for a release tag. |
| `renovate.yml`, `dependabot-automerge.yml` | Maintain dependencies; retain repository and PR verification safeguards. |

## Configuration

- `RENOVATE_TOKEN`: repository-scoped credential for the scheduled Renovate
  workflow; maintenance runs only on the default branch.
- `TRIVY_UPLOAD_SARIF` and `SEMGREP_UPLOAD_SARIF`: repository variables.
  Public repositories upload to GitHub Security by default; set the relevant
  variable to `false` to disable upload. Private repositories must explicitly
  set it to `true` and have code scanning enabled. SARIF reports are retained
  as workflow artifacts for 30 days when generated, independently of upload.
- `RELEASE_TOKEN`: a fine-grained personal access token scoped to this
  repository with Contents, Issues and Pull requests read/write permissions.
  Configure it as an Actions secret before merging. The token owner must be
  allowed to push the release commit and tags under repository rules.
  Semantic-Release uses this credential so GitHub emits native tag-push
  workflow runs; the built-in `GITHUB_TOKEN` suppresses them. Do not add
  `[skip ci]` to the release commit, because that can suppress the tag run.
  The Semantic-Release job instead skips generated release commits via its
  job condition. Other applicable branch checks may run on release commits.
- The SBOM job uses GitHub OIDC and public Sigstore without a signing key;
  do not use public signing for confidential artifacts without reviewing
  disclosure.
- Dependabot auto-merge requires repository auto-merge to be enabled and
  approval permissions to be configured; the existing verified-patch
  restrictions remain in effect.

## Release recovery

For an existing release tag in `MAJOR.MINOR.PATCH` format, run
`gh workflow run trivy-sbom-sigstore.yml --ref <tag>`.
The workflow scans both SBOMs and verifies signatures before publishing
`sbom.cdx.json`, `sbom.spdx.json` and their adjacent
`.sigstore.json` bundles. A tag push waits up to approximately five minutes
for GitHub Release publication before retaining the signed artifacts in the
workflow run instead. If publication occurs later, run the recovery command
above. Re-running publication replaces
the assets for the same tag.

The signature certificate identity is the tag-specific workflow URL
`https://github.com/<owner>/<repo>/.github/workflows/trivy-sbom-sigstore.yml@refs/tags/<tag>`;
the OIDC issuer is `https://token.actions.githubusercontent.com`.

Application-specific Go testing, Kubernetes/Kind deployment, and registry
publishing are deliberately excluded from this language-neutral template.
