# Multichain multisig and governance comparison

✅ Yes · ❌ No in the documented workflow

crossecute has two authorization modes, listed separately. In unsigned mode, destinations authenticate the home-chain owner contract through the messaging provider. In Safe-signed mode, destinations also verify the Safe's signatures. Back to the [overview](https://github.com/crossecute).

| Solution | 1 | 2\* | 3 | 4 | 5\* | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| crossecute (unsigned) | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| crossecute (Safe-signed) | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅[^signed-queue] |
| Safe + Hyperlane ICA | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Safe + Zodiac Bridge | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ |
| Candide | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Standard Safe | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| Chainlink MCMS | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| LayerZero OneSig | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Wormhole MultiGov | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Aave a.DI | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |

1. Execute on multiple chains
2. One signing round for a multichain batch[^signing-round]
3. Signatures are verified on the destination
4. One multisig deployed on a home chain only
5. Rotate signers on one chain to revoke their authority across chains[^signer-rotation]
6. Nested multisig contracts as signers
7. Passkey signers
8. Supports token-voted proposals
9. Automatic destination execution from a home-chain dispatch
10. Cryptographically verified proposal scripts
11. Use the standard Safe app and hosted signature queue

- **crossecute** works with an existing Safe using standard Safe transactions and Safe's hosted queue. In unsigned mode the home Safe can verify passkey signatures, and a DAO governor or its timelock can own the conduit and dispatch operations approved by token holders. Safe-signed mode needs a Safe 1.5.0 home with the Crossecute guard, and verifies signatures from wallet keys and nested Safes on the destination. Automatic execution depends on the delivery route. [SDK guide](https://github.com/crossecute/sdk/blob/main/docs/usage.md) · [Safe queue](https://docs.safe.global/core-api/safe-queue-service-reference) · [Safe passkeys](https://docs.safe.global/sdk/signers/passkeys) · [Safe-signed dispatch](https://github.com/crossecute/protocol/blob/main/docs/safe/safe-signed-dispatch.md) · [Message flow](https://github.com/crossecute/protocol/blob/main/docs/architecture/message-flow.md)
- **Safe + Hyperlane Interchain Accounts (ICA)** lets a home Safe or DAO governor send calls to a remote account. The destination authenticates the Hyperlane message. [Accounts API](https://github.com/hyperlane-xyz/hyperlane-quickstart#accounts-api) · [Router contract](https://github.com/hyperlane-xyz/hyperlane-monorepo/blob/main/solidity/contracts/middleware/InterchainAccountRouter.sol)
- **Safe + Zodiac Bridge** lets a home Safe or DAO governor control a destination Safe through its bridge module. The documented bridge flow includes a destination submission step. [Bridge module](https://github.com/zodiaceco/zodiac-module-bridge#flow)
- **Candide Safe Unified Account** uses AbstractionKit to sign multichain UserOperations. Each destination Safe verifies signatures, including WebAuthn passkeys and other contract signatures. Submission can use a hosted bundler or be done directly. [Passkey signing](https://docs.candide.dev/wallet/plugins/passkeys/) · [Safe Unified Account architecture](https://github.com/candidelabs/safe-4337-multi-chain-signature-module/blob/main/ARCHITECTURE.md) · [Submission options](https://docs.candide.dev/wallet/guides/walkaway-guide/#bundler)
- **Standard Safe** supports nested Safes, passkey owners, and a hosted signature queue. Each chain has its own Safe deployment and approvals, even when the address is shared across chains. [Safe accounts](https://docs.safe.global/advanced/smart-account-overview) · [Multichain deployment](https://docs.safe.global/advanced/smart-account-multi-chain-deployment)
- **Chainlink MCMS** supports nested threshold groups of individual signers. Teams coordinate signing themselves and can add signatures to a proposal file with the SDK. Operators submit execution calls on the target chains. [Signer groups](https://github.com/smartcontractkit/ccip-owner-contracts#manychainmultisig-considerations) · [Signing](https://smartcontractkit.github.io/mcms/usage/signing-proposals/) · [Execution](https://smartcontractkit.github.io/mcms/usage/executing-proposals/)
- **LayerZero OneSig** uses a separate signature collection server in its reference workflow and also documents how to combine signatures locally. An executor submits the signed operation on each target chain. [OneSig protocol](https://github.com/LayerZero-Labs/onesig/blob/main/PROTOCOL.md)
- **Wormhole MultiGov** tallies token votes from multiple chains on a hub and relays approved operations to their destinations. It authenticates dispatches through Wormhole messages. [Proposal flow](https://wormhole.com/docs/products/multigov/concepts/proposal-flow/)
- **Aave a.DI (Aave Delivery Infrastructure)** delivers token-approved Aave Governance proposals across chains. The destination a.DI controller confirms messages using a configurable threshold of approved bridge adapters. The governance payload queues on arrival. On supported destination chains, Aave’s Execution Chain Robot automatically submits the separate execution transaction after the timelock. Aave Seatbelt simulates registered payloads across networks. [a.DI architecture](https://github.com/aave-dao/aave-delivery-infrastructure/blob/main/docs/overview.md) · [Aave proposal lifecycle](https://aave.com/docs/ecosystem/governance#onchain-proposal-lifecycle) · [Execution Chain Robot](https://github.com/aave-dao/aave-robots-list/blob/main/ROBOT_DESCRIPTIONS.md#execution-chain-robot) · [Aave Seatbelt](https://github.com/aave-dao/seatbelt-gov-v3)

[^signing-round]: A signing round is a shared signature collection round for the batch.

[^signer-rotation]: Signer rotation covers authorization of new operations. For crossecute, the check applies to unsigned mode. Safe-signed receivers must apply the authority update. For Zodiac Bridge and Hyperlane, the check applies to calls authorized by the home Safe. A destination Zodiac Safe's independent owners retain their local authority. MultiGov and Aave Governance use token votes. [crossecute authority updates](https://github.com/crossecute/protocol/blob/main/docs/safe/safe-authority-updates.md)

[^signed-queue]: Safe-signed proposals appear in the Safe{Wallet} queue. Owners sign through the SDK command, which shows a destination execution notice that the Safe{Wallet} confirmation screen does not. [Safe Queue guide](https://github.com/crossecute/sdk/blob/main/docs/usage.md#propose-confirm-and-export-through-safe-queue)
