# ZEEV Cryptography

ZEEV is a **quantum-resistant blockchain** that uses post-quantum cryptographic algorithms as the foundation of its security model. This document provides a comprehensive overview of the cryptographic stack used in ZEEV.

## 🛡️ Post-Quantum Security

Unlike legacy blockchains that rely on classical elliptic-curve cryptography (vulnerable to Shor's algorithm on a future quantum computer), ZEEV uses the **Falcon** post-quantum signature scheme as its **sole transaction signing algorithm**.

### Why Post-Quantum?

| Threat | Classical Crypto | ZEEV (Post-Quantum) |
|--------|:---------------:|:-------------------:|
| Classical attacks | ✅ Secure | ✅ Secure |
| Shor's algorithm (quantum) | ❌ Broken | ✅ Secure |
| Grover's algorithm (quantum) | ⚠️ Weakened | ✅ Secure |
| Future quantum computers | ❌ Vulnerable | ✅ Protected |

---

## Digital Signatures — Falcon-512

### Overview

Falcon is a **NIST-standardized** post-quantum digital signature scheme (**FIPS 206**), based on lattice mathematics (NTRU) and Fast-Fourier Transform.

| Parameter | Value |
|-----------|-------|
| **Algorithm** | Falcon-512 |
| **Security Level** | NIST Level 1 (equivalent to AES-128) |
| **Public Key Size** | 897 bytes |
| **Signature Size** | 690 bytes |
| **Secret Key Size** | 1,281 bytes |
| **OID** | `1.3.9999.3.1` |
| **Standard** | FIPS 206 |

### How Falcon Works

Falcon is based on the **NTRU lattice problem** and uses **Fast-Fourier Transform** for efficient signing:

1. **Key Generation**: Creates a pair of polynomials (f, g) that form the secret key, and a public polynomial h = g/f mod q
2. **Signing**: Uses FFT-based sampling to generate a short vector (signature) that proves knowledge of the secret key
3. **Verification**: Checks that the signature is valid using the public key

### Falcon in ZEEV

Falcon is used for:
- **Transaction signing** — Every transaction is signed with Falcon-512
- **Address generation** — Public addresses are derived from Falcon public keys
- **Script validation** — OP_CHECKSIG and related opcodes verify Falcon signatures

**Key classes:**
- `FalconKey` — Falcon key pair management
- `FalconSignature` — Signature creation and verification
- `FalconParameters` — Algorithm parameters (falcon_512)

### Comparison with Classical Signatures

| Property | ECDSA (secp256k1) | Ed25519 | **Falcon-512** |
|----------|:-----------------:|:-------:|:--------------:|
| Public key | 33 bytes | 32 bytes | **897 bytes** |
| Signature | ~72 bytes | 64 bytes | **690 bytes** |
| Secret key | 32 bytes | 32 bytes | **1,281 bytes** |
| Sign speed | Fast | Fast | **Moderate** |
| Verify speed | Fast | Fast | **Fast** |
| Quantum resistant | ❌ | ❌ | **✅** |

> **Note:** Falcon signatures are larger than classical signatures, but this is the trade-off for quantum resistance. ZEEV's 2MB block size accommodates the larger signatures with ~60 TPS throughput.

---

## Hash Functions

ZEEV uses **SHA-3 (Keccak)** and **Blake2B** exclusively. **SHA-2 is not used anywhere in the codebase.**

### Hash Function Usage

| Algorithm | Output | Usage |
|-----------|--------|-------|
| **Blake2B-256** | 256-bit | Block hashing, transaction IDs, merkle trees, witness commitments |
| **Blake2B-512** | 512-bit | Proof-of-Work HandShake hash (combined) |
| **Blake2B-160** | 160-bit | Address generation (Hash160 = SHA3-256 → Blake2B-160) |
| **SHA3-256** | 256-bit | PoW HandShake hash, Hash256 (double hash), Hash160 input |
| **SHA3-512** | 512-bit | BIP39 mnemonic seed derivation (HMAC-SHA3-512 + PBKDF2) |
| **SHAKE256** | XOF | Falcon signature key generation and randomization |

### Why SHA-3 Instead of SHA-2?

SHA-3 (Keccak) was chosen over SHA-2 for several reasons:

1. **Different internal structure** — SHA-3 uses a sponge construction, providing diversity against potential SHA-2 weaknesses
2. **Quantum resistance** — SHA-3's larger internal state provides better resistance against Grover's algorithm
3. **Performance** — SHA-3 has hardware acceleration on newer processors
4. **Modern design** — SHA-3 is the result of an open NIST competition

> **Important:** The `Hashes.SHA256()` method in the codebase actually uses `Sha3Digest(256)` internally. Despite the misleading name, it is SHA3-256, not SHA-256.

### Script Opcodes

All SHA-3 variants are available as script opcodes:
- `OP_SHA3224` — SHA3-224 hash
- `OP_SHA3256` — SHA3-256 hash
- `OP_SHA3384` — SHA3-384 hash
- `OP_SHA3512` — SHA3-512 hash

---

## Proof-of-Work Hash — HandShake

ZEEV uses a custom PoW algorithm called **HandShake** that combines multiple hash functions for enhanced security.

### Algorithm

```
pad = prevBlock XOR treeRoot
PoW Hash = Blake2B-256( Blake2B-512(data) ‖ pad32 ‖ SHA3-256(data ‖ pad8) )
```

Where:
- `data` = first 128 bytes of the block header
- `pad8` = first 8 bytes of `pad`
- `pad32` = full 32 bytes of `pad`
- `prevBlock` = previous block hash
- `treeRoot` = merkle tree root

### Why Multi-Algorithm?

1. **Diversity** — Combining Blake2B and SHA-3 provides resistance against weaknesses in either algorithm
2. **XOR mixing** — The `prevBlock XOR treeRoot` mixing prevents precomputation attacks
3. **Cascading** — The output of one hash feeds into another, creating complex dependencies

### Implementation

```csharp
// HandShake.cs
public uint256 Hash(byte[] input)
{
    var pad = new byte[32];
    // XOR prevBlock with treeRoot
    for (int i = 0; i < 32; i++)
        pad[i] = (byte)(prevBlock[i] ^ treeRoot[i]);
    
    var pad8 = pad.Take(8).ToArray();
    var data = input.Take(128).ToArray();
    
    var left = Blake2B.Blake2B512().ComputeHash(data);
    var right = Sha3.Sha3256().ComputeHash(data.Concat(pad8).ToArray());
    var buffer = Blake2B.Blake2B256().ComputeHash(left.Concat(pad).Concat(right).ToArray());
    
    return new uint256(buffer);
}
```

---

## Symmetric Encryption

### ChaCha20-Poly1305

Used for encrypting private keys (BIP38 encrypted secrets).

| Parameter | Value |
|-----------|-------|
| **Algorithm** | ChaCha20-Poly1305 |
| **Key Size** | 256-bit |
| **Nonce Size** | 96-bit (12 bytes) |
| **Tag Size** | 128-bit (16 bytes) |
| **Type** | AEAD (Authenticated Encryption with Associated Data) |

**Why ChaCha20-Poly1305?**
- Faster than AES in software (no hardware dependency)
- Resistant to timing attacks
- Provides both confidentiality and integrity
- Widely used in modern protocols (TLS 1.3, SSH)

### Key Derivation — Argon2id

Used for deriving encryption keys from passwords.

| Parameter | Value |
|-----------|-------|
| **Algorithm** | Argon2id |
| **Output** | 256-bit |
| **Memory** | 256 MB |
| **Iterations** | 5 |
| **Parallelism** | 6 threads |
| **Type** | Data-dependent addressing (hybrid) |

**Why Argon2id?**
- Winner of the Password Hashing Competition (PHC)
- Resistant to GPU/ASIC attacks (memory-hard)
- Hybrid mode combines side-channel resistance (Argon2i) and brute-force resistance (Argon2d)
- Configurable memory/time tradeoff

---

## Address Generation

### Address Format

ZEEV addresses are generated using the following process:

```
1. Generate Falcon-512 key pair
2. Take public key (897 bytes)
3. Hash with SHA3-256 → 32 bytes
4. Hash with Blake2B-160 → 20 bytes (Hash160)
5. Add version byte (80 for mainnet)
6. Add checksum (first 4 bytes of double SHA3-256)
7. Encode with Base58
```

### Address Types

| Type | Version Byte | Prefix | Example |
|------|:-----------:|:------:|---------|
| Public Key | 80 | P | `P...` |
| Script | 142 | p | `p...` |
| Private Key | 125 | M | `M...` |

### Bech32 Addresses

ZEEV also supports Bech32 addresses:

| Parameter | Value |
|-----------|-------|
| **HRP** | `zv` |
| **Witness Version** | 1 |
| **Example** | `zv1...` |

---

## Transaction Signing

### Signing Process

```
1. Create transaction (inputs, outputs)
2. Serialize transaction (without signatures)
3. Hash serialized transaction with Blake2B-256
4. Sign hash with Falcon-512 private key
5. Attach signature to transaction
```

### Verification Process

```
1. Extract signature from transaction
2. Serialize transaction (without signatures)
3. Hash serialized transaction with Blake2B-256
4. Verify signature with Falcon-512 public key
5. Return true/false
```

### Script Opcodes for Signatures

| Opcode | Description |
|--------|-------------|
| `OP_CHECKSIG` | Verify a single Falcon signature |
| `OP_CHECKMULTISIG` | Verify multiple Falcon signatures (m-of-n) |
| `OP_CHECKSIGVERIFY` | Verify signature and continue execution |

---

## Mnemonic and Seed Generation

### BIP39 Mnemonic

ZEEV uses BIP39-compatible mnemonic phrases for wallet backup.

**Seed derivation:**
```
1. Generate 128-256 bits of entropy
2. Create mnemonic phrase (12-24 words)
3. Derive seed using PBKDF2-HMAC-SHA3-512
   - Password: mnemonic phrase
   - Salt: "mnemonic" + passphrase
   - Iterations: 2048
   - Output: 512-bit seed
```

> **Note:** ZEEV uses SHA3-512 for PBKDF2, not SHA-256 or SHA-512 as in standard BIP39.

---

## Security Considerations

### Quantum Threat Model

| Attack | Algorithm | Impact on ZEEV |
|--------|-----------|:--------------:|
| Shor's algorithm | Breaks ECDSA, Ed25519, RSA | ✅ No impact (Falcon is lattice-based) |
| Grover's algorithm | Speeds up hash preimage | ⚠️ Mitigated by SHA3-512 (larger output) |
| Quantum sampling | Breaks some lattice schemes | ✅ No impact (Falcon proven secure) |

### Key Management Best Practices

1. **Encrypt private keys** — Always use Argon2id + ChaCha20-Poly1305
2. **Backup mnemonics** — Store 12-24 word mnemonic securely offline
3. **Use hardware wallets** — For large amounts, use dedicated hardware
4. **Rotate keys** — Consider generating new addresses periodically

### Known Limitations

1. **Larger signatures** — Falcon signatures (690 bytes) are larger than ECDSA (~72 bytes)
2. **Slower signing** — Falcon signing is slower than ECDSA (but verification is fast)
3. **Larger keys** — Public keys (897 bytes) are larger than classical (33 bytes)

---

## Implementation Details

### BouncyCastle Integration

ZEEV uses a customized BouncyCastle library for cryptographic operations:

- `Org.BouncyCastle.Pqc.Crypto.Falcon` — Falcon implementation
- `Org.BouncyCastle.Crypto.Digests` — SHA-3, Blake2B
- `Org.BouncyCastle.Crypto.Macs` — HMAC
- `Org.BouncyCastle.Crypto.Generators` — Argon2, PBKDF2

### Performance Benchmarks

| Operation | Time | Notes |
|-----------|------|-------|
| Falcon key generation | ~50ms | One-time operation |
| Falcon signing | ~5ms | Per transaction |
| Falcon verification | ~0.5ms | Per signature |
| Blake2B-256 hash | ~0.1μs | Per block/tx |
| SHA3-256 hash | ~0.2μs | Per operation |
| Argon2id (256MB) | ~500ms | Per password |

---

## Further Reading

- [FIPS 206 — Falcon Standard](https://csrc.nist.gov/pub/nistpubs/fips/nist.fips.206.pdf)
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [Blake2 Paper](https://blake2.net/blake2.pdf)
- [SHA-3 (Keccak) Specification](https://keccak.team/keccak_specs_summary.html)
- [Argon2 RFC 9106](https://datatracker.ietf.org/doc/html/rfc9106)

## Related Documentation

- [Architecture Overview](./architecture.md)
- [Network Specification](./network-specification.md)
- [Getting Started](./getting-started.md)
