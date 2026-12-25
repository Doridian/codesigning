# codesigning

Reusable GitHub Actions workflows that sign release builds.

## Windows

[`windows.yml`](.github/workflows/windows.yml) signs with Azure Artifact
Signing. There are no stored secrets: the job exchanges GitHub's OIDC token for
an Azure one, and Azure trusts only listed repositories' `signing` environment.

```yaml
  sign:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: windows
    permissions:
      contents: read
      id-token: write
    uses: Doridian/codesigning/.github/workflows/windows.yml@<commit SHA>
    with:
      artifact: name-of-the-artifact
```

The signed files replace the artifact. Whatever publishes it must need `sign`,
and so must run after it; any other job that downloads the artifact should be
in `sign`'s `needs`.

A repository needs:

- a `signing` environment that only `v*` tags can deploy to, with a required
  reviewer
- a ruleset letting only admins create, move or delete `v*` tags
- a federated credential on the Azure managed identity, with the subject
  `repo:OWNER@OWNER_ID/REPO@REPO_ID:environment:signing`
