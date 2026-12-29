# ACP-318: Transaction Block List Precompile for EVM L1s

| ACP | 318 |
| :--- | :--- |
| **Title** | Transaction Block List Precompile for EVM L1s |
| **Author(s)** | Owen Wahlgren ([@owenwahlgren](https://github.com/owenwahlgren)) |
| **Status** | Proposed |
| **Track** | Standards |

## Abstract

This ACP adds an optional precompile for EVM L1s: the transaction block list. With one transaction, an admin or a manager of the precompile gives an address the role `Blocked`. A block that contains a transaction from that address is then invalid.

The precompile is for incident response against one known address: an address with a compromised private key, or an address that holds stolen native tokens. It checks only the sender of a transaction. It cannot ban a person, enforce sanctions, freeze assets or recover funds.

The precompile requires the Igloo upgrade, which brings Continuous Execution ([ACP-194](../194-continuous-execution/README.md)) to EVM L1s. The check reads settled state, so a role change applies at least 5 seconds after it executes. The C-Chain and the Primary Network do not change.

## Motivation

In some incidents, an L1 operator knows the address to stop: an attacker holds its private key, or it holds stolen native tokens. On an L1 that is open to all senders, no existing control does this quickly:

- The [transaction allow list](https://build.avax.network/docs/avalanche-l1s/precompiles/transaction-allowlist) rejects every address that is not on it. The L1 would first have to list all users.
- A deny list in a token contract covers only that token.
- A state upgrade needs a new config and a restart on every node.

With the precompile active, one transaction from an admin or a manager is sufficient. The address can then no longer transfer native tokens, call contracts or deploy contracts. A second transaction removes the role. The L1 has to activate the precompile before an incident, because activation is a coordinated upgrade of the L1.

### Limits

The precompile stops only what needs a transaction from the `Blocked` address. These actions still succeed, because another address sends the transaction:

- A token transfer under an earlier approval.
- A token transfer with a permit (ERC-2612). The key of the `Blocked` address can sign the permit after the role applies.
- A transfer out of a smart account that accepts signatures of that key, even if the smart account is also `Blocked`.
- A transfer to the `Blocked` address.

The key holder needs no second party, because it can submit its signatures from a new address. The limits of the precompile are therefore:

- It cannot ban a person or enforce sanctions. A person can create a new address at no cost.
- It does not freeze assets. Tokens can still move under an approval or a permit, and only the token contract can prevent that.
- It cannot recover funds. It moves no assets.
- It is not immediate. A role change is public at least 5 seconds before it applies. In that time, the key holder can move assets and transfer contract ownership.
- It also stops the legitimate owner of the address.

## Specification

The key words "MUST" and "SHOULD" are to be interpreted as described in RFC 2119. The word "block" always means a block of the chain.

### Address

The precompile is a Subnet-EVM stateful precompile with the address `0x0200000000000000000000000000000000000007` and the config key `txBlockListConfig`. [ACP-209](../209-eip7702-style-account-abstraction/README.md) proposes `0x0200000000000000000000000000000000000006`, so this ACP uses the next address.

### Roles

| Value | Role | Role changes that the address can make |
| :--- | :--- | :--- |
| 0 | `None` | Nothing |
| 1 | `Blocked` | Nothing |
| 2 | `Admin` | Every change, for another address |
| 3 | `Manager` | `setBlocked` and `setNone`, for an address with the role `None` or `Blocked` |

Each address has one role, and the default is `None`. A role change replaces the old role.

The precompile stores each role in its own storage. The key is the address, left-padded to 32 bytes. The value is the role as a 32-byte big-endian integer.

### Interface

```solidity
interface ITxBlockList {
    event RoleSet(uint256 indexed role, address indexed account, address indexed sender, uint256 oldRole);

    function setAdmin(address addr) external;
    function setManager(address addr) external;
    function setBlocked(address addr) external;
    function setNone(address addr) external;
    function readBlockList(address addr) external view returns (uint256 role);
}
```

A set function gives `addr` the role in its name. The call succeeds only if all of these are true:

1. The call is not static.
2. `addr` is not the caller (`msg.sender`).
3. The role of the caller permits the change (see [Roles](#roles)).

The precompile reads the roles of the caller and of `addr` in the state in which the call executes. A call that fails consumes all gas that it received and changes no state. As for every Subnet-EVM stateful precompile, `DELEGATECALL` and `CALLCODE` to the precompile revert.

A successful call stores the role and emits `RoleSet`, even if the role does not change. In the event, `sender` is the caller.

A set function charges 22,131 gas, and `readBlockList` charges 5,000 gas. The precompile reads `addr` from the last 20 bytes of the first 32-byte word after the selector and ignores other input. A call with fewer than 32 bytes after the selector fails. The event, the storage layout, the gas charges and the input decoding are those of [`IAllowList`](https://github.com/ava-labs/avalanchego/blob/master/graft/subnet-evm/precompile/allowlist/IAllowList.sol).

### Sender check

Let `S(B)` be the most recently settled block of a block `B`, as ACP-194 defines it. A transaction in `B` fails the sender check if both of these are true:

1. The precompile is active at the timestamp of `S(B)`, not of `B`.
2. The role of the transaction sender is `Blocked` in the post-execution state of `S(B)`.

A block that contains such a transaction is invalid, so a block builder MUST skip the transaction. The check reads only `S(B)`. Therefore:

- A role change applies to `B` only if the execution timestamp of its block is at least τ earlier than the timestamp of `B`. ACP-194 sets τ to 5 seconds. Activation and disabling have the same delay.
- The check does not run when a block executes. A transaction in an accepted block executes even if its sender became `Blocked` after `S(B)`.
- Calls to the precompile have no delay. An admin that becomes `Blocked` can send transactions until that role change applies, but its calls to set functions fail.

A node SHOULD apply the same check when a transaction enters its mempool. For this, `B` is a block that the node would build at that time on its preferred block. When a sender becomes `Blocked`, a node does not have to remove its transactions from the mempool, because block builders skip them.

`eth_call` and `eth_estimateGas` do not apply the check.

The transaction allow list is a separate check. A transaction has to pass both checks. The sender of a role change therefore needs a role on an active transaction allow list.

### Configuration

The precompile uses the Subnet-EVM [precompile upgrade mechanism](https://build.avax.network/docs/avalanche-l1s/upgrade/precompile-upgrades). Its config is an entry in the genesis chain config or in `precompileUpgrades` of `upgrade.json`:

```json
{
  "txBlockListConfig": {
    "blockTimestamp": 1800000000,
    "adminAddresses": ["0x..."],
    "managerAddresses": ["0x..."],
    "blockedAddresses": ["0x..."]
  }
}
```

Each address list is optional and sets initial roles. If the config lists no admin, no call can add one. A node MUST reject a config in which an address appears more than once in the three lists. A node MUST also reject a `blockTimestamp` that is before the Igloo activation time of the L1.

Activation and disabling (`"disable": true`) apply at the first block with a timestamp of at least `blockTimestamp`, before its transactions execute. Activation sets the nonce of the precompile account to 1 and its code to `0x01`, as for every Subnet-EVM stateful precompile. It also writes the initial roles to storage, and it emits no `RoleSet` event for them. Disabling deletes the account with its storage, and thus all roles.

## Rationale

### Separate precompile

The transaction allow list could have a second mode in which the role value 1 means `Blocked`. `readAllowList` would then have opposite meanings on different L1s, and contracts and tools that read it would misread the result. A separate precompile also lets an L1 use both lists, with different admins.

### Sender check on settled state

Under ACP-194, validators verify a block before it executes, and an accepted transaction always executes. A validity rule that depends on contract storage can therefore read only settled state. [avalanchego #6233](https://github.com/ava-labs/avalanchego/pull/6233) proposes the same check for the transaction allow list.

A check on the `to` field would stop only direct calls, because any contract can forward a call. A check on internal calls needs execution, which cannot make a block invalid. Neither check covers approvals and permits, where the `Blocked` address appears only in calldata.

### An admin cannot change its own role

An admin of the allow list can remove its own role. If it is the last admin, only an upgrade of the L1 can add a new one. In this precompile, the caller of a role change keeps its role, so calls cannot remove the last admin.

## Backwards Compatibility

An L1 that does not activate the precompile sees no change. To activate it, every node of the L1 has to run a version that includes the precompile and has to load the same config. A version without the precompile rejects the config key.

## Reference Implementation

[avalanchego #6584](https://github.com/ava-labs/avalanchego/pull/6584) (draft) implements the precompile, its config and its tests. It was tested on a local L1 with three validators, including activation on a running chain.

The draft targets the current, synchronous Subnet-EVM. It reads the role immediately before the transaction executes, so a role change applies to the next transaction. It requires Durango for activation. It therefore does not yet implement the sender check on settled state or the Igloo requirement.

The sender check on settled state needs the transaction admission hook for Continuous Execution L1s. Three open pull requests add it: [#6179](https://github.com/ava-labs/avalanchego/pull/6179) (hook), [#6232](https://github.com/ava-labs/avalanchego/pull/6232) (mempool) and [#6233](https://github.com/ava-labs/avalanchego/pull/6233) (transaction allow list).

## Security Considerations

The [Limits](#limits) section describes what the sender check does not stop, and the delay of a role change.

### Admins and managers

An admin or a manager can stop every address that has the role `None`, and an admin can remove every other admin and manager. A compromised admin key can thus take control of all roles, and only an upgrade of the L1 can then remove it. A manager cannot change an admin or a manager. An L1 can therefore keep the `Admin` role in a multisig contract and give the `Manager` role to a key that can act fast.

### ACP-209

[ACP-209](../209-eip7702-style-account-abstraction/README.md) proposes set code transactions in the style of EIP-7702. A transaction from another sender could then carry an authorization that the key of a `Blocked` address signed. The authorization gives that address delegated code, and other addresses could call the code to move its native tokens. The same applies to an address that has delegated code before it becomes `Blocked`. This ACP specifies no rule for authorizations. The upgrade that activates ACP-209 on EVM L1s has to define one for both cases.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
