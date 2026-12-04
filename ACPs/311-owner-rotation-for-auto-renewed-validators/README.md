| ACP | 311 |
| :--- | :--- |
| **Title** | Owner Rotation for Auto-Renewed Validators |
| **Author(s)** | Meriç Kalkan ([@xBrokkr](https://github.com/xBrokkr)) |
| **Status** | Proposed ([Discussion](POPULATED BY MAINTAINER, DO NOT SET)) |
| **Track** | Standards |

## Abstract

[ACP-236](../236-auto-renewed-staking/README.md) lets a Primary Network validator stay staked indefinitely. Its reward owners, stake owner and validator authority are set once in `AddAutoRenewedValidatorTx` and can never change. A validator that wants to move these roles to new keys must exit and register again.

This ACP adds one P-Chain transaction, `SetAutoRenewedValidatorOwnerTx`, that replaces one owner of a running auto-renewed validator. The current owner of that role must authorize the change, so the validator authority gets no new power over funds. The new owner takes effect immediately. Every later payout uses it: withdrawn rewards, accrued rewards and the returned stake.

## Motivation

### Key rotation without exiting

Fixed-period validators can change owners every period by registering again with new addresses. Auto-renewed validators can't. Their owners stay fixed for as long as they validate, which may be years. Owners may need to change because:

- a key is lost, compromised or suspected to be compromised;
- custody changes, for example moving to a multisig, a custodian or a new hardware wallet;
- an operator follows a key-hygiene policy that requires periodic rotation;
- funds should move to post-quantum keys once the P-Chain supports them (see below).

Today the only option is to exit. That costs a full cycle of reduced flexibility, a gap in validation and a new registration. [ACP-31](../31-enable-subnet-ownership-transfer/README.md) solved the same problem for Subnet owners with `TransferSubnetOwnershipTx`. Its motivation explicitly names "rotating their control key(s) periodically". This ACP brings the same capability to auto-renewed validators.

### Post-quantum key hygiene

A P-Chain address is a hash of a public key. The public key becomes visible only when the address signs a transaction. Ava Labs' post-quantum guidance therefore recommends that validators receive staking returns at a fresh, unused address every staking period, so that their balance sits behind a public key no one has seen.

With auto-renewed staking this advice cannot be followed. Once the reward address spends a reward UTXO, its public key is on-chain, and every later cycle keeps paying to it. Tooling makes this more likely. For example, the Builders Hub staking console currently sets the reward owners and the validator authority to the connected wallet address. The stake also returns there by default. That address signs the staking transaction, so its public key is visible from the start.

Unit tests against AvalancheGo show:

- Rewards from every cycle go to the owner set at creation.
- 100% auto-compounding avoids reward UTXOs, except at `MaxValidatorStake`, where the excess is withdrawn.
- The validator authority can't change the owners.

Details: [PQ Review #1](https://github.com/xBrokkr/avalanche-pq-reviews/blob/main/reviews/01-acp236-owner-rotation.md).

With this ACP a validator can point its reward owners at a fresh address after each withdrawal. Once P-Chain post-quantum signatures exist, it can also move all owners to post-quantum keys without exiting.

## Specification

### SetAutoRenewedValidatorOwnerTx

```golang
type OwnerRole uint8

const (
	ValidationRewardsOwnerRole OwnerRole = 0 // ValidatorRewardsOwner
	DelegationRewardsOwnerRole OwnerRole = 1 // DelegatorRewardsOwner
	StakeOwnerRole             OwnerRole = 2 // owner of StakeOuts
	ValidatorAuthorityRole     OwnerRole = 3 // ValidatorAuthority
)

type SetAutoRenewedValidatorOwnerTx struct {
	// Metadata, inputs and outputs
	BaseTx `serialize:"true"`

	// ID of the AddAutoRenewedValidatorTx that created the validator.
	TxID ids.ID `serialize:"true" json:"txID"`

	// Which owner is replaced.
	Role OwnerRole `serialize:"true" json:"role"`

	// Proves that the issuer controls the current owner of Role.
	Auth verify.Verifiable `serialize:"true" json:"auth"`

	// The new owner of Role.
	Owner fx.Owner `serialize:"true" json:"owner"`
}
```

The transaction is registered after the Helicon transaction types. In the reference implementation this gives it type ID `0x2b` (43) in codec version `0x00`. The final value is set by the activating upgrade.

### Owners in effect

For each role, the owner in effect for a validator is:

1. the `Owner` of the latest accepted `SetAutoRenewedValidatorOwnerTx` for that validator and role, or
2. if there is none, the owner from the `AddAutoRenewedValidatorTx`. For `StakeOwnerRole` this is the owner shared by all `StakeOuts` (see below).

Implementations must use the owners in effect wherever ACP-236 uses the creation owners:

- `RewardAutoRenewedValidatorTx`: withdrawn validation rewards and excess above `MaxValidatorStake` go to the validation rewards owner. Delegatee rewards go to the delegation rewards owner. This applies to both the commit and the abort branch. On exit it also applies to accrued rewards.
- `RewardAutoRenewedValidatorTx`, on exit: the stake is returned to the stake owner in effect.
- `SetAutoRenewedValidatorConfigTx`: `Auth` is checked against the validator authority in effect.
- `SetAutoRenewedValidatorOwnerTx`: `Auth` is checked against the owner in effect for `Role`.

### Verification

A `SetAutoRenewedValidatorOwnerTx` is valid only if all of the following hold:

1. The activating network upgrade is active at the current chain time.
2. Syntactic checks pass: `TxID` is not empty, `Role` is one of the four values above, `Owner` is set and valid, `Auth` is valid, and `BaseTx` is valid.
3. `TxID` refers to an `AddAutoRenewedValidatorTx`, and that validator is a current Primary Network validator whose current staker tx is `TxID`.
4. `Auth`, together with the last credential of the transaction, satisfies the owner in effect for `Role`. This is the same check `TransferSubnetOwnershipTx` and `SetAutoRenewedValidatorConfigTx` use.
5. For `StakeOwnerRole`:
   - all `StakeOuts` of the creation tx must have the same owner (`secp256k1fx.OutputOwners`, ignoring a `stakeable.LockOut` wrapper);
   - the new `Owner` must be a `*secp256k1fx.OutputOwners`.
6. The remaining credentials authorize the inputs, and the inputs cover the fee.

### Execution

1. Record the transaction as the latest rotation for (`TxID`, `Role`). The change takes effect immediately.
2. Consume the inputs and produce the outputs.

No other validator state changes. Weight, period, compounding, uptime and rewards are not affected.

### Returning a rotated stake

When the stake owner has been rotated, each stake UTXO returned on exit keeps its asset, amount, UTXO ID and any `stakeable.LockOut` locktime. Only its `secp256k1fx.OutputOwners` is replaced by the stake owner in effect.

### Fees

The transaction uses the dynamic fee mechanism. Its intrinsic complexity is:

| Dimension | Value |
| :--- | :--- |
| Bandwidth | base tx + 32 (txID) + 1 (role) + 4 (auth type ID) + 4 (credential type ID) + 4 (owner type ID) |
| DBRead | 2 (staker tx, current owner) |
| DBWrite | 1 (validator metadata) |

The complexity of `Auth`, of `Owner` and of the base tx inputs and outputs is added as for other transactions.

### API

`platform.getCurrentValidators` must report the owners in effect: `validationRewardOwner`, `delegationRewardOwner` and `autoRenewedConfig.validatorAuthority`. When the stake owner has been rotated, it also returns `autoRenewedConfig.stakeOwner`. Wallets that sign for a validator must resolve owners this way, not from the creation transaction. A wallet that cached owners before a rotation made elsewhere will sign for the old owner, and the chain will reject the transaction until the wallet refreshes its owners.

## Backwards Compatibility

This is a new transaction type and requires a network upgrade. Nodes must reject it before activation.

Validators that never issue the transaction behave exactly as under ACP-236. Their owners in effect are the creation owners, and payouts are unchanged.

API consumers that read owners from the `AddAutoRenewedValidatorTx` will show stale owners after a rotation. They should switch to `platform.getCurrentValidators` or follow `SetAutoRenewedValidatorOwnerTx` transactions.

## Reference Implementation

A reference implementation on AvalancheGo is open as a draft pull request: [ava-labs/avalanchego#6479](https://github.com/ava-labs/avalanchego/pull/6479). It includes:

- the transaction type, codec registration, fee complexity and all `TxVisitor` implementations;
- execution and verification (`vms/platformvm/txs/executor/auto_renewed_owner.go`);
- reward payouts and the `SetAutoRenewedValidatorConfigTx` authority check, both using the owners in effect;
- storage: validator metadata codec version 3 stores, per role, the ID of the latest rotation transaction;
- the P-Chain wallet: builder, signer, backend, and the client resolving owners in effect;
- `platform.getCurrentValidators` reporting the owners in effect.

Tests cover the following. Each listed check was also confirmed to fail when the corresponding rule is removed from the implementation.

- Rewards go to the new owner after rotation, on the commit and the abort branch.
- Chained rotations work, and a former owner can no longer rotate.
- The validator authority and unrelated keys cannot rotate a validation rewards, delegation rewards or stake owner.
- The stake is returned to the new owner with its original amounts, on both branches. Stakeable locktimes are kept.
- After an authority rotation, the old authority's config transactions are rejected and the new authority's are accepted.
- The transaction is rejected before activation and after the validator has exited.
- Rotation records survive a metadata write and read.
- The API reports the owners in effect even when staker attributes are cached.

An end-to-end test (`tests/e2e/p/owner_rotation.go`) runs the full flow against real nodes on a local network:

- The wallet creates a validator and rotates its validation rewards owner and authority.
- `platform.getCurrentValidators` reports the rotated owners.
- A wallet built from scratch signs with the new authority, and the chain rejects the old one.
- After one cycle, the withdrawn reward reaches the new owner.
- The wallet rotates the stake owner and exits, and the 2,000 AVAX stake returns to the new stake owner.

## Security Considerations

**No new power over funds.** Only the current owner of a role can change that role. In particular, the validator authority still cannot redirect rewards or stake. It can rotate only itself.

**Rotation reveals the current owner's public key.** The authorization signature exposes the public key of the owner being replaced. Any unspent UTXOs still held at that address are then behind a visible key. Wallets should move such UTXOs, or rotate before the old address receives anything new. For post-quantum hygiene, rotate right after spending from the old owner, whose public key is then already visible.

**Owners with threshold 0.** An owner with threshold 0 can be satisfied without signatures, so anyone can rotate it. This matches today's behavior: anyone can already spend such outputs or use such an authority. Wallets should not create threshold-0 owners.

**Ordering.** A rotation and a `RewardAutoRenewedValidatorTx` can land in the same block. Block execution is deterministic, and standard transactions in a proposal block run before the proposal transaction. So whether a payout uses the old or the new owner is determined by consensus, not by timing.

**Liveness.** Reward processing reads the rotation transaction by ID, as it already reads the staker transaction. P-Chain transactions are not pruned, and transactions added earlier in the same block are visible to the proposal. A rotation therefore cannot prevent a validator from being rewarded or removed.

**Owners with a future locktime.** An owner whose `Locktime` is in the future cannot sign until then. If the validator authority is rotated to such an owner, config changes are frozen until the locktime passes, and so is a graceful exit. Wallets should warn about this.

**Cost.** Each reward transaction does at most three extra transaction reads: one each for a rotated validation rewards, delegation rewards or stake owner. A `SetAutoRenewedValidatorConfigTx` for a validator whose authority was rotated does one extra read, so its intrinsic `DBRead` complexity should become 2 when this ACP activates. Rotation transactions pay the normal dynamic fee.

## Design Rationale

1. **One role per transaction.** Each transaction carries one `Auth` and replaces one owner, like `TransferSubnetOwnershipTx` (ACP-31), `SetAutoRenewedValidatorConfigTx` (ACP-236) and `DisableL1ValidatorTx` (ACP-77). It reuses the existing single-credential authorization check and stores one transaction ID per role. Rotating all roles takes up to four transactions. Wallets can issue them back-to-back, and the extra cost is small. Roles are independent, so a partly finished migration is safe.
2. **Immediate effect.** Reward and stake owners are read only when the validator is rewarded. Immediate effect therefore matches how ACP-236 applies `AutoCompoundRewardShares` to the current cycle's reward. For the validator authority, immediate effect cuts off a compromised key at once instead of after up to `MaxStakeDuration`. Deferring would need pending state and would not stop a holder of the current key, who could rotate under either rule.
3. **Mixed stake owners.** If the `StakeOuts` have different owners, the stake owner cannot be rotated. AvalancheGo and avalanchejs wallets send stake from unlocked UTXOs to a single owner. Mixed owners arise only when stakeable-locked UTXOs are staked. Such validators can still rotate the other three roles. On exit, their stake returns to the original owners. Per-output rotation would need per-output state for a rare legacy case.

## Future Work

- **Post-quantum owners.** The new stake owner must be a `secp256k1fx.OutputOwners` because the stake is returned as secp256k1fx outputs. An upgrade that adds post-quantum owners must also allow them here.
- **L1 validators.** `RemainingBalanceOwner` and `DeactivationOwner` of [ACP-77](../77-reinventing-subnets/README.md) validators are also fixed. They are set by the L1's validator manager and stored per `ValidationID`. The amount at risk is the validator's `Balance`, which the `DeactivationOwner` can already withdraw. A separate ACP should add an equivalent transaction keyed by `ValidationID`, authorized by the current owner and taking effect immediately.

## Open Questions

1. **Stake owner size.** On exit, every stake output carries a copy of the rotated stake owner, but the rotation transaction pays for one copy. A validator with many stake outputs that rotates to an owner with many addresses therefore creates more UTXO state than it paid for. The amount is bounded and needs real stake. Options: charge the owner complexity once per stake output (this needs the staker transaction at fee time), cap the address count of a rotated stake owner, or return a rotated stake as one UTXO per asset and locktime.

## Acknowledgements

Thanks to the authors of ACP-236 and ACP-31, whose designs this proposal builds on.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
