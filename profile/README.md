<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/crossecute/.github/main/brand/crossecute-icon-black.png">
  <img src="https://raw.githubusercontent.com/crossecute/.github/main/brand/crossecute-icon-white.png" alt="crossecute logo" width="120">
</picture>

# Approve on one chain. Execute on many.

Run upgrades and other admin tasks across chains from one wallet, Safe, or DAO,<br>without deploying a multisig on every chain.

**Status:** pre-production. Nothing is deployed to mainnet, and the contracts have not had a formal audit.<br>See [what is still open](https://github.com/crossecute/protocol/blob/main/docs/todo.md) before mainnet.

[![Protocol tests](https://github.com/crossecute/protocol/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/crossecute/protocol/actions/workflows/test.yml)
[![SDK on npm](https://img.shields.io/npm/v/%40crossecute%2Fsdk?label=%40crossecute%2Fsdk)](https://www.npmjs.com/package/@crossecute/sdk)
[![Forge Attest](https://github.com/crossecute/forge-attest/actions/workflows/attest.yml/badge.svg)](https://github.com/crossecute/forge-attest)

**Read:** [The story behind Crossecute](https://pegahcarter.github.io/carter/articles/crossecute-story/) · [What changed when I let AI write all the code](https://pegahcarter.github.io/carter/articles/letting-ai-write-all-the-code/)

[Try it](#try-it-without-a-wallet) · [Real transactions](#checked-against-real-transactions) · [Comparison](#how-it-compares) · [Engineering](#under-the-hood)

### Works with your Safe

<a href="https://safe.global"><img src="https://github.com/safe-fndn.png?size=160" alt="Safe" width="72" height="72"></a>

Keep your signers and your Safe{Wallet} queue.

### Delivered by the provider you choose

<table>
  <tr>
    <td align="center" width="140"><a href="https://chain.link/cross-chain"><img src="https://github.com/smartcontractkit.png?size=128" alt="" width="56" height="56"><br><sub><b>Chainlink CCIP</b></sub></a></td>
    <td align="center" width="140"><a href="https://layerzero.network"><img src="https://github.com/LayerZero-Labs.png?size=128" alt="" width="56" height="56"><br><sub><b>LayerZero</b></sub></a></td>
    <td align="center" width="140"><a href="https://hyperlane.xyz"><img src="https://github.com/hyperlane-xyz.png?size=128" alt="" width="56" height="56"><br><sub><b>Hyperlane</b></sub></a></td>
    <td align="center" width="140"><a href="https://wormhole.com"><img src="https://github.com/wormhole-foundation.png?size=128" alt="" width="56" height="56"><br><sub><b>Wormhole</b></sub></a></td>
    <td align="center" width="140"><a href="https://optimism.io"><img src="https://github.com/ethereum-optimism.png?size=128" alt="" width="56" height="56"><br><sub><b>OP Stack</b></sub></a></td>
  </tr>
</table>

<sub>Chain coverage differs by provider. <a href="https://github.com/crossecute/protocol/blob/main/docs/operator-guide.md#message-providers">Trust assumptions for each</a></sub>

</div>

## How it works

```mermaid
flowchart TD
    SDK["SDK<br/>prepares"] --> Attest["Forge Attest<br/>verifies"] --> Safe["Safe<br/>approves"]
    Safe --> Provider["Provider<br/>delivers"]
    Provider --> A["Chain A<br/>executes"]
    Provider --> B["Chain B<br/>executes"]
```

| Repository | What it does |
| --- | --- |
| [**SDK**](https://github.com/crossecute/sdk) | Simulates your calls on each destination and prepares one Safe transaction to review. |
| [**Forge Attest**](https://github.com/crossecute/forge-attest) | Reruns the proposal script and checks that its output matches the exact Safe transaction you are asked to sign. |
| [**Protocol**](https://github.com/crossecute/protocol) | Sends instructions from your home chain and runs them on the destination chains. |

## Try it without a wallet

Check a sample Safe transaction against its plan. This runs locally, with no wallet or RPC, on Node.js 22.12 or later.

```bash
npm install @crossecute/sdk
sample=https://raw.githubusercontent.com/crossecute/sdk/main/examples/verify-safe-tx
curl -fsSLO "$sample/plan.json"
curl -fsSLO "$sample/safe-tx.json"
npm exec -- crossecute check plan.json safe-tx.json
```

The output lists each destination call and the hash to sign:

```text
  chain 10: bootstrap with 1 call(s) to 0x000000000000000000000000000000000000bEEF
  chain 10: message with 1 call(s) to 0x000000000000000000000000000000000000bEEF
Safe transaction at nonce 9 through MultiSendCallOnly
  safeTxHash:   0xfcd7d9a68b91d087117afdaeba293d343e2989dd8a94c98afa340113e2c88a90
```

[Build your own with Foundry →](https://github.com/crossecute/sdk/blob/main/docs/usage.md#foundry)

## Checked against real transactions

Forge Attest checks that the queued transaction is exactly what the reviewed script produces. A signer cannot verify that by eye.

| Case study | Result |
| --- | --- |
| [**Aave v4 Risk Council**](https://github.com/crossecute/forge-attest-example-aave-v4-steward) | Rebuilt the executed two-call transaction at Ethereum Safe nonce 447 from a Foundry script, with both child Safe approvals. |
| [**Frax Aurora OFT operations**](https://github.com/crossecute/research/blob/main/case-studies/frax/Frax_Forge_Attest_Case_Study.md) | Reproduced and hash-verified 5 batches (30 calls) in one 69-second CI run. |

<sub>These are our own studies of Aave and Frax operations, not endorsements by either.</sub>

## How it compares

✅ Yes · ❌ No in the documented workflow

| Solution | One signing round[^signing-round] | Destination checks signatures | Multisig on home chain only | Signer rotation on one chain applies everywhere[^signer-rotation] | Verified proposal scripts |
| --- | :---: | :---: | :---: | :---: | :---: |
| **crossecute** (unsigned) | ✅ | ❌ | ✅ | ✅ | ✅ |
| **crossecute** (Safe-signed) | ✅ | ✅ | ✅ | ❌ | ✅ |
| Safe + Hyperlane ICA | ✅ | ❌ | ✅ | ✅ | ❌ |
| Safe + Zodiac Bridge | ✅ | ❌ | ❌ | ✅ | ❌ |
| Candide | ✅ | ✅ | ❌ | ❌ | ❌ |
| Standard Safe | ❌ | ✅ | ❌ | ❌ | ❌ |
| Chainlink MCMS | ✅ | ✅ | ❌ | ❌ | ❌ |
| LayerZero OneSig | ✅ | ✅ | ❌ | ❌ | ❌ |

[**Full comparison: 11 capabilities, with token governance tools and sources →**](https://github.com/crossecute/.github/blob/main/profile/comparison.md)

[^signing-round]: A signing round is a shared signature collection round for the batch.

[^signer-rotation]: Covers authorization of new operations. Safe-signed receivers must first apply an authority update. For Zodiac Bridge and Hyperlane, it covers calls authorized by the home Safe, and a destination Zodiac Safe's independent owners keep their local authority.

## Under the hood

- **Provider bindings:** six native bindings plus a LayerZero OFT route, held to written specifications ([providers](https://github.com/crossecute/protocol/blob/main/docs/providers/provider-spec.md), [OFT](https://github.com/crossecute/protocol/blob/main/docs/providers/layerzero-oft-spec.md)).
- **Two authorization modes:** destinations trust the authenticated home contract, or verify the Safe quorum themselves, including nested Safes.
- **Testing:** more than 1,600 Foundry tests across the protocol and Safe guard run in [CI](https://github.com/crossecute/protocol/actions/workflows/test.yml), including invariant tests.
- **Design reading:** [message flow](https://github.com/crossecute/protocol/blob/main/docs/architecture/message-flow.md), [Safe-signed dispatch](https://github.com/crossecute/protocol/blob/main/docs/safe/safe-signed-dispatch.md), [authority updates](https://github.com/crossecute/protocol/blob/main/docs/safe/safe-authority-updates.md), and [gas measurements](https://github.com/crossecute/protocol/blob/main/docs/benchmarks/safe-signed-dispatch-measurements.md).

Built by [Carter Carlson](https://github.com/pegahcarter).

---

<sub>SAFE{CORE}® and SAFE{WALLET}®, and the Safe logos are trademarks or registered trademarks of Safe Ecosystem Foundation. Other names and logos belong to their owners. They show what the code integrates with and imply no partnership or endorsement.</sub>
