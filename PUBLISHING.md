# Publishing CeenJs6

The Marketplace identity is `yeceen.ceenjs6`; the display name is `CeenJs6`.
Source: https://github.com/suminwell/CeenJs6-VSCode-Extension.

## Build and verify

Use Node.js 22 or later:

```sh
npm ci
npm test
npm run package
```

Install the resulting VSIX for device acceptance. Protocol regression tests use
simulated CeenJs6 peers; a green build alone does not prove a real-device connection.
## Release numbering

`ceen-version.json` is the source of truth. CEEN release numbers and GitHub tags
use `UPSTREAM.REVISION`, for example `1.0.14.1`, then `1.0.14.2`. After merging
upstream `1.0.15`, the next CEEN release starts at `1.0.15.1`.

For another release on the same upstream baseline:

```sh
npm run release:prepare
```

After merging a newer upstream baseline:

```sh
npm run release:prepare -- 1.0.15
```

Both commands synchronize `ceen-version.json`, `package.json` and
`package-lock.json`. `npm run release:sync` repairs derived metadata after merge
conflicts without incrementing the revision. Compilation, tests and packaging
run `version:check` to reject inconsistent files.

VSCode / VSCE requires a three-component SemVer version in `package.json`.
The Marketplace patch is `upstreamPatch * 1000 + revision`, reserving three
revision digits (1 through 999) per upstream patch:

| CEEN release / GitHub tag | Marketplace manifest version |
| --- | --- |
| 1.0.14.1 | 1.0.14001 |
| 1.0.14.2 | 1.0.14002 |
| 1.0.15.1 | 1.0.15001 |

The four-part release is also stored as `package.json.ceenVersion`; the real
protocol baseline is `package.json.upstreamVersion`. Android handshake version
checks use this baseline, so a large encoded Marketplace patch cannot claim
compatibility with a newer upstream protocol. The hello also includes the
four-part `ceenVersion` as additional metadata.

`npm run package` names the VSIX after the CEEN release, such as
`ceenjs6-1.0.14.1.vsix`; an explicit `--out` is supported for CI. GitHub releases
use `v1.0.14.1`-style tags. Keep the already published `1.0.14` as historical
release metadata; future releases follow this scheme.

## Marketplace authentication

The **Publish CeenJs6** workflow runs in this repository. It uses GitHub OIDC
and Microsoft Entra ID to authenticate as a contributor to the `yeceen`
publisher. No stored PAT is required.

1. Restrict the GitHub environment `marketplace` to the `ceen` branch.
2. Set the environment variables `AZURE_CLIENT_ID` and `AZURE_TENANT_ID` for
   the managed identity that has access to the publisher.
3. Configure a federated credential on that identity with these exact claims.
   - Issuer `https://token.actions.githubusercontent.com`
   - Subject `repo:suminwell@29443185/CeenJs6-VSCode-Extension@1425628197:environment:marketplace`
   - Audience `api://AzureADTokenExchange`

After a repository rename, check the subject prefix with
`gh api repos/suminwell/CeenJs6-VSCode-Extension/actions/oidc/customization/sub`
using the new repository path. Update the federated credential, the workflow's
repository check and the commands below.

## Verify and publish

Start from a reviewed commit that has reached `ceen`. The workflow accepts a
full 40-character commit SHA, checks that it belongs to the branch history,
runs the tests and packages the VSIX. A separate job checks the packaged ID
and version, signs in with OIDC and verifies access to the publisher.

Run the following from this checkout to verify without publishing.

```sh
repo=suminwell/CeenJs6-VSCode-Extension
sha=$(git rev-parse HEAD)
gh workflow run publish-ceenjs6.yml --repo "$repo" --ref ceen -f source_sha="$sha"
```

For an approved release, use the same reviewed SHA and explicitly enable
publication.

```sh
gh workflow run publish-ceenjs6.yml --repo "$repo" --ref ceen -f source_sha="$sha" -F publish=true
```

Check the publish step and the public [Marketplace listing](https://marketplace.visualstudio.com/items?itemName=yeceen.ceenjs6)
before reporting a release. The regular build workflow only produces a tested
VSIX. The local `npm run publish` command requires a separately authenticated
VSCE session. Never commit credentials.
