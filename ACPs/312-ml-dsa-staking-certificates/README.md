| ACP | 312 |
| :--- | :--- |
| **Title** | ML-DSA Staking Certificates |
| **Author(s)** | Stephen Buttolph ([@StephenButtolph](https://github.com/StephenButtolph)) |
| **Status** | Proposed ([Discussion](POPULATED BY MAINTAINER, DO NOT SET)) |
| **Track** | Standards |

## Abstract

Avalanche nodes authenticate each other with TLS 1.3 using a staking certificate. The hash of that certificate is the node's NodeID. The same staking key also signs the node's IPs and the blocks it proposes. Today a staking certificate must use an ECDSA P-256, RSA-2048, or RSA-4096 key. A quantum computer can break all three, and a December 2026 NSA advisory urges an immediate transition to post-quantum cryptography.

This ACP adds ML-DSA-44, ML-DSA-65, and ML-DSA-87 ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) as allowed staking key types. After activation, nodes MUST accept ML-DSA staking certificates and signatures everywhere existing staking certificates and signatures are accepted. To fit the largest ML-DSA certificate, the maximum allowed staking certificate size rises from 2 KiB to 8 KiB.

Existing key types stay valid. This ACP does not change the NodeID format or the P-Chain. As with any certificate change, a node that switches to ML-DSA gets a new NodeID.

## Motivation

### NSA advisory

In December 2026 the NSA published Cybersecurity Advisory PP-26-4956, [Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF), which advises an [immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). The NSA's press release explains the urgency:

> Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use.

The NSA, the Office of the National Cyber Director (ONCD), and CISA released a [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) at the same time.

The advisory does not say which algorithms are affected, and public commentary has speculated about the answer. For example, [Filippo Valsorda](https://words.filippo.io/nsa-advisory/) reads the advisory's wording as implying that P-256, along with Curve25519, X25519, and Ed25519, is "likely broken or significantly weaker than we thought." P-256 is the key type AvalancheGo generates for staking certificates by default. Regardless, the advisory recommends moving to post-quantum cryptography.

Among the advisory's recommended actions are migrating to TLS 1.3 and moving certificates to post-quantum algorithms. For signatures, its target suite, CNSA 2.0, specifies ML-DSA.

### Peer-to-peer authentication relies on classical signatures

Although peer connections already use TLS 1.3 with the hybrid `X25519MLKEM768` key exchange, their handshake signatures still use ECDSA P-256 or RSA staking keys. An adversary that can break those signatures can impersonate validators and cast consensus votes in their name. It can also forge their signed IPs and propose blocks in their place.

## Specification

### Allowed staking key types

After activation, a staking certificate's `SubjectPublicKeyInfo` MUST use one of the following key types:

| Key type | Public key algorithm OID | NIST category |
| :--- | :--- | :---: |
| ECDSA P-256 (existing) | `1.2.840.10045.2.1` | — |
| RSA-2048, e = 65537 (existing) | `1.2.840.113549.1.1.1` | — |
| RSA-4096, e = 65537 (existing) | `1.2.840.113549.1.1.1` | — |
| **ML-DSA-44** | `2.16.840.1.101.3.4.3.17` | 2 |
| **ML-DSA-65** | `2.16.840.1.101.3.4.3.18` | 3 |
| **ML-DSA-87** | `2.16.840.1.101.3.4.3.19` | 5 |

The ML-DSA OIDs are `id-ml-dsa-44`, `id-ml-dsa-65`, and `id-ml-dsa-87` from [RFC 9881](https://datatracker.ietf.org/doc/rfc9881/). As in RFC 9881, the `subjectPublicKey` BIT STRING contains the raw FIPS 204 public key encoding. It MUST be exactly the public key size for its parameter set (1312, 1952, or 2592 bytes); otherwise the certificate is invalid.

ML-DSA here means pure ML-DSA. The pre-hash variant, HashML-DSA, is not supported.

Rules for existing key types are unchanged. As today, the certificate's own signature is not verified, so the algorithm that signed the certificate is not constrained.

### Maximum certificate size

After activation, the maximum staking certificate size rises from 2 KiB (2048 bytes) to 8 KiB (8192 bytes). This applies wherever a staking certificate is parsed, including TLS handshakes, `PeerList` messages, and blocks.

### Signatures

The staking key signs TLS 1.3 handshakes, IPs, and block headers. RSA and ECDSA behavior is unchanged for all three.

FIPS 204 allows both hedged and deterministic signing, and verification treats them identically. Signers SHOULD use the default hedged mode.

#### Context strings

FIPS 204 lets the signer bind each ML-DSA signature to a context string `ctx` of up to 255 bytes, which the verifier must supply unchanged. Each Avalanche-defined message signed with an ML-DSA staking key MUST use its own non-empty context string:

| Message | Context string `ctx` (ASCII) | Length |
| :--- | :--- | ---: |
| Signed IP | `avalanche/ip-claim/v1` | 21 B |
| Block header | `avalanche/block/v1` | 18 B |

The TLS 1.3 handshake signature keeps the empty context string required by [draft-ietf-tls-mldsa](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/).

Any future use of the staking key MUST define a new context string that differs from every context string already in use. A change to the format of an existing message MUST change the version suffix of its context string.

#### TLS 1.3 handshake

Nodes MUST support the following TLS 1.3 `SignatureScheme` values from [draft-ietf-tls-mldsa](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/) in the `CertificateVerify` message:

| Scheme | Code point |
| :--- | :--- |
| `mldsa44` | `0x0904` |
| `mldsa65` | `0x0905` |
| `mldsa87` | `0x0906` |

Nodes MUST accept a peer whose leaf certificate contains an ML-DSA public key. No other TLS behavior changes. TLS 1.3 is still required, client authentication is still required, and certificate chains are still not validated.

#### Signed IPs

A signed IP's `TLSSignature` is computed over the 26-byte unsigned IP, which is the 16-byte IP address (IPv4 addresses in IPv4-mapped IPv6 form) followed by the 2-byte port and the 8-byte timestamp.

- RSA and ECDSA keys sign the SHA-256 hash of those bytes (unchanged).
- ML-DSA keys sign the bytes directly with `ML-DSA.Sign` (FIPS 204, Algorithm 2) and `ctx = "avalanche/ip-claim/v1"`. Verifiers use `ML-DSA.Verify` (FIPS 204, Algorithm 3) with the same context string.

#### Block signatures

A signed block's `Signature` is computed over the 98-byte serialized block header, which is the 2-byte codec version followed by the chain ID, parent ID, and body ID (32 bytes each).

- RSA and ECDSA keys sign the SHA-256 hash of the header bytes (unchanged).
- ML-DSA keys sign the header bytes directly with `ML-DSA.Sign` and `ctx = "avalanche/block/v1"`. Verifiers use `ML-DSA.Verify` with the same context string.

### Key exchange

After the handshake, a connection is protected by keys derived from the key exchange. A connection is therefore only authenticated against a quantum adversary if both its handshake signature and its key exchange are post-quantum.

Nodes already support the hybrid `X25519MLKEM768` group (code point `0x11EC`) from [draft-ietf-tls-ecdhe-mlkem](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/) and prefer it over classical groups. This ACP does not change that behavior, but it makes it a requirement. Nodes MUST support `X25519MLKEM768` and MUST prefer it over classical groups.

## Backwards Compatibility

This ACP requires a network upgrade. Nodes that have not upgraded will reject ML-DSA peers and blocks, which is why use of ML-DSA is gated on activation.

Existing ECDSA and RSA staking certificates remain valid, so node operators are not required to do anything at activation. However, operators SHOULD switch to an ML-DSA staking certificate as soon as possible. As with any new certificate, this produces a new NodeID, so a validator must stop validating with its old NodeID and register the new one.

## Performance

The table below shows the median of ten benchmark runs on an Apple M2 Max with Go 1.27.3.

| Key type | Verify | Sign |
| :--- | ---: | ---: |
| ECDSA P-256 | 53 µs | 22 µs |
| RSA-2048 | 27 µs | 860 µs |
| RSA-4096 | 135 µs | 5529 µs |
| ML-DSA-44 | 67 µs | 251 µs |
| ML-DSA-65 | 105 µs | 414 µs |
| ML-DSA-87 | 169 µs | 468 µs |

Verifying an ML-DSA signature costs about the same as verifying an RSA-4096 signature, which nodes already do. Signing is slower than with P-256 but faster than with RSA.

The main cost is size. The table below lists the size of each key type's public key and signature. For RSA, the public key size is the size of the modulus.

| Key type | Public key | Signature |
| :--- | ---: | ---: |
| ECDSA P-256 | 65 B | ≤ 72 B |
| RSA-2048 | 256 B | 256 B |
| RSA-4096 | 512 B | 512 B |
| ML-DSA-44 | 1312 B | 2420 B |
| ML-DSA-65 | 1952 B | 3309 B |
| ML-DSA-87 | 2592 B | 4627 B |

Since a staking certificate's own signature is never verified, a certificate can be signed by an ephemeral key that is then discarded, and using a classical key to do so does not weaken the security of the staking key. The next table lists the sizes of certificates generated with Go's `crypto/x509`, using the same template AvalancheGo uses today, both self-signed and signed by an ephemeral P-256 key.

| Key type | Self-signed | Signed by an ephemeral P-256 key |
| :--- | ---: | ---: |
| ECDSA P-256 | 276 B | 276 B |
| RSA-2048 | 673 B | 480 B |
| RSA-4096 | 1185 B | 737 B |
| ML-DSA-44 | 3873 B | 1520 B |
| ML-DSA-65 | 5402 B | 2159 B |
| ML-DSA-87 | 7360 B | 2799 B |

Signing an ML-DSA certificate with a P-256 key instead of self-signing it saves between about 2.3 KiB and 4.5 KiB.

## Reference Implementation

A reference implementation is not yet available and must be provided for this ACP to be considered implementable.

## Security Considerations

### Scope

This ACP makes peer-to-peer authentication and block attribution resistant to quantum adversaries. It does not change the network's other quantum-vulnerable cryptography, such as secp256k1 and BLS signatures. Migrating those is left to future ACPs.

### Key exchange downgrade

TLS 1.3 handshake signatures cover the groups each side offered. When both nodes support `X25519MLKEM768`, an adversary cannot downgrade the connection to a classical group without forging a handshake signature.

### Partial migration

Protection grows with adoption. A quantum adversary could still impersonate every validator that keeps a classical staking key. The network gets the full benefit only once enough stake has moved to ML-DSA keys.

### Pure ML-DSA rather than composite signatures

Peer-to-peer key exchange is hybrid, but this ACP uses pure ML-DSA signatures rather than composite signatures that combine ML-DSA with a classical algorithm. Composite signatures for TLS 1.3 are not yet standardized ([draft-ietf-tls-composite-mldsa](https://datatracker.ietf.org/doc/draft-ietf-tls-composite-mldsa/) is still a working group draft), and widely used TLS implementations do not support them. Composite signatures would also make certificates and signatures even larger.

### Domain separation

One staking key signs TLS 1.3 handshakes, IPs, and block headers. A signature made for one kind of message must never be accepted as a signature for another.

Today this holds because the messages are structurally distinct. A signed IP is exactly 26 bytes, a block header is exactly 98 bytes, and a TLS 1.3 `CertificateVerify` input begins with 64 bytes of `0x20`, so a message of one kind can never be mistaken for another. RSA and ECDSA keys rely on this alone, and it would be enough for ML-DSA keys as well.

However, ML-DSA also offers a more direct way to separate messages. Each signature is bound to a context string, which is hashed together with the message, so messages signed with different context strings are separated whatever their contents. This ACP gives each Avalanche message its own context string, and TLS 1.3 uses the empty context string, so Avalanche messages are also separated from TLS handshake signatures.

The context strings are not required for security, but they are good practice, and they make future uses of the staking key simpler. Once ECDSA and RSA staking keys are no longer allowed, a new use will need only a new context string rather than a check against the formats of existing messages.

### Consensus-critical parsing

Whether a block is valid depends on parsing its certificate, so every implementation must accept and reject exactly the same ML-DSA certificates. The specification therefore requires an exact public key length for each parameter set. Any byte string of the correct length is a valid FIPS 204 public key encoding, so no further key validation is needed or allowed.

### Resource usage

The 8 KiB limit fits a self-signed ML-DSA-87 certificate (see [Performance](#performance)), so node operators do not need to rely on certificate signatures going unverified to stay within the limit.

The larger certificate limit increases the maximum size of each `PeerList` entry and of a block, but the increase is small compared to the 2 MiB message limit, which still bounds every message. An ML-DSA verification costs about as much as an RSA-4096 verification while its public key and signature are several times larger, so the verification work an adversary can force per byte of message does not grow.

## Open Questions

- When should ECDSA and RSA staking certificates be deprecated?

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
