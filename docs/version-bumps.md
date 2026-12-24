# Version bumps across crossecute

What to update, and in which repository, when something gets a new version. Versions themselves are not
listed here. Each section says where to read the current one.

- [Order](#order)
- [forge-attest](#forge-attest)
- [protocol](#protocol)
- [sdk](#sdk)
- [Repositories without versions](#repositories-without-versions)
- [Shared tools and dependencies](#shared-tools-and-dependencies)
- [What stays on an old version](#what-stays-on-an-old-version)
- [Check for leftovers](#check-for-leftovers)

## Order

```mermaid
flowchart LR
    FA["forge-attest<br/>vX.Y.Z"] -->|commit pin| SDK["sdk<br/>npm-vX.Y.Z"]
    P["protocol<br/>npm-vX.Y.Z"] -->|exact dependency| SDK
    FA -->|action pin| P
    FA -->|action pin| EX["example repos"]
    SDK -->|install pin| OP["archive operator template<br/>(in sdk)"]
    SDK -->|reference docs| P
```

When several are due, release `forge-attest` and `protocol` first, then `sdk`. The published SDK carries
both pins, so its users get a new `forge-attest` or `protocol` only with the next SDK release.

Merge a PR that pins a commit from its own branch with a merge commit. A squash leaves the pinned commit
off `main`.

## forge-attest

**Bump when** `action.yml`, `attest.sh` or `lib/` changes. Use a minor version when a claim that attested
can now fail, or a default changes, and list those cases first in the release notes.

**Current version:** the latest [release](https://github.com/crossecute/forge-attest/releases).

**Release:** publish a GitHub release on a new `vX.Y.Z` tag. The `major-tag` workflow then moves `v1` to it.
Releases are immutable, and no release may be published on `v1` itself.

**Then update** the commit and the version named beside it:

| Repository | File | What |
| --- | --- | --- |
| `forge-attest` | `README.md` | The action example |
| `sdk` | `ts/src/forgeAttest.ts` | `FORGE_ATTEST_COMMIT` and its comment |
| `sdk` | `docs/forge-attest.md`, `ts/test/safeQueue.test.ts` | The version named in the text |
| `protocol` | `.github/workflows/governance-attest.yml` | The action pin |
| `forge-attest-example-safe-ops` | `.github/workflows/attest.yml` | Two action pins and the verifier checkout |
| `forge-attest-example-safe-ops` | `test/features.sh`, `attest.toml`, `README.md` | The commit, the version and links to versioned docs |
| `forge-attest-example-aave-v4-steward` | `.github/workflows/attest.yml`, `README.md` | Two action pins, the checkout command and the version |

**Check:**

- `sdk`: `forge test`, then `pnpm run test:attest` and `pnpm run test:ts`. If the verdict's JSON changed,
  update `ts/src/forgeAttest.ts` to read it.
- `protocol`: the `governance attest` workflow. Read "Attesting the governance payloads" in
  `contracts/evm/deploy/README.md` against the release notes, since it describes how forge-attest behaves.
- Example repositories: their `attest` workflows.

Then release the [SDK](#sdk).

## protocol

This is the npm package `@crossecute/protocol`. Deployed contracts are not versioned by it.

**Bump when** a file the package ships changes: contracts under `contracts/evm/src` or
`contracts/safe-guard/src`, their ABIs, or `contracts/evm/npm`.

**Current version:** `contracts/evm/npm/package.json`.

**Release:** set the version there and merge. Push the tag `npm-vX.Y.Z` on that commit. The `publish`
workflow stages the package, which goes live after approval in the `npm` environment and on npmjs.com. Then
publish a GitHub release on the tag.

**Then update**, all in `sdk`:

| File | What |
| --- | --- |
| `scripts/sync-protocol.py` | `VERSION`, `REVISION` (the tag's commit) and the comment naming the tag |
| `package.json`, `pnpm-lock.yaml` | The exact `@crossecute/protocol` dependency |
| `ts/src/signedAbi.ts`, `vectors/authority.json`, `vectors/lzoft-protocol.json` | Generated: run `scripts/sync-protocol.py <protocol checkout>` |
| `vectors/evidence.json` | Generated: run `scripts/evidence-vectors.py <protocol checkout>` |
| `test/LzOft.t.sol`, `vectors/lzoft.json` | Only when `scripts/check-lzoft-vectors.py <protocol checkout>` fails with `factory fixture`: set `FACTORY` to the address `LzOftDeploy.predictFactory` returns for treasury `0x7ea5` and the pins in `contracts/evm/deploy/safe-guard.toml`, then run `forge test` to rewrite the vectors |
| `README.md`, `docs/usage.md`, `docs/safe-signed-dispatch.md` | The version named in the text and the install command |
| `docs/layerzero-oft-conduits.md` | The commit in the link to the protocol's spec |
| `ts/test/node/history.ts` | The version in the comment |

The protocol checkout must be at `REVISION` with the package built. `ts/test/protocolRelease.test.ts` fails
while the pins disagree, so a Dependabot PR that moves only `package.json` cannot pass. pnpm refuses a
version published less than a day ago: list it under `minimumReleaseAgeExclude` in `pnpm-workspace.yaml`,
and remove the entry afterwards.

**Check:** the `protocol-pin`, `archive-node` and `fork` jobs in `sdk`. Then release the [SDK](#sdk).

## sdk

This is the npm package `@crossecute/sdk`.

**Bump when** `contracts/`, `ts/src/` or a runtime dependency changes, including the `forge-attest` and
`protocol` pins. Use a minor version when an export, file format or accepted input changes in a way that can
break a caller.

**Current version:** `package.json`.

**Release:** set the version there and merge. Push the tag `npm-vX.Y.Z` on that commit. Publishing works as
it does for `protocol`, and so does the GitHub release.

**Then update**, once the version is live on npm:

| Repository | File | What |
| --- | --- | --- |
| `sdk` | `examples/archive-operator/Dockerfile` | `SDK_VERSION` |
| `sdk` | `examples/archive-operator/compose.yaml` | `SDK_VERSION` and the image tag |
| `sdk` | `examples/archive-operator/README.md` | The pinned version and the install command |
| `protocol` | `docs/naming-spec.md` | The version in the introduction, Part 3 (the SDK's functions) and Part 4 |
| `protocol` | `docs/scripts-spec.md` | The SDK's Foundry scripts |

The operator template waits for npm because CI builds its image from the published package.
`ts/test/archiveOperator.test.ts` checks that its files agree.

The website and the organization profile name no SDK version. They do name the minimum Node.js version, so
see [below](#shared-tools-and-dependencies) if `engines` changes.

## Repositories without versions

| Repository | When it changes |
| --- | --- |
| `forge-attest-example-safe-ops` | A change to `script/` needs a second commit that sets `producer_commit` and the hashes in `attest.toml`. `forge-attest` pins its own commits of this repository in `attest.toml` and `attest.batch.example.toml`. Move those only when the examples should use newer scripts. |
| `forge-attest-example-aave-v4-steward` | A change to `script/` needs a second commit that updates `attest.toml`, `attest.child-a.toml` and `attest.capture.toml`. |
| `openzeppelin-contracts`, `openzeppelin-contracts-upgradeable`, `forge-std`, `policy-engine` | Forks that `protocol` uses as submodules. See the next section. |
| `crossecute.github.io`, `.github` | Nothing depends on a version of these. |
| `research` | Case studies keep the versions they were run with. |

## Shared tools and dependencies

| What | Where |
| --- | --- |
| Foundry | `version:` or `foundry-version:` in the workflows of `protocol`, `sdk` and both example repositories. The default in `forge-attest/action.yml`. `expected_forge_version` in `attest.zeus.toml` (safe-ops), `attest.capture.toml` (Aave), and `attest.capture.example.toml` and `attest.runs.example.toml` (`forge-attest`). Text in `protocol/README.md`, `sdk/docs/development.md`, `sdk/ts/test/node/anvil.ts`, both example READMEs, and `contracts/safe-guard/README.md` and `script/lint.py` in `protocol`. |
| OpenZeppelin | In `protocol`: both submodules, `contracts/evm/foundry.lock`, the peer versions in `contracts/evm/npm/package.json` and `docs/operator-guide.md`. In `sdk`: the peer and dev versions in `package.json` and the install command in `docs/usage.md`. Tag the commit in the crossecute forks first. **This moves deployed addresses**, as the operator guide explains. |
| forge-std | In `protocol`: the submodule, `contracts/evm/foundry.lock` and `docs/operator-guide.md`. Tag the commit in the crossecute fork first. `sdk` and the Aave example pin upstream forge-std separately. |
| Policy engine | In `protocol`: the submodule, `contracts/safe-guard/foundry.lock` and the pins table in `contracts/safe-guard/README.md`. |
| Solidity compiler | `foundry.toml` in each project. In `protocol`, `contracts/evm` and `contracts/safe-guard` use different versions on purpose. **A change to `contracts/evm` moves deployed addresses.** Also update `contracts/evm/npm/README.md`, `contracts/evm/deploy/README.md`, `contracts/safe-guard/README.md`, `docs/safe/safe-guard-design.md` and `sdk/docs/usage.md`. |
| Safe | In `protocol`: the `safe-smart-account` submodule, `contracts/safe-guard/foundry.lock` and the pins table in `contracts/safe-guard/README.md`. A newly supported Safe version also needs its addresses in `sdk/ts/src/safeTx.ts`, `sdk/contracts/CrossecuteScript.sol`, and `safe_hashes.sh`, `normalize.sh` and `multisend-exceptions.json` in `forge-attest/lib`. |
| Node.js minimum | `engines` in `sdk/package.json`, `sdk/README.md`, the operator template's `Dockerfile` and README, `.github/profile/README.md` and `crossecute.github.io/index.html`. |
| Node.js and npm in CI | `node-version` and the pinned npm in the workflows of `protocol` and `sdk`. `@types/node` in `sdk` follows the Node.js major version. |
| pnpm | `packageManager` in `sdk/package.json`. Its minimum Node.js version is in `sdk/docs/development.md`. |
| GitHub Actions | Dependabot opens these PRs in `protocol`, `sdk` and `forge-attest`. Update both example repositories by hand. |

The test workflow in `forge-attest` and the `test` job in the Aave example set no Foundry version, so they
run on the latest stable release.

## What stays on an old version

These record what was true when they were made:

- Dated measurements and validation results, such as `contracts/evm/deploy/CHECKS.md` and `docs/benchmarks/`
  in `protocol`.
- Case studies and their evidence in `research`.
- GitHub release notes.

## Check for leftovers

Run this in an empty directory with the old version and the old commit. For `sdk` and `protocol`, which are
pinned by version, the commit is optional:

```bash
old='1\.2\.3|<old commit>'
for r in .github crossecute.github.io forge-attest forge-attest-example-aave-v4-steward \
  forge-attest-example-safe-ops protocol research sdk; do
  git clone -q --depth 1 "https://github.com/crossecute/$r.git" "$r"
done
rg -n --hidden -g '!.git' -g '!*lock*' "$old" .
```

Update whatever it prints, except [what stays on an old version](#what-stays-on-an-old-version) and matches
for another project's version, such as Safe 1.4.1. If it finds a file these lists miss, add it here.
