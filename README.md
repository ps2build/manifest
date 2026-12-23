# manifest

`latest.json` lists the latest release tag, asset URLs and asset SHA-256 hashes of every ps2build component. `ps2build update` reads it instead of querying the GitHub API once per component.

Served at https://raw.githubusercontent.com/ps2build/manifest/main/latest.json

## Updating

`.github/workflows/update.yml` regenerates the file from each component's latest release. It runs on a nightly schedule and when a component's release workflow starts it:

```yaml
- name: Get dispatch token
  id: dispatch-token
  uses: actions/create-github-app-token@f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc # v3.4.0
  with:
    client-id: ${{ vars.DISPATCH_APP_CLIENT_ID }}
    private-key: ${{ secrets.DISPATCH_APP_PRIVATE_KEY }}
    owner: ${{ github.repository_owner }}
    repositories: manifest
    permission-actions: write

- name: Update manifest
  env:
    GH_TOKEN: ${{ steps.dispatch-token.outputs.token }}
  run: gh api repos/ps2build/manifest/actions/workflows/update.yml/dispatches -f ref=main
```

The token comes from a GitHub App that the ps2build organization owns. The App has `Actions: write` and is installed on this repository and on `api-docs`. The organization keeps the App client ID in the `DISPATCH_APP_CLIENT_ID` variable and the App private key in the `DISPATCH_APP_PRIVATE_KEY` secret. Each token is valid for one hour.

To start the workflow from a new component repository, give that repository access to the variable and the secret.
