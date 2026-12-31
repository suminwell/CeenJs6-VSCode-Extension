# Publishing CeenJs6

yeceen independently maintains [CeenJs6](https://github.com/suminwell/CeenJs6-VSCode-Extension)
under the extension ID `yeceen.ceenjs6`.

## Marketplace review

Microsoft [removed the listing on October 22, 2026](https://github.com/microsoft/vsmarketplace/blob/652e2e4afbf7a7cd71af3fc81c86ca1d34de5a1f/RemovedPackages.md#L492)
under the category “Impersonation”. The entry does not specify which elements
triggered the decision. The maintainer requested a review of the original ID on December 31, 2026.
Wait for Marketplace Support to confirm the next steps before publishing.
The verification workflow below leaves `publish` off and uploads no extension
to Marketplace.

When merging upstream changes, check the icon, the publisher name, the short
description and the first paragraph of the packaged README together. Keep the
upstream attribution and license. The CeenJs6 icon in `assets/images/ceenjs6.png`
uses a blue C with an orange run symbol. Historical release `1.0.14.1` still
contains the upstream artwork.

## Build and verify

Use Node.js 22 or later:

```sh
npm ci --ignore-scripts
npm test
npm run package
```

Install the resulting VSIX for device acceptance. Protocol regression tests use
simulated CeenJs6 peers. Check real-device connections separately.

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

**Publish CeenJs6** uses [Marketplace Trusted Publishing](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publish-with-github-actions-and-trusted-publishing).
GitHub Actions exchanges its OIDC identity directly with Marketplace. No Azure
subscription, Azure login or stored PAT is required.

Restrict the GitHub environment `marketplace` to the `ceen` branch. Under
[yeceen publisher settings](https://marketplace.visualstudio.com/manage/publishers/yeceen),
create a **Trusted Publishing** policy with these exact values.

| Setting | Value |
| --- | --- |
| Repository owner | `suminwell` |
| Repository | `CeenJs6-VSCode-Extension` |
| Workflow | `publish-ceenjs6.yml` |
| Environment | `marketplace` |

If the repository, workflow or environment is renamed, update the policy
and the workflow checks together. The workflow uses the VSCE version locked
in the workflow revision. When upgrading VSCE, run the verification below
to check that the non-publishing OIDC exchange is still available.

## Verify and publish

Start from a reviewed commit that has reached `ceen`. The workflow accepts a
full 40-character commit SHA, checks that it belongs to the branch history,
runs the tests and packages the VSIX. A separate job checks the packaged ID
and version. In verification mode it requests a short-lived Marketplace
credential for `yeceen` and discards it without uploading the package.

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
