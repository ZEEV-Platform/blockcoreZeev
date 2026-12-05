# ZEEV Network Specification

This document provides a complete technical specification of the ZEEV blockchain network, including consensus parameters, network configuration, and protocol details.

## Network Overview

| Property | Value |
|----------|-------|
| **Name** | ZEEV |
| **Ticker** | ZEEV |
| **Type** | Proof of Work (PoW) |
| **Launch Date** | March 1, 2027 |
| **Pre-mined** | No |

---

## Consensus Parameters

### Block Parameters

| Parameter | Mainnet | Testnet |
|-----------|:-------:|:-------:|
| Block Time | 20 seconds | 20 seconds |
| Block Size | 2 MB | 2 MB |
| Block Weight | 8 MB | 8 MB |
| Block Reward | 16 ZEEV | 16 ZEEV |
| Maximum Supply | 1,013,000,000 ZEEV | 1,013,000,000 ZEEV |
| Coinbase Maturity | 3,000 blocks | 1 block |

### Subsidy Schedule

| Parameter | Value |
|-----------|-------|
| Initial Reward | 16 ZEEV |
| Subsidy Decrease | 0.05 ZEEV |
| Subsidy Interval | 262,980 blocks (~2 months) |
| Minimum Reward | 0 ZEEV (after full subsidy reduction) |

### Difficulty Adjustment

| Parameter | Value |
|-----------|-------|
| Algorithm | ZEEVLWMA (Linear Weighted Moving Average) |
| Target Timespan | 20 minutes |
| Blocks per Retarget | 60 blocks |
| Confirmation Window (Mainnet) | 131,490 blocks |
| Confirmation Window (Testnet) | 13,149 blocks |
| Burst Protection | Enabled |

### Proof of Work — HandShake Algorithm

```
pad = prevBlock XOR treeRoot
PoW Hash = Blake2B-256( Blake2B-512(data) ‖ pad32 ‖ SHA3-256(data ‖ pad8) )
```

See [Cryptography](./cryptography.md#proof-of-work-hash--handshake) for details.

---

## Network Configuration

### Mainnet

| Parameter | Value |
|-----------|-------|
| **Default P2P Port** | 4927 |
| **RPC Port** | 31350 |
| **REST API Port** | 30566 |
| **Magic Bytes** | `0x7a656576` ("zeev") |
| **DNS Seeds** | Configured at mainnet launch |

### Testnet

| Parameter | Value |
|-----------|-------|
| **Default P2P Port** | 4927 |
| **RPC Port** | 31350 |
| **REST API Port** | 30566 |
| **Magic Bytes** | `0x7665657a` ("veez") |
| **DNS Seeds** | Configured at testnet launch |

---

## Address Formats

### Base58 Addresses

| Type | Version Byte | Prefix | Description |
|------|:-----------:|:------:|-------------|
| Public Key (P2PKH) | 80 | `P` | Pay to Public Key Hash |
| Script (P2SH) | 142 | `p` | Pay to Script Hash |
| Private Key (WIF) | 125 | `M` | Wallet Import Format |

### Bech32 Addresses

| Parameter | Value |
|-----------|-------|
| **Human-Readable Part (HRP)** | `zv` |
| **Witness Version** | 1 |
| **Example** | `zv1q...` |

### Extended Keys (BIP32)

| Key Type | Version Bytes | Prefix |
|----------|:------------:|:------:|
| Extended Public Key (xpub) | `0x776f6c66` | `wol` |
| Extended Private Key (xprv) | `0x666c6f77` | `flo` |

---

## Transaction Specification

### Transaction Structure

```
Transaction
├── Version (4 bytes)
├── Input Count (varint)
├── Inputs[]
│   ├── Previous TxID (32 bytes)
│   ├── Previous Output Index (4 bytes)
│   ├── Script Length (varint)
│   ├── Script (variable)
│   └── Sequence (4 bytes)
├── Output Count (varint)
├── Outputs[]
│   ├── Value (8 bytes, in planck)
│   ├── Script Length (varint)
│   └── Script (variable)
├── Witness Data (if segwit)
└── Lock Time (4 bytes)
```

### Transaction Weight

| Parameter | Value |
|-----------|-------|
| Maximum Transaction Weight | 0.8 MB |
| Maximum Standard Transaction Weight | 0.8 MB |
| Average Transaction Size (with Falcon sig) | ~1,680 bytes |

### Fee Structure

| Parameter | Value | Unit |
|-----------|-------|------|
| Minimum Transaction Fee Rate | 200 | planck/byte |
| Maximum Transaction Fee | 100,000,000 | planck (1 ZEEV) |
| Minimum Relay Fee Rate | 200 | planck/byte |
| Minimum Block Fee Rate | 200 | planck/byte |

---

## Money Units

| Unit | Value | Description |
|------|-------|-------------|
| **ZEEV** | 100,000,000 planck | Base unit |
| **Photon** | 100,000 planck | 0.001 ZEEV |
| **Pulse** | 100 planck | 0.000001 ZEEV |
| **Planck** | 1 planck | 0.00000001 ZEEV (smallest unit) |

---

## Script System

### Standard Script Types

| Type | Script Pattern | Description |
|------|---------------|-------------|
| P2PKH | `OP_DUP OP_HASH160 <pubKeyHash> OP_EQUALVERIFY OP_CHECKSIG` | Pay to Public Key Hash |
| P2SH | `OP_HASH160 <scriptHash> OP_EQUAL` | Pay to Script Hash |
| P2WPKH | `OP_0 <pubKeyHash>` | Pay to Witness Public Key Hash |
| P2WSH | `OP_0 <scriptHash>` | Pay to Witness Script Hash |

### Cryptographic Opcodes

| Opcode | Description |
|--------|-------------|
| `OP_CHECKSIG` | Verify Falcon signature |
| `OP_CHECKMULTISIG` | Verify m-of-n Falcon signatures |
| `OP_CHECKSIGVERIFY` | Verify signature, continue if valid |
| `OP_SHA3224` | SHA3-224 hash |
| `OP_SHA3256` | SHA3-256 hash |
| `OP_SHA3384` | SHA3-384 hash |
| `OP_SHA3512` | SHA3-512 hash |
| `OP_BLAKE2B256` | Blake2B-256 hash |

### BIP Deployments

| BIP | Description | Mainnet | Testnet |
|-----|-------------|:-------:|:-------:|
| BIP34 | Height in coinbase | Genesis (0) | Genesis (0) |
| BIP65 | CHECKLOCKTIMEVERIFY | Genesis (0) | Genesis (0) |
| BIP66 | Strict signature validation | Genesis (0) | Genesis (0) |
| CSV (BIP68/112/113) | CHECKSEQUENCEVERIFY | Always active | Always active |
| Segwit (BIP141/143/147) | Segregated Witness | Always active | Always active |

---

## Block Structure

### Block Header

| Field | Size | Description |
|-------|------|-------------|
| Version | 4 bytes | Block version |
| HashPrevBlock | 32 bytes | Previous block hash |
| HashMerkleRoot | 32 bytes | Merkle tree root |
| HashWitnessRoot | 32 bytes | Witness commitment root |
| HashTreeRoot | 32 bytes | Extended tree root |
| HashReservedRoot | 32 bytes | Reserved for future use |
| HashMask | 32 bytes | PoW mask for HandShake |
| Time | 4 bytes | Block timestamp (Unix) |
| Bits | 4 bytes | Difficulty target (compact) |
| Nonce | 4 bytes | PoW nonce |

### Block Limits

| Parameter | Value |
|-----------|-------|
| Maximum Block Size | 2 MB (2,000,000 bytes) |
| Maximum Block Weight | 8 MB (8,000,000 weight units) |
| Maximum Transactions per Block | ~1,190 (theoretical) |
| Theoretical Max TPS | ~60 TPS |

---

## Performance Characteristics

### Throughput

| Metric | Value |
|--------|-------|
| Block Time | 20 seconds |
| Block Size | 2 MB |
| Average Transaction Size | ~1,680 bytes |
| Theoretical Max TPS | ~60 |
| Practical Max TPS | ~45-55 (with overhead) |

### Storage Requirements

| Component | Growth Rate | Notes |
|-----------|:-----------:|-------|
| Block chain | ~8.6 GB/month | At full 2MB blocks |
| UTXO set | ~100 MB/month | Depends on usage |
| FASTER KV (coins) | ~50 MB/month | With checkpoints |
| Total (1 year) | ~110 GB | Estimated |

---

## Consensus Rules

### Block Validation Rules

1. **Block header must be valid**
   - Version must be supported
   - Previous block must exist
   - Timestamp must be valid (not too far in future)

2. **Proof of Work must be valid**
   - HandShake hash must meet difficulty target
   - Difficulty adjustment must follow ZEEVLWMA

3. **Block body must be valid**
   - Merkle root must match transactions
   - Witness root must match witness data
   - Block size must not exceed 2 MB
   - Block weight must not exceed 8 MB

4. **Transactions must be valid**
   - Each transaction must pass validation rules
   - No duplicate transactions
   - Coinbase transaction must be first
   - Total fees must be non-negative

### Transaction Validation Rules

1. **Transaction structure must be valid**
   - At least one input and one output
   - No duplicate inputs
   - Transaction size within limits

2. **Inputs must be valid**
   - Each input must reference an existing UTXO
   - Scripts must execute successfully
   - Falcon signatures must be valid

3. **Outputs must be valid**
   - Values must be non-negative
   - Total output value must not exceed input value + block reward

4. **Scripts must be valid**
   - Script execution must complete
   - Stack must not exceed limits
   - No disabled opcodes

---

## Network Protocol

### Message Types

| Message | Description |
|---------|-------------|
| `version` | Handshake, version negotiation |
| `verack` | Version acknowledgment |
| `ping`/`pong` | Connection keepalive |
| `addr` | Peer address announcement |
| `inv` | Inventory advertisement |
| `getdata` | Request specific data |
| `getblocks` | Request block inventory |
| `getheaders` | Request block headers |
| `block` | Block data |
| `tx` | Transaction data |
| `headers` | Block headers |

### Peer Requirements

| Parameter | Value |
|-----------|-------|
| Minimum Protocol Version | 1 |
| Required Services | `NODE_NETWORK` |
| Maximum Peers | 125 (default) |
| Connection Timeout | 30 seconds |

---

## Genesis Block

The genesis block is the first block in the ZEEV blockchain. Both mainnet and testnet share the same coinbase message but have different parameters.

### Common Genesis Parameters

| Parameter | Value |
|-----------|-------|
| **Version** | 0 |
| **Coinbase Message** | "Benjamin is a ravenous wolf; in the morning he devours the prey, in the evening he divides the plunder." |
| **Output Value** | 0 ZEEV |
| **HashPrevBlock** | 0000000000000000000000000000000000000000000000000000000000000000 |

### Testnet Genesis

| Parameter | Value |
|-----------|-------|
| **Hash** | `40051b5565386f065b17364f2071737cf3bb6016495448b4d99f5d7089a5314e` |
| **Timestamp** | 2023-08-18 23:56:00 UTC |
| **Nonce** | 4927 |
| **Bits** | `0x1d00ffff` |
| **Date** | August 19, 2023 |

### Mainnet Genesis

| Parameter | Value |
|-----------|-------|
| **Nonce** | 0 |
| **Bits** | `0x1c00ffff` |
| **Launch Date** | March 1, 2027 |

> **Note:** The mainnet genesis block timestamp and hash will be determined at network launch on March 1, 2027.

---

## Related Documentation

- [Cryptography](./cryptography.md) — Quantum-resistant cryptographic stack
- [Architecture](./architecture.md) — System architecture overview
- [Getting Started](./getting-started.md) — Build and run instructions
- [API Reference](./api-reference.md) — REST and RPC API
