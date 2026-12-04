# ACP-309: Precompiles for BLS12-381 Curve Support

| ACP | 309 |
| :--- | :--- |
| **Title** | Precompiles for BLS12-381 Curve Support |
| **Author(s)** | Hieu Vu ([@hieuvubk](https://github.com/hieuvubk)), Khanh Nguyen ([@catShaark](https://github.com/catShaark)), Giacomo Barbieri ([@iJaack](https://github.com/iJaack)) |
| **Status** | Proposed ([Discussion](https://github.com/avalanche-foundation/ACPs/discussions/307)) |
| **Track** | Standards |

## Abstract

This proposal introduces BLS12-381 precompiled contracts (precompiles) on Avalanche's C-Chain, following [EIP-2537](https://eips.ethereum.org/EIPS/eip-2537), with the same addresses and gas schedule as Ethereum. The precompiles enable direct on-chain verification of BLS12-381 signatures, including aggregate signatures, for example the signatures of Ethereum's sync committee.

## Motivation

BLS12-381 is the signature scheme Avalanche validators use to sign Warp messages, but the Warp precompile only verifies signatures from Avalanche validator quorums. Without general-purpose BLS12-381 precompiles, applications must implement the curve arithmetic in Solidity or rely on alternative verification mechanisms such as zero-knowledge proofs. Ethereum (Prague) and BNB Chain ([BEP-439](https://docs.bnbchain.org/announce/pascal-bsc/)) already support BLS12-381 precompiles. Adopting EIP-2537 would bring the same functionality and gas schedule to Avalanche, enabling reuse of existing Ethereum-compatible libraries and test suites.

### Trust-minimised messaging from Ethereum

An Ethereum sync committee light client must verify aggregate BLS12-381 signatures alongside participation thresholds, committee membership, and Merkle proofs of finalized headers. The EVM has no precompile for the BLS12-381 pairing, so the signature check is done in zero knowledge.

Avalanche Interchain Messaging (ICM, formerly Avalanche Warp Messaging) has a reference `ZKAdapter` that accepts zero-knowledge proofs of Ethereum finality, produced with [SP1 Helios](https://github.com/ava-labs/icm-services/pull/1628). The authors have also demonstrated a [ZK-based Ethereum sync committee light client](https://sepolia-fuji-demo.trustless.link/#monitor) on Fuji, which verified Ethereum finality for messages relayed from Sepolia. Both approaches rely on off-chain proving infrastructure.

With BLS12-381 precompiles, applications can implement sync committee light clients that verify aggregate signatures directly on-chain, so anyone can submit an update without running a ZK prover for the signature check. This provides an alternative verification path with different trade-offs:

- **Gas:** a ZK proof verifies at roughly constant cost, while direct verification pays on every update to aggregate the signers' public keys, run the pairing check and pass the committee in calldata
- **Latency:** direct verification has no proving step, so an update can be submitted as soon as Ethereum finalizes; a ZK update waits for its proof
- **Infrastructure:** direct verification needs no prover, while a ZK light client depends on proving hardware or a proving network staying online

## Specification

This ACP implements [EIP-2537](https://eips.ethereum.org/EIPS/eip-2537) for BLS12-381 operations on Avalanche. The specification follows EIP-2537 exactly, including its input and output encoding, validation rules and test vectors.

### Core Functionality

| Address | Name | Input | Output | Gas |
| :--- | :--- | :--- | :--- | :--- |
| `0x0b` | `BLS12_G1ADD` | 256 bytes | 128 bytes | 375 |
| `0x0c` | `BLS12_G1MSM` | k × 160 bytes | 128 bytes | `k × 12000 × discount(k) / 1000` |
| `0x0d` | `BLS12_G2ADD` | 512 bytes | 256 bytes | 600 |
| `0x0e` | `BLS12_G2MSM` | k × 288 bytes | 256 bytes | `k × 22500 × discount(k) / 1000` |
| `0x0f` | `BLS12_PAIRING_CHECK` | k × 384 bytes | 32 bytes | `37700 + 32600 × k` |
| `0x10` | `BLS12_MAP_FP_TO_G1` | 64 bytes | 128 bytes | 5500 |
| `0x11` | `BLS12_MAP_FP2_TO_G2` | 128 bytes | 256 bytes | 23800 |

- `discount(k)` is the discount table of EIP-2537 for the respective operation; G1 and G2 multi-scalar multiplications have separate tables
- Success returns the output above; the pairing check returns `1` if the product of pairings is the identity and `0` otherwise
- Failure (malformed input, wrong length, field element out of range, point not on the curve, or point not in the subgroup where EIP-2537 requires it) returns no data and consumes all gas supplied to the call
- The precompiles are stateless

### Activation

These precompiles may be activated on the C-Chain as part of Avalanche's next network upgrade, independently of any other Prague EIP. Subnet-EVM should enable them at the same upgrade, so that Avalanche L1s running it can verify BLS12-381 signatures as well. Other Avalanche L1s could adopt this enhancement independently through their respective client upgrades.

For complete technical specifications, validation requirements and test vectors, refer to [EIP-2537](https://eips.ethereum.org/EIPS/eip-2537).

## Backwards Compatibility

This ACP introduces seven new precompiled contracts without modifying existing opcodes or precompiles. The change is expected to have limited backwards compatibility impact because:

1. The precompiles use addresses that currently hold no code on the C-Chain.
2. Existing precompile implementations remain unchanged.
3. The new functionality is opt-in for applications.

Calls to these addresses that previously returned no data may execute the new precompiles after activation. Contracts relying on the previous behavior could therefore be affected.

Adoption requires a coordinated C-Chain network upgrade. Other Avalanche L1s may adopt the enhancement independently through their respective VM upgrades.

## Security Considerations

### Cryptographic Security

- BLS12-381 is a pairing-friendly curve already used by Ethereum's consensus layer and by Avalanche's validator keys
- The EIP-2537 precompiles have been live on Ethereum since Prague
- The specification follows EIP-2537, including its input validation and subgroup checks

### Implementation Security

- Subgroup checks apply to multi-scalar multiplication and pairing inputs, not to G1ADD and G2ADD, so the output of an addition is not guaranteed to be in the prime-order subgroup
- Only the curve operations are precompiled; applications must follow the rules of BLS signatures (proof of possession, domain separation)
- Malformed points, out-of-range field elements and wrong input lengths are rejected by every precompile, G1ADD and G2ADD included, and consume all gas supplied; G1ADD and G2ADD skip only the subgroup check

### Network Security

- The gas schedule is Ethereum's; pairing checks and large multi-scalar multiplications are the most expensive and should be reviewed against the C-Chain gas limit
- The precompiles are consensus-critical, including the cryptographic library they use

## Reference Implementation

The implementation builds upon existing work:

1. EIP-2537 Reference: the final implementation in [go-ethereum](https://github.com/ethereum/go-ethereum) and its test vectors
2. libevm Implementation: the seven precompiles cloned from go-ethereum v1.17.10, with its test vectors, in [`ava-labs/libevm@arr4n/bls12381-precompiles`](https://github.com/ava-labs/libevm/compare/main...ava-labs:libevm:arr4n/bls12381-precompiles), until libevm is synced to a go-ethereum release that includes them
3. Activation: enabled at a network upgrade the same way as [ACP-204](../204-precompile-secp256r1/README.md)'s secp256r1 precompile (`vms/evm/imp/cchain/cparams/rules.go` for the C-Chain, `graft/subnet-evm/params/hooks_libevm.go` for Subnet-EVM)
4. Cryptographic Library: gnark-crypto, used by go-ethereum's EIP-2537 implementation and already a dependency of avalanchego

Implementations should be tested against the official EIP-2537 test vectors.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
