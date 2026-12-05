# ZEEV Architecture Overview

This document provides a comprehensive overview of the ZEEV blockchain architecture, including its components, data flow, and design decisions.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           ZEEV Full Node                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   P2P Layer  │  │  Consensus   │  │    Mining    │  │   Wallet    │ │
│  │  (Network)   │  │   Engine     │  │   (PoW)      │  │  Manager    │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘ │
│         │                 │                  │                  │        │
│  ┌──────┴─────────────────┴──────────────────┴──────────────────┴─────┐ │
│  │                         Block Store                                 │ │
│  └──────────────────────────────┬──────────────────────────────────────┘ │
│                                 │                                        │
│  ┌──────────────────────────────┴──────────────────────────────────────┐ │
│  │                     Data Storage Layer                              │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌─────────────┐  │ │
│  │  │ FASTER KV  │  │  LevelDB   │  │  RocksDB   │  │   SQLite    │  │ │
│  │  │  (Coins)   │  │  (Chain)   │  │ (Optional) │  │  (Wallet)   │  │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └─────────────┘  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        API Layer                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐ │ │
│  │  │  REST API    │  │  RPC (JSON)  │  │  SignalR (Real-time)     │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. P2P Network Layer

The P2P layer handles peer discovery, connection management, and message propagation.

**Key responsibilities:**
- Peer discovery via DNS seeds and hardcoded nodes
- Connection management (handshake, version negotiation)
- Block and transaction propagation
- Mempool synchronization

**Key classes:**
- `NetworkPeer` — Represents a connected peer
- `PeerConnector` — Manages outbound connections
- `PeerDiscovery` — Handles peer discovery
- `BlockPuller` — Downloads blocks from peers

### 2. Consensus Engine

The consensus engine validates blocks and transactions according to ZEEV consensus rules.

**Key responsibilities:**
- Block validation (PoW, transactions, scripts)
- Transaction validation (signatures, double-spend)
- UTXO set management
- Chain reorganization

**Key classes:**
- `ConsensusManager` — Main consensus coordinator
- `ConsensusRules` — Collection of validation rules
- `CoinView` — UTXO set abstraction
- `FasterCoindb` — FASTER KV-based coin database

**Consensus Rules:**
| Rule | Description |
|------|-------------|
| `CheckPosBlockSignatureRule` | Validates PoW block signatures |
| `CheckBlockMerkleRootRule` | Validates merkle tree root |
| `ValidateTransactionRule` | Validates transaction structure |
| `CheckScriptSigRule` | Validates Falcon signatures |

### 3. Mining (Proof of Work)

ZEEV uses a custom PoW algorithm called **HandShake** that combines multiple hash functions.

**PoW Algorithm:**
```
pad = prevBlock XOR treeRoot
PoW Hash = Blake2B-256( Blake2B-512(data) ‖ pad32 ‖ SHA3-256(data ‖ pad8) )
```

**Key classes:**
- `Miner` — Block template creation and mining
- `PowMining` — PoW-specific mining logic
- `ZEEVLWMA` — Linear Weighted Moving Average difficulty adjustment

**Difficulty Adjustment:**
- Target timespan: 20 minutes (60 blocks)
- Algorithm: LWMA with burst protection
- Adjusts every 60 blocks

### 4. Block Store

The block store manages persistent storage of blocks and chain state.

**Key responsibilities:**
- Block persistence
- Chain state management
- Block retrieval and indexing

**Key classes:**
- `BlockRepository` — Block storage abstraction
- `ChainRepository` — Chain state persistence
- `BlockStoreManager` — High-level block operations

### 5. Wallet Manager

The wallet manager handles key management, transaction creation, and balance tracking.

**Key responsibilities:**
- Falcon key pair generation and storage
- Transaction building and signing
- Balance calculation
- HD wallet derivation

**Key classes:**
- `WalletManager` — Main wallet coordinator
- `WalletTransactionHandler` — Transaction creation
- `FalconKey` — Post-quantum key management
- `ZeevSecret` — Encrypted private key storage

### 6. Data Storage Layer

ZEEV supports multiple storage backends for different purposes.

| Storage | Technology | Purpose |
|---------|-----------|---------|
| FASTER KV | Microsoft.FASTER | Coin database (UTXO set) |
| LevelDB | Google.LevelDB | Chain state, block index |
| RocksDB | Facebook.RocksDB | Alternative chain storage |
| SQLite | Microsoft.Data.Sqlite | Wallet storage |

**FASTER KV Details:**
- High-performance key-value store
- Log-structured design for fast writes
- Checkpoint/recovery support
- Used for coin database due to superior performance

### 7. API Layer

ZEEV provides multiple interfaces for external interaction.

| API | Protocol | Port | Purpose |
|-----|----------|------|---------|
| REST API | HTTP/JSON | 30566 | Modern API for applications |
| RPC | JSON-RPC | 31350 | Bitcoin-compatible RPC |
| SignalR | WebSocket | - | Real-time notifications |

## Data Flow

### Block Processing Flow

```
1. New block received from P2P network
         │
         ▼
2. Block header validation (PoW check)
         │
         ▼
3. Block body validation (transactions)
         │
         ▼
4. Transaction validation (Falcon signatures)
         │
         ▼
5. UTXO set update (FASTER KV)
         │
         ▼
6. Block stored in Block Store
         │
         ▼
7. Chain state updated
         │
         ▼
8. Block propagated to peers
```

### Transaction Flow

```
1. Transaction created (wallet or RPC)
         │
         ▼
2. Transaction signed with Falcon-512
         │
         ▼
3. Transaction validated (signatures, inputs)
         │
         ▼
4. Transaction added to mempool
         │
         ▼
5. Transaction propagated to peers
         │
         ▼
6. Transaction included in block (mining)
```

## Feature Modules

ZEEV uses a modular architecture where features are implemented as independent modules.

### Core Features

| Feature | Description |
|---------|-------------|
| `Blockcore.Features.Consensus` | Consensus rules and validation |
| `Blockcore.Features.BlockStore` | Block persistence |
| `Blockcore.Features.Miner` | Mining functionality |
| `Blockcore.Features.Wallet` | Wallet management |
| `Blockcore.Features.MemoryPool` | Transaction mempool |
| `Blockcore.Features.RPC` | JSON-RPC interface |

### Optional Features

| Feature | Description |
|---------|-------------|
| `Blockcore.Features.ColdStaking` | Cold staking (not used in ZEEV) |
| `Blockcore.Features.Diagnostic` | Diagnostics and health checks |
| `Blockcore.Features.Notifications` | Event notifications |

## Configuration System

ZEEV uses a hierarchical configuration system:

1. **Command line arguments** (highest priority)
2. **Configuration file** (`node.config`)
3. **Default values** (lowest priority)

Configuration is managed by `NodeSettings` class which handles:
- Network selection (mainnet/testnet)
- Data directory resolution
- Feature registration
- Dependency injection setup

## Dependency Injection

ZEEV uses Microsoft.Extensions.DependencyInjection for modular composition.

**Service registration example:**
```csharp
services.AddSingleton<IConsensusManager, ConsensusManager>();
services.AddSingleton<IBlockRepository, BlockRepository>();
services.AddTransient<IFalconKey, FalconKey>();
```

## Logging

ZEEV uses NLog for logging with configurable targets and levels.

**Log levels:**
- `Trace` — Detailed debugging
- `Debug` — Development debugging
- `Information` — Normal operations
- `Warning` — Potential issues
- `Error` — Errors that need attention
- `Fatal` — Critical failures

## Performance Considerations

### FASTER KV Performance
- Uses memory-mapped files for fast access
- Checkpoint every N blocks for recovery
- Configurable log size and device settings

### Block Validation
- Parallel transaction validation where possible
- Script evaluation cache for repeated scripts
- Batch UTXO lookups

### Network
- Connection pooling for peer communication
- Async I/O for all network operations
- Configurable peer limits

## Security Architecture

### Cryptographic Stack
- **Signatures:** Falcon-512 (post-quantum)
- **Hashing:** SHA-3 (Keccak) + Blake2B
- **Encryption:** ChaCha20-Poly1305
- **Key Derivation:** Argon2id

See [Cryptography](./cryptography.md) for details.

### Network Security
- Peer authentication via version handshake
- Transaction signature validation
- Block PoW validation
- Rate limiting and DDoS protection

## Extensibility

ZEEV is designed to be extensible:

1. **Custom networks** — Implement `Network` base class
2. **Custom consensus rules** — Implement `ConsensusRule`
3. **Custom features** — Implement `Feature` base class
4. **Custom storage** — Implement storage interfaces

## Further Reading

- [Cryptography](./cryptography.md) — Quantum-resistant cryptographic stack
- [Network Specification](./network-specification.md) — Consensus parameters
- [API Reference](./api-reference.md) — REST and RPC API
- [Contributing](./contributing.md) — How to contribute
