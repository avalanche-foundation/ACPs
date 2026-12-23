| ACP | 313 |
| :-- | :-- |
| **Title** | Precompile for ML-DSA (FIPS 204) Signature Verification |
| **Author(s)** | Arran Schlosberg ([@ARR4N](https://github.com/ARR4N)) |
| **Status** | Proposed |
| **Track** | Standards |

## Abstract

This proposal introduces a precompiled contract that verifies ML-DSA signatures, the module-lattice-based post-quantum signature scheme standardised by NIST as [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final). A single precompile supports all three parameter sets (ML-DSA-44, -65, and -87), arbitrary-length messages, and the FIPS 204 context string. Following the convention of [ACP-204](../204-precompile-secp256r1/README.md) and [EIP-7951](https://eips.ethereum.org/EIPS/eip-7951), it returns a 32-byte `1` for a valid signature and empty output otherwise, and never reverts. A companion precompile for SLH-DSA ([FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)) will follow, using the same input layout and conventions.

## Motivation

Every signature scheme currently available to EVM contracts on Avalanche (secp256k1 via `ecrecover`, and secp256r1 via ACP-204) is broken by a cryptographically relevant quantum computer running Shor’s algorithm. Assets and infrastructure protected by these schemes need a migration path that exists, and is adopted, before such a computer does; migration of long-lived accounts and contracts takes years.

ML-DSA is NIST’s primary standardised post-quantum signature scheme. Verifying it in EVM bytecode is expensive because SHAKE128 and SHAKE256 have no opcode and the polynomial arithmetic must be emulated on 256-bit words; [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051) reports approximately 1.2M–1.6M gas of execution plus an expanded public key of 38–68 kB in calldata. A precompile reduces this by roughly two orders of magnitude and accepts keys and signatures in their standard FIPS 204 encodings, so they can be produced by any conforming signer, including HSMs and key-management services.

A precompile at a well-known address is also a prerequisite for post-quantum smart accounts and ERC-1271 signers that compose with existing wallets such as Safe.

## Specification

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in RFC 2119 and RFC 8174.

### Constants

| Name | Value |
| :-- | :-- |
| `PRECOMPILED_ADDRESS` | TBD |
| `MAX_CONTEXT_LENGTH` | 255 |
| `GAS_PER_MESSAGE_WORD` | 6 |
| `INVALID_INPUT_GAS` | 6,000 |

Parameter sets are selected by a one-byte value `v`, equal to the number in the parameter set’s name:

| `v` | Parameter set | Public key length `PK_LEN(v)` (bytes) | Signature length `SIG_LEN(v)` (bytes) | `BASE_GAS(v)` |
| :-- | :-- | --: | --: | --: |
| `44` (`0x2c`) | ML-DSA-44 | 1,312 | 2,420 | 6,000 |
| `65` (`0x41`) | ML-DSA-65 | 1,952 | 3,309 | 8,000 |
| `87` (`0x57`) | ML-DSA-87 | 2,592 | 4,627 | 13,000 |

All other values of `v` are invalid.

### Input

The input is a plain concatenation, without ABI encoding. Lengths are unsigned, big-endian, 32-byte words.

| Field | Length (bytes) | Description |
| :-- | :-- | :-- |
| `v` | 1 | Parameter-set selector |
| `pk` | `PK_LEN(v)` | Public key, encoded with FIPS 204 `pkEncode` (Algorithm 22) |
| `c` | 32 | Length of `context` |
| `context` | `c` | FIPS 204 context string |
| `s` | 32 | Length of `sig` |
| `sig` | `s` | Signature, encoded with FIPS 204 `sigEncode` (Algorithm 26) |
| `msg` | remainder | Message; MAY be empty |

The input is *well-formed* if and only if all of the following hold, consuming the input from left to right:

1. `v` is one of the values in the table above.
2. At least `PK_LEN(v)` bytes follow `v`.
3. At least 32 bytes follow `pk`, and their value `c` satisfies `c ≤ MAX_CONTEXT_LENGTH`.
4. At least `c` bytes follow the `c` word.
5. At least 32 bytes follow `context`, and their value `s` satisfies `s = SIG_LEN(v)`.
6. At least `s` bytes follow the `s` word.

All remaining bytes, possibly none, are `msg`.

### Output

The signature is *valid* if and only if all of the following hold:

1. The input is well-formed.
2. `pk[32:]`, the `t1` component following the 32-byte seed `ρ`, is not entirely zero bytes.
3. `ML-DSA.Verify(pk, msg, sig, context)` (FIPS 204, Algorithm 3) returns `true`, with the parameters selected by `v`.

If the signature is valid, the precompile MUST return the 32-byte word `0x00…01`. Otherwise it MUST return empty output. The precompile MUST NOT revert or otherwise signal an error for any input; an invalid input is treated as an invalid signature. Execution failure due to insufficient gas is unaffected.

Condition 2 is the only deviation from FIPS 204 verification; see Zero public keys under Security Considerations.

### Gas

```
gas(input) = BASE_GAS(v) + GAS_PER_MESSAGE_WORD * ceil(len(msg) / 32)   if input is well-formed
           = INVALID_INPUT_GAS                                          otherwise
```

Condition 2 of Output does not affect gas.

> [!NOTE]
> Gas costs are preliminary, derived from a single benchmark relative to `ecrecover` and the bn256 pairing check. They MUST be confirmed by further benchmarks before activation.

### Activation

This precompile may be activated as part of a future Avalanche network upgrade, at which point `PRECOMPILED_ADDRESS` will be fixed. Avalanche L1s MAY adopt it independently through their respective configuration.

## Rationale

### Single precompile with selector prefix `v`

A single address with an in-band selector keeps one interface for all parameter sets and allows a contract to support keys of any set without knowing it in advance. Using the parameter set’s own number avoids a separate lookup table. The high bit of `v` is unused by every current value and is reserved for backwards-compatible extensions, such as verification against an externally computed μ.

### Lengths

1. `pk` has no length field because its length is determined by `v` and is not under the control of an attacker. See [Security Considerations](#public-key-length).
2. `context` has a length field because its length varies. A 32-byte word, rather than one byte, matches the encoding of lengths by both the ABI and Solidity’s in-memory `bytes`, so a length can’t be silently wrapped by a cast to `uint8`.
3. `sig` has a length field even though its length is determined by `v`, because it is controlled by an attacker. The precompile rejects any length other than `SIG_LEN(v)`, so bytes can’t be moved across the boundary between signature and message to have a signature accepted for a message other than the one signed. This moves the length check that every caller would otherwise need into the precompile.

Together, these allow a caller to pack calldata with a simple `abi.encodePacked(v, pk, ctx.length, ctx, sig.length, sig, msg)`.

### Arbitrary messages and context

`ML-DSA.Verify` is defined over arbitrary messages and a context of at most 255 bytes, which provides domain separation between uses of the same key. Supporting both lets contracts verify signatures from standard signers without restricting how those signers are used.

### Empty output on failure

Empty output on failure, as in EIP-7951 and ACP-204, means that a call to an address without the precompile, e.g. on a chain where it is not yet activated, fails closed instead of appearing to succeed.

### Pure ML-DSA only

HashML-DSA (FIPS 204, §5.4) is not supported. External μ is not supported either: a signer that receives μ instead of the message (e.g. an HSM) produces an ordinary signature, which this precompile verifies given `msg` and `context`. Support for a contract that has only a trusted μ, and not the message, can be added later using the reserved high bit of `v` but is likely unnecessary as a verifier needs to introspect the input to μ.

### Gas per message word

The message is absorbed by SHAKE256, so its cost is linear in its length. `GAS_PER_MESSAGE_WORD` equals the per-word cost of the `KECCAK256` opcode, which uses the same permutation.

### Comparison with EIP-8051

[EIP-8051](https://eips.ethereum.org/EIPS/eip-8051) proposes separate precompiles for ML-DSA-65 and ML-DSA-87 with a fixed 32-byte message, an empty context, and a 32-byte `0` on failure. This ACP instead:

1. supports ML-DSA-44 in addition;
2. supports arbitrary messages and contexts, i.e. the full `ML-DSA.Verify` interface;
3. returns empty output on failure, consistent with EIP-7951 and ACP-204; and
4. rejects keys with a zero `t1`.

(1) and (2) preserve generality of the verification process, while (3) and (4) address common pitfalls in usage (non-existent precompile and unset public key, respectively). EIP-8051 excludes ML-DSA-44 due to concerns over advances in cryptanalysis, but this ACP allows users to decide on the tradeoff between payload size and NIST security category.

The input format of this ACP differs from EIP-8051’s as it is specifically crafted to allow for minimal ERC-1271 verifier contracts (see [ACP-314](../314-mldsa-erc1271-verifier/README.md)).

## Backwards Compatibility

This ACP introduces a new precompiled contract and does not modify existing functionality:

1. the precompile uses a previously unused address;
2. no existing opcodes or consensus rules are modified; and
3. the change is additive and opt-in for applications.

Adoption requires a coordinated network upgrade for the C-Chain. Other EVM L1s can adopt it independently.

## Reference Implementation

The reference implementation is [`MLDSAPrecompile`](https://github.com/ava-labs/libevm/tree/arr4n/mldsa-precompile-pk-coupled-erc1271/x/evmpqsig) in libevm’s `x/evmpqsig` package. Verification uses Go’s standard-library `crypto/mldsa` package (Go 1.27).

The package also provides:

1. `Input()`, which builds precompile input in Go; and
2. `MLDSA.sol`, a Solidity library whose `MLDSA.input()` builds precompile input from a public key, context, signature, and message, inferring `v` from the length of the public key and reverting if the public key or context is invalid.

```solidity
(bool ok, bytes memory out) = PRECOMPILED_ADDRESS.staticcall(MLDSA.input(pk, context, sig, message));
bool valid = ok && out.length == 32 && abi.decode(out, (uint256)) == 1;
```

The implementation is not yet integrated into an Avalanche client.

### Test cases

The reference implementation is tested against every applicable ML-DSA vector from [Wycheproof](https://github.com/C2SP/wycheproof), in addition to vectors for malformed input.

## Security Considerations

### Cryptographic security

1. ML-DSA is standardised by NIST in FIPS 204 and is believed to be secure against both classical and quantum adversaries.
2. ML-DSA signing is hedged (randomised) by default, so the holder of a private key can produce many valid signatures for the same message. Applications MUST NOT use signature bytes as a unique identifier.

### Public-key length

Callers MUST check that `pk` has length `PK_LEN(v)`, and SHOULD use `MLDSA.input()`, which does so. The precompile can’t detect a missing or short public key, e.g. from an uninitialised value, because the bytes that follow it, including the attacker-controlled signature, would complete it.

### Context

A non-empty context that is unique to an application is RECOMMENDED, so that signatures by the same key for other purposes are rejected. The precompile has no knowledge of the chain on which it is executed, so callers MUST bind `msg` to the chain and to their own state, e.g. via the chain ID and verifying contract of an EIP-712 domain separator and a nonce in the signed message.

### Zero public keys

For a public key whose `t1` component is zero, FIPS 204 verification accepts a signature that anyone can compute without the private key. Such a key can be the default result of a failure to initialise one, e.g. in storage or in contract code, so a bug can deliver it to the precompile. The precompile rejects every signature for such a key so that such bugs fail closed. Other keys that allow forgery exist but must be deliberately constructed, and are not detected; users are responsible for generating keys with a conforming implementation.

### Implementation security

All validators MUST agree on the output of every input. Go’s FIPS 140-3 Cryptographic Module v1.0.0 (`GOFIPS140=v1.0.0`) does not include ML-DSA, and building against it causes `crypto/mldsa` to reject every public key. A node built that way would reject every signature and disagree with the network, so the reference implementation deliberately fails to compile under that module.

### Network security

The gas cost bounds the computation of each call, and the per-word message cost bounds the cost of absorbing arbitrarily long messages. Gas costs MUST be confirmed by benchmarks before activation.

## Open Questions

1. What is `PRECOMPILED_ADDRESS`?
2. Gas costs are pending further benchmarks.

## Acknowledgements

Thanks to [Stephen Buttolph](https://github.com/StephenButtolph) for feedback on this ACP.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
