| ACP | TBD |
| :--- | :--- |
| **Title** | Delegator Reward Splitting |
| **Author(s)** | Gergely Lovas ([@gergelylovas](https://github.com/gergelylovas)) |
| **Status** | Proposed |
| **Track** | Standards |

## Abstract

This proposal introduces a new P-Chain transaction type, `AddRewardSplitDelegatorTx`, that lets a Primary Network delegator name up to four reward recipients and the ratio in which the delegation reward is divided among them. The split is fixed when the delegation is created and is applied by the P-Chain itself when the delegation ends, so no recipient ever has custody of another recipient's portion. The staked principal is unaffected and is returned exactly as it is today.

The primary goal is to give wallets, dapps and other integrators a trustless way to earn a share of the rewards they help generate, creating an economic incentive to support native Avalanche staking. The same mechanism lets a delegator divide rewards among their own addresses, for example between a cold wallet and a spending wallet.

`AddPermissionlessDelegatorTx` is unchanged and remains valid.

## Motivation

### Native staking has almost no third-party support

Delegating on the Primary Network requires a wallet that can build and sign P-Chain transactions. Core is currently the only widely used wallet that offers this end to end; third-party wallets and dapps generally do not. Supporting the P-Chain is real work for an integrator: a separate transaction format, UTXO handling, cross-chain transfers and validator selection UX.

Today there is no good way for an integrator to be paid for that work. `AddPermissionlessDelegatorTx` has a single `DelegationRewardsOwner`, and the P-Chain has no programmability that could divide a reward after it is paid. An integrator that wants to share in the reward is left with two options, both poor:

- **Take custody of the reward and re-split it.** The integrator sets itself as `DelegationRewardsOwner`, receives the full reward and forwards the user's portion. The user must trust the integrator with their entire reward, and the integrator takes on custody of user funds. Depending on the jurisdiction, this may also create tax, reporting or regulatory obligations for the integrator.
- **Charge a fee up front from the principal.** This is what Core does today for its "fast stake" feature: the delegation transaction includes an extra output that pays a share of the *estimated* reward to an escrow address. This has three problems:
  - **The fee is taken before any reward exists.** If the validator misses its uptime requirement, the user has paid for a delegation that earned nothing, and the integrator has to operate a refund process.
  - **The user needs funds beyond the stake.** Someone holding only the minimum delegation amount cannot pay the fee and still delegate.
  - **Escrow addresses cannot safely be reused.** Signing a refund or withdrawal reveals the escrow address's public key, leaving any other funds held there exposed to a future post-quantum attack. Avoiding this requires a new escrow address for every delegation, with the key management and monitoring that entails.

By contrast, liquid staking protocols on the C-Chain can encode a protocol fee in a smart contract, which makes them straightforward to integrate and monetize. The result is that integrators are economically steered away from native delegation, even though native delegation is what directly secures the network and leaves the user in full control of their stake.

Exposing P-Chain operations as C-Chain transactions does not resolve this. Doing so would remove much of the integration work, since an integrator could initiate a delegation without building P-Chain transactions, but the reward would still be paid to a single reward owner. Whoever that owner is, whether the user, the integrator or a contract acting for both, the same choice remains between taking custody of the full reward in order to re-split it and charging a fee before any reward exists. The limitation is in how the delegation reward is paid out, not in how the delegation is submitted.

### A reward-sharing primitive aligns incentives

Splitting the reward at the protocol level removes both problems:

- The integrator's share is paid by the P-Chain directly to the integrator's address. Nobody holds anyone else's funds.
- The integrator is paid only if, and in proportion to what, the user actually earns. A delegation that earns no reward costs the user nothing.
- The terms are part of the signed transaction, so the user can see exactly what they agree to before signing, and the terms cannot change afterwards.

### Splitting among a delegator's own addresses

The mechanism is not specific to integrator fees. [ACP-236](../236-auto-renewed-staking/README.md) recognised that stakers want control over where their rewards go by letting validators restake one portion of each cycle's reward and withdraw the rest. Delegators have comparable needs: sending most of a reward to a cold wallet while keeping some in a spending wallet, or dividing rewards between a treasury and an operations address. Today this requires a follow-up transaction signed by the reward owner's keys.

## Specification

### Overview

A new transaction type, `AddRewardSplitDelegatorTx`, is added to the P-Chain. It behaves exactly like an `AddPermissionlessDelegatorTx` on the Primary Network, except that the single `DelegationRewardsOwner` is replaced by an ordered list of `RewardSplit` entries. A new transaction type is used because changing the serialized format of `AddPermissionlessDelegatorTx` would break every existing signer and parser.

### `AddRewardSplitDelegatorTx`

```golang
type RewardSplit struct {
  // Who receives this portion of the delegation reward
  Owner fx.Owner `serialize:"true" json:"owner"`

  // Portion of the delegation reward paid to Owner, expressed in millionths
  // (percentage * 10,000). For example, 50_000 is 5%.
  Shares uint32 `serialize:"true" json:"shares"`
}

type AddRewardSplitDelegatorTx struct {
  // Metadata, inputs and outputs
  BaseTx `serialize:"true"`

  // Node ID of the validator being delegated to
  NodeID ids.NodeID `serialize:"true" json:"nodeID"`

  // Unix time, in seconds, at which the delegation ends
  End uint64 `serialize:"true" json:"end"`

  // Where to send staked tokens when done delegating
  StakeOuts []*avax.TransferableOutput `serialize:"true" json:"stake"`

  // How the delegation reward is divided
  RewardSplits []RewardSplit `serialize:"true" json:"rewardSplits"`
}
```

Unlike `AddPermissionlessDelegatorTx`, the transaction does not embed the `Validator` structure and carries only the fields it needs, as `AddAutoRenewedValidatorTx` does:

- There is no `Start` field. The delegation starts when the transaction is accepted, which is already the case for `AddPermissionlessDelegatorTx`, whose `Start` field is ignored.
- There is no `Wght` field. The delegation weight is the sum of the amounts in `StakeOuts`.
- There is no `Subnet` field. The transaction always delegates to a Primary Network validator.

### Verification

An `AddRewardSplitDelegatorTx` is valid if and only if:

1. It satisfies every rule that applies to an `AddPermissionlessDelegatorTx` with the same `NodeID`, `End` and `StakeOuts`, with `Subnet` set to the Primary Network ID and `Wght` set to the sum of the amounts in `StakeOuts`, and with `DelegationRewardsOwner` verification replaced by the rules below. This includes the minimum delegation amount, the staking duration bounds, the requirement that the delegation ends no later than the validator's current staking period, and the validator's maximum weight.
2. `RewardSplits` contains at least 1 and at most 4 entries.
3. Every `Owner` passes the same verification as a `DelegationRewardsOwner`.
4. Every `Shares` value is greater than 0.
5. The sum of all `Shares` values is exactly 1,000,000.

Entries are not sorted and are not required to have distinct owners. Their order is significant because the first entry receives the rounding remainder.

The protocol places no limit on how the reward is distributed among entries. It has no way of knowing which entry belongs to the delegator and which to an integrator, so the distribution is entirely the signer's choice.

The transaction can delegate to any Primary Network validator that accepts delegations, including validators created with `AddAutoRenewedValidatorTx`. As specified in ACP-236, the delegation period must fit within the validator's current cycle.

### Reward distribution

The delegation is rewarded or not rewarded by the existing `RewardValidatorTx` under the existing eligibility rules. The calculation of the delegation reward and the validator's delegation fee is unchanged.

Let `R` be the amount, in nAVAX, that would be paid to `DelegationRewardsOwner` had the delegation been created by an `AddPermissionlessDelegatorTx`, that is, the delegation reward after the validator's delegation fee has been deducted. Let `n` be the number of entries.

- For each entry `i` in `1..n-1`: `r_i = floor(R * Shares_i / 1_000_000)`
- For the first entry: `r_0 = R - (r_1 + ... + r_(n-1))`

The product `R * Shares_i` must be computed without truncation (it can exceed 64 bits). The amounts always sum to exactly `R`, so the total reward minted is identical to an equivalent `AddPermissionlessDelegatorTx`.

For example, with `R = 1,000,000,001` nAVAX and shares of `950,000` and `50,000`, the second entry receives `floor(1,000,000,001 * 50,000 / 1,000,000) = 50,000,000` nAVAX and the first entry receives the remaining `950,000,001` nAVAX.

If the delegation is not eligible for a reward, no entry receives anything.

### UTXO creation

When the delegation ends:

- The staked tokens are returned through `StakeOuts`, exactly as for `AddPermissionlessDelegatorTx`.
- For each entry with `r_i > 0`, in the order the entries appear in `RewardSplits`, one reward UTXO is created that is owned by that entry's `Owner`. Entries with `r_i = 0` produce no UTXO.

Reward UTXOs are attached to the `AddRewardSplitDelegatorTx` ID. Their output indexes are consecutive, starting at `len(Outs) + len(StakeOuts)`, which is the index used for the single delegator reward UTXO today.

### Fees

The transaction fee is determined by the dynamic fee mechanism of [ACP-103](../103-dynamic-fees/README.md), using the same complexity calculation as `AddPermissionlessDelegatorTx`, adjusted for the fields the new transaction omits. Each `RewardSplit` entry contributes the complexity of its `Owner` plus its `Shares` field. Each entry beyond the first additionally contributes one database write. The first entry is not charged for a write because `AddPermissionlessDelegatorTx` does not charge for its single reward UTXO today, so only the additional UTXOs are priced. The charge applies even if an entry's amount later rounds down to zero, because the reward is not known when the fee is paid.

### API changes

APIs that report a delegator's reward owner, such as `platform.getCurrentValidators`, must expose the full list of reward splits for delegations created with `AddRewardSplitDelegatorTx`. `platform.getRewardUTXOs` returns every reward UTXO created for the transaction.

## Backwards Compatibility

This proposal adds a new transaction type and therefore requires a mandatory network upgrade. Before activation, an `AddRewardSplitDelegatorTx` must be rejected.

`AddPermissionlessDelegatorTx` is not modified and remains valid after activation. Existing delegations, and software that only issues `AddPermissionlessDelegatorTx`, are unaffected.

Software that parses P-Chain blocks, such as indexers, explorers and wallet SDKs, must add support for the new transaction type and must not assume that a delegation produces at most one reward UTXO for the delegator. Hardware wallet applications need to support the new type before their users can sign it.

## Reference Implementation

A reference implementation has not been written yet. One must be provided in [AvalancheGo](https://github.com/ava-labs/avalanchego) before this ACP is marked `Implementable`.

## Security Considerations

### Transparency of the split

Because the protocol does not limit the distribution, a malicious or careless application could propose a transaction that sends most or all of the reward to itself. The split is part of the signed transaction, so the defence is clear display at signing time. Wallets, and hardware wallets in particular, should show every recipient address together with its percentage, and should not let a user sign a transaction whose split cannot be displayed in full.

In the worst case a user loses the reward of one delegation. The principal is never at risk: it is governed only by `StakeOuts`, as it is today.

### State growth

A delegation can create up to four reward UTXOs instead of one. The limit of four entries bounds this, and the creation of a delegation is already subject to the minimum delegation amount and to transaction fees.

Very small rewards combined with very small shares can produce dust UTXOs or, when an amount rounds down to zero, no UTXO at all for an entry. This affects only the recipient of that entry.

### Economic effects

An integrator's share is paid out of the delegator's reward and comes on top of the validator's delegation fee, lowering the delegator's net yield. This is a disclosed, market-driven trade-off: delegators can compare integrators, or delegate through software that takes no share.

Integrators that earn a share of rewards choose or recommend validators on behalf of their users, which may influence how delegated stake is distributed across validators. The existing maximum validator weight continues to bound how much stake any single validator can attract.

The total reward minted for a delegation is unchanged, so this proposal has no effect on AVAX issuance.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
