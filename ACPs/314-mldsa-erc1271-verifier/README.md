| ACP | 314 |
| :-- | :-- |
| **Title** | Minimal ERC-1271 Verifier Contract for an ML-DSA Public Key |
| **Author(s)** | Arran Schlosberg ([@ARR4N](https://github.com/ARR4N)) |
| **Status** | Proposed |
| **Track** | Best Practices |

## Abstract

This proposal standardises the exact bytecode of a minimal [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) contract, otherwise known as a [Quill Verifier](https://quill.avalanche.com), that verifies signatures by a single ML-DSA public key using the precompile of [ACP-313](../313-mldsa-precompile/README.md). The public key and an ML-DSA context string are embedded in the contract’s code, so the contract’s address is a signer that composes with anything that accepts ERC-1271 signatures, such as a Safe, without the public key ever appearing in a verification transaction. Standardising the bytecode, in the style of [ERC-1167](https://eips.ethereum.org/EIPS/eip-1167), allows anyone to recognise a conforming verifier and, when deployed with `CREATE2`, to confirm off-chain that an address commits to a given public key and context.

## Motivation

ML-DSA public keys are 1,312, 1,952, or 2,592 bytes. A verifier contract that accepts the public key as part of each signature:

1. carries the public key in every transaction, paying for it as calldata and enlarging blocks; and
2. accepts *any* public key, so a caller that identifies signers by address, as a Safe does for contract signatures, needs additional configuration, e.g. a Guard, to restrict which keys are authorised.

A contract that stores the public key in storage avoids (1) but pays to read it on every verification, and is typically initialisable, which must then be secured.

Embedding the public key in immutable code fixes the public key for the lifetime of the address: adding the address as a Safe owner authorises exactly one public key, with nothing further to configure. Because the bytecode is fully determined by its parameters, it can be standardised so that wallets, explorers, and auditors can recognise and validate conforming deployments.

As with [ACP-313](../313-mldsa-precompile/README.md), the same conventions apply to a verifier for a future SLH-DSA precompile, although its bytecode will differ because SLH-DSA's much shorter public keys change the push widths and byte indices.

## Specification

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in RFC 2119 and RFC 8174.

### Parameters

A verifier is determined by:

| Symbol | Definition |
| :-- | :-- |
| `v` | The ML-DSA parameter-set selector of [ACP-313](../313-mldsa-precompile/README.md): `44`, `65`, or `87` |
| `pk` | The public key, of length `PK_LEN(v)` of [ACP-313](../313-mldsa-precompile/README.md) |
| `context` | The ML-DSA context string, `0 ≤ len(context) ≤ 255` |
| `A` | `PRECOMPILED_ADDRESS` of [ACP-313](../313-mldsa-precompile/README.md) |

From these, define:

| Symbol | Definition |
| :-- | :-- |
| `c` | `len(context)` as a 32-byte, big-endian word |
| `prefix` | `v ‖ pk ‖ c ‖ context`, the leading fields of the precompile input |
| `\|pref\|` | `len(prefix) = 1 + PK_LEN(v) + 32 + len(context)` |
| `S` | `SIG_LEN(v)` of [ACP-313](../313-mldsa-precompile/README.md), the signature length |
| `A*` | `A` as a big-endian byte string with leading zero bytes removed |
| `k` | `len(A*)`, `0 ≤ k ≤ 20` |
| `PUSH_A` | `0x5f + k` followed by `A*`, i.e. `PUSHk A*`, or `PUSH0` if `k = 0` |
| `\|tmpl\|` | `len(template) = 85 + k`, where `template` is defined below |
| `\|runtime\|` | `\|tmpl\| + \|pref\|`, the length of the runtime code (`template ‖ prefix`) |

### Behaviour

A call to a verifier:

1. reverts with empty data if the call value is non-zero, or the first four bytes of calldata are not `0x1626ba7e`, the selector of `isValidSignature(bytes32,bytes)`;
2. otherwise, calls `A` with input `prefix ‖ L ‖ D ‖ hash`, where `hash` is the first argument, `L` is the 32-byte length word of the second argument as located by its ABI offset, and `D` is the `S` bytes immediately following `L` in calldata (zero-padded past the end of calldata); and
3. returns the ERC-1271 magic value `0x1626ba7e` (left-aligned in a 32-byte word) if that call succeeded and returned exactly the 32-byte word `0x00…01`, and 32 zero bytes otherwise.

`L` (Length), `D` (signature Data), and `hash` are, respectively, `s`, `sig`, and `msg` of [ACP-313](../313-mldsa-precompile/README.md).

Because the precompile rejects any length word other than `S`, a `signature` argument with `L ≠ S` is rejected, so trailing bytes can’t become a prefix of `hash`.

### Runtime code

Verifiers SHOULD use exactly the following runtime code; any deviation, however equivalent, prevents recognition by code hash or `CREATE2` address.

The runtime code is `template ‖ prefix`, where `template` is the following `|tmpl|` bytes, written as hexadecimal with each `{x : w}` replaced by its big-endian value `x` of the stated width `w`:

```
631626ba7e5f3560e01c143415166014575f5ffd5b600435
61{|pref|+32+S : 2}52
61{32+S : 2}602435600401
61{|pref| : 2}37
61{|pref| : 2}60{|tmpl| : 1}5f39
60205f61{|pref|+64+S : 2}5f{PUSH_A : 1+k}
5afa60015f511460203d14168116631626ba7e60e01b025f5260205ff3
```

Equivalently, the template is fixed except at the following byte indices:

| Index | Width | Value |
| --: | --: | :-- |
| 25 | 2 | `\|pref\| + 32 + S` |
| 29 | 2 | `32 + S` |
| 38 | 2 | `\|pref\|` |
| 42 | 2 | `\|pref\|` |
| 45 | 1 | `\|tmpl\|` |
| 52 | 2 | `\|pref\| + 64 + S` |
| 55 | 1 | `0x5f + k` |
| 56 | `k` | `A*` |

Every value pushed with `PUSH2` lies between `|pref| ≥ 1,345` and `|runtime| ≤ 2,985`, so it always occupies exactly 2 bytes and the indices above don’t shift; only the address push varies in length.

For an empty context, the 2-byte values are:

| `v` | `\|pref\|` | `S` | `\|pref\| + 32 + S` | `32 + S` | `\|pref\| + 64 + S` |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 44 | `0x0541` | `0x0974` | `0x0ed5` | `0x0994` | `0x0ef5` |
| 65 | `0x07c1` | `0x0ced` | `0x14ce` | `0x0d0d` | `0x14ee` |
| 87 | `0x0a41` | `0x1213` | `0x1c74` | `0x1233` | `0x1c94` |

A non-empty context adds `len(context)` to each value containing `|pref|`.

#### Annotated runtime code

The stack is shown after each instruction, top first. `mem[a:b]` and `cd[a:b]` denote memory and calldata, respectively, written by the instruction.

The precompile input is written back to front (`hash`, then `L ‖ D`, then `prefix`) so that an over-long write would overwrite an earlier one and be caught by tests.

```
pc    bytes             opcode          stack
0     63 1626ba7e       PUSH4           [sel]
5     5f                PUSH0           [0, sel]
6     35                CALLDATALOAD    [cd[0:32], sel]
7     60 e0             PUSH1 224       [224, cd[0:32], sel]
9     1c                SHR             [cd[0:4], sel]
10    14                EQ              [selOk]
11    34                CALLVALUE       [value, selOk]
12    15                ISZERO          [value == 0, selOk]
13    16                AND             [entryOk]
14    60 14             PUSH1 20        [20, entryOk]
16    57                JUMPI           []                               jump to 20 if entryOk
17    5f                PUSH0           [0]
18    5f                PUSH0           [0, 0]
19    fd                REVERT                                           revert with empty data
20    5b                JUMPDEST        []
21    60 04             PUSH1 4         [4]
23    35                CALLDATALOAD    [hash]
24    61 {|pref|+32+S}  PUSH2           [|pref|+32+S, hash]
27    52                MSTORE          []                               mem[|pref|+32+S : |pref|+64+S] = hash
28    61 {32+S}         PUSH2           [32+S]
31    60 24             PUSH1 36        [36, 32+S]
33    35                CALLDATALOAD    [offset, 32+S]
34    60 04             PUSH1 4         [4, offset, 32+S]
36    01                ADD             [4+offset, 32+S]
37    61 {|pref|}       PUSH2           [|pref|, 4+offset, 32+S]
40    37                CALLDATACOPY    []                               mem[|pref| : |pref|+32+S] = L ‖ D
41    61 {|pref|}       PUSH2           [|pref|]
44    60 {|tmpl|}       PUSH1           [|tmpl|, |pref|]
46    5f                PUSH0           [0, |tmpl|, |pref|]
47    39                CODECOPY        []                               mem[0 : |pref|] = prefix
48    60 20             PUSH1 32        [32]
50    5f                PUSH0           [0, 32]
51    61 {|pref|+64+S}  PUSH2           [|pref|+64+S, 0, 32]
54    5f                PUSH0           [0, |pref|+64+S, 0, 32]
55    {PUSH_A}          PUSHk           [A, 0, |pref|+64+S, 0, 32]
56+k  5a                GAS             [gas, A, 0, |pref|+64+S, 0, 32]
57+k  fa                STATICCALL      [success]                        mem[0 : 32] = return data, if any
58+k  60 01             PUSH1 1         [1, success]
60+k  5f                PUSH0           [0, 1, success]
61+k  51                MLOAD           [mem[0:32], 1, success]
62+k  14                EQ              [valid, success]
63+k  60 20             PUSH1 32        [32, valid, success]
65+k  3d                RETURNDATASIZE  [rds, 32, valid, success]
66+k  14                EQ              [rds == 32, valid, success]
67+k  16                AND             [result, success]
68+k  81                DUP2            [success, result, success]
69+k  16                AND             [ok, success]
70+k  63 1626ba7e       PUSH4           [sel, ok, success]
75+k  60 e0             PUSH1 224       [224, sel, ok, success]
77+k  1b                SHL             [magic, ok, success]
78+k  02                MUL             [magic * ok, success]
79+k  5f                PUSH0           [0, magic * ok, success]
80+k  52                MSTORE          [success]                        mem[0 : 32] = magic * ok
81+k  60 20             PUSH1 32        [32, success]
83+k  5f                PUSH0           [0, 32, success]
84+k  f3                RETURN                                           return mem[0 : 32]
85+k  {prefix}                                                           data, read by CODECOPY
```

Memory `[0, 32)` initially holds the first 32 bytes of `prefix`, which starts with `v ≠ 0`, so it can only equal `1` if the precompile overwrites it. A call to an address without the precompile returns no data, so the verifier fails closed.

### Init code

The init code is `constructor ‖ runtime`, where `constructor` is the following 30 bytes, with `|runtime|` as a 2-byte big-endian value at byte indices 1, 19, and 26:

```
61{|runtime|}601e0138143415166011575f5ffd5b61{|runtime|}601e5f3961{|runtime|}5ff3
```

```
pc    bytes           opcode         stack
0     61 {|runtime|}  PUSH2          [|runtime|]
3     60 1e           PUSH1 30       [30, |runtime|]
5     01              ADD            [30+|runtime|]
6     38              CODESIZE       [codesize, 30+|runtime|]
7     14              EQ             [sizeOk]
8     34              CALLVALUE      [value, sizeOk]
9     15              ISZERO         [value == 0, sizeOk]
10    16              AND            [ok]
11    60 11           PUSH1 17       [17, ok]
13    57              JUMPI          []                        jump to 17 if ok
14    5f              PUSH0          [0]
15    5f              PUSH0          [0, 0]
16    fd              REVERT                                   revert with empty data
17    5b              JUMPDEST       []
18    61 {|runtime|}  PUSH2          [|runtime|]
21    60 1e           PUSH1 30       [30, |runtime|]
23    5f              PUSH0          [0, 30, |runtime|]
24    39              CODECOPY       []                        mem[0 : |runtime|] = runtime
25    61 {|runtime|}  PUSH2          [|runtime|]
28    5f              PUSH0          [0, |runtime|]
29    f3              RETURN                                   deploy mem[0 : |runtime|]
```

The constructor reverts if any value is sent, or if the init code isn’t exactly `30 + |runtime|` bytes, e.g. if a factory replaced `pk` with bytes of the wrong length.

### Example

For ML-DSA-44, a 32-byte context, and an illustrative `A = 0xbebebebebebebebebebebebebebebebebebebebe` (`k = 20`, `|tmpl| = 105 = 0x69`, `|runtime| = 1,482 = 0x05ca`), the init code, shown as `constructor`, `template`, and `prefix` on separate lines, is:

```
6105ca601e0138143415166011575f5ffd5b6105ca601e5f396105ca5ff3
631626ba7e5f3560e01c143415166014575f5ffd5b600435610ef5526109946024356004016105613761056160695f3960205f610f155f73bebebebebebebebebebebebebebebebebebebebe5afa60015f511460203d14168116631626ba7e60e01b025f5260205ff3
2c{pk : 1312}0000000000000000000000000000000000000000000000000000000000000020{context : 32}
```

### Deployment

Verifiers SHOULD be deployed with `CREATE2`, e.g. via the deterministic deployment proxy at `0x4e59b44847b379578588920cA78FbF26c0B4956C`. The resulting address is derived from the hash of the init code, and so commits to `pk`, `context`, and `A`, whereas a `CREATE` deployment commits to none of them and is therefore NOT RECOMMENDED. Given the `CREATE2` deployer and salt, anyone can confirm off-chain, without access to chain state, that an address is a conforming verifier for a given public key and context.

A conforming verifier can also be recognised on-chain or via RPC by comparing its code, or code hash, against the runtime code computed from candidate parameters.

## Rationale

### Public key and context in code

Code is immutable and read with `CODECOPY` at a fixed cost per word—the cheapest possible loading mechanism—without a cold `SLOAD` per 32 bytes. The context is part of the same commitment: if it were instead supplied with the signature, a signature made by the same key for another purpose, under another context, could be repackaged for the verifier.

### No storage, proxy, or initialiser

The verifier has no state, no owner, and no upgrade path, so there is nothing to initialise, front-run, or misconfigure. Rotating a key means deploying a new verifier and updating whatever refers to its address, e.g. replacing a Safe owner.

### Length check delegated to the precompile

The verifier copies the ABI length word of `signature` together with its contents, so the precompile’s length check (see Lengths in the Rationale of [ACP-313](../313-mldsa-precompile/README.md)) also protects the verifier, which needs none of its own.

### Non-zero value

Neither ERC-1271 nor a constructor of a stateless contract requires value, so any value is rejected to avoid locking funds.

### Precompile address encoding

The address is pushed with the shortest `PUSHk`, as is conventional for compilers. Since `PRECOMPILED_ADDRESS` MAY have leading zero bytes, this shortens the template, with `|tmpl|`, and therefore the `CODECOPY` offset at index 45, adjusted accordingly.

### Chain binding

The verifier verifies whatever 32-byte hash it is given and has no knowledge of the chain. With the same parameters, deployer, and salt, it has the same address on every chain. See [Security Considerations](#cross-chain-replay).

## Backwards Compatibility

This ACP standardises contract bytecode and requires no changes to the protocol. It depends on the precompile of [ACP-313](../313-mldsa-precompile/README.md); on a chain without it, every signature is rejected.

Safe v1.5.0 calls `isValidSignature(bytes32,bytes)` and is supported. Safe v1.3.0 and v1.4.1 instead call the legacy `isValidSignature(bytes,bytes)` (selector `0x20c13b0b`), which is not supported but SHOULD be standardised if required.

A verifier costs more gas than most ERC-1271 signers, at least the precompile’s `BASE_GAS(v)` of [ACP-313](../313-mldsa-precompile/README.md). A caller that caps the gas forwarded to `isValidSignature` below this cost rejects every signature.

## Reference Implementation

The reference implementation is [`InitCode()`](https://github.com/ava-labs/libevm/tree/arr4n/mldsa-precompile-pk-coupled-erc1271/x/evmpqsig/quill) in libevm’s `x/evmpqsig/quill` package, written in [SpecOps](https://github.com/arr4n/specops). It is tested:

1. against every applicable ML-DSA vector from [Wycheproof](https://github.com/C2SP/wycheproof), executed by a real EVM instance;
2. differentially, against a Solidity implementation of the same behaviour but greater cost; and
3. by mutation testing of the bytecode, which requires every mutation to be detected by a test or explicitly justified.

Additionally, a machine-checked [Lean 4 proof](https://github.com/ava-labs/libevm/tree/arr4n/mldsa-precompile-pk-coupled-erc1271/x/evmpqsig/quill/lean), against Nethermind’s EVMYulLean model of the EVM, establishes that the runtime code, for a 20-byte `A`, behaves as specified in Behaviour, and that it returns the magic value if and only if the precompile accepts the input, given sufficient gas and call depth.

## Security Considerations

### Zero public keys

The reference implementation refuses to produce init code for a public key whose `t1` component is zero. The constructor does not check, so such a verifier can be deployed by other means; the precompile rejects every signature for that key, so the verifier only ever returns zero.

### Context

A non-empty context unique to verifiers of this ACP is RECOMMENDED, so that signatures by the same key over 32-byte messages for other purposes are rejected.

### Cross-chain replay

A verifier accepts a valid signature over any 32-byte `hash`, with no knowledge of the chain, the caller, or the time. With the same parameters, deployer, and salt, it has the same address on every chain, so a signature that it accepts on one chain is accepted on every chain where it is deployed.

Protection against replay is therefore the responsibility of the caller, which MUST bind `hash` to the chain and to its own state. For example, a Safe’s EIP-712 domain separator includes the chain ID and the Safe’s address, and its transaction hash includes a nonce. A caller that passes a hash without such binding, e.g. of a raw message, is exposed to replay across chains and across callers sharing the verifier.

### Scope of the proof

The Lean proof covers the bytecode, not the SpecOps source, and assumes the template equals the reference implementation’s output. Its trust base is listed alongside it, and includes the faithfulness of EVMYulLean and of its model of the precompile.

EVMYulLean has no ML-DSA precompile, so the proof applies a minimal patch, with every change marked `QUILL-PROOF FORK`. Beyond adding the precompile, the patch changes no EVM semantics.

## Open Questions

1. `PRECOMPILED_ADDRESS` is not yet fixed. If it has leading zero bytes then `k < 20`, which the Lean proof does not yet cover.
2. Should a specific context string be RECOMMENDED, so that verifiers for the same key are interchangeable?

## Acknowledgements

Thanks to [@Polypup](https://github.com/Polypup) and [@Eras256](https://github.com/Eras256) for their contributions to testing.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
