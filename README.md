# ZEEV Network - Blockcore Implementation

## Overview

ZEEV is a blockchain network built on the Blockcore framework, implementing a proof-of-work consensus mechanism with specific parameters tailored for the ZEEV ecosystem. This repository contains the core network implementation and comprehensive testing and benchmarking tools.

---

## 🛡️ Post-Quantum Cryptography — Quantum Resistant by Design

> **ZEEV is a quantum-resistant blockchain.** Unlike legacy chains that rely on classical elliptic-curve cryptography (vulnerable to Shor's algorithm on a future quantum computer), ZEEV uses the **Falcon** post-quantum signature scheme as its **sole transaction signing algorithm** — not as an add-on, but as the foundation.

Falcon is a **NIST-standardized** post-quantum digital signature scheme (**FIPS 206**), based on lattice mathematics (NTRU) and Fast-Fourier Transform. It is resistant to both classical and quantum attacks, including Shor's algorithm and quantum Fourier sampling.

| Parameter | Falcon-512 |
|-----------|-----------|
| Security level | NIST Level 1 (equivalent to AES-128) |
| Public key size | 897 bytes |
| Signature size | 690 bytes |
| Secret key size | 1281 bytes |
| OID | `1.3.9999.3.1` |

**Why this matters:** When a sufficiently powerful quantum computer becomes available, it will be able to break ECDSA, Ed25519, and other classical signature schemes used by Bitcoin and most blockchains. ZEEV is already protected — every transaction is signed with Falcon, which is provably resistant to quantum attacks.

---

## Key Features

### Cryptographic Algorithms

#### Digital Signatures
| Algorithm | Type | Quantum Resistant | Usage |
|-----------|------|:-:|-------|
| **Falcon-512** | Lattice-based (NTRU + FFT) | ✅ **Yes** | All ZEEV transaction signing and verification |

#### Hash Functions
| Algorithm | Output | Usage |
|-----------|--------|-------|
| **Blake2B-256** | 256-bit | Block hashing, transaction IDs, merkle trees, witness commitments |
| **Blake2B-512** | 512-bit | Proof-of-Work handshake (combined hash) |
| **Blake2B-160** | 160-bit | Address generation (Hash160 = SHA3-256 → Blake2B-160) |
| **SHA3-256** | 256-bit | Proof-of-Work handshake, double-hash (Hash256), Hash160 input |
| **SHA3-512** | 512-bit | BIP39 mnemonic seed derivation (HMAC-SHA3-512 + PBKDF2) |
| **SHAKE256** | XOF | Falcon signature key generation and randomization |

> **Note:** All SHA-3 variants (224, 256, 384, 512) are available as script opcodes (`OP_SHA3224`, `OP_SHA3256`, `OP_SHA3384`, `OP_SHA3512`) for use in ZEEV transaction scripts. ZEEV does **not** use SHA-2 (SHA256/SHA512) — the entire codebase uses SHA-3 (Keccak) exclusively.

#### Symmetric Encryption & Key Derivation
| Algorithm | Parameters | Usage |
|-----------|-----------|-------|
| **ChaCha20-Poly1305** | 256-bit key, 96-bit nonce, 128-bit tag | AEAD encryption for encrypted private keys (BIP38) |
| **Argon2id** | 256-bit output, 6 threads, 256 MB memory, 5 iterations | Password-based key derivation for encrypted secrets |

#### Proof-of-Work Hash (HandShake)
The ZEEV PoW hash combines multiple algorithms for enhanced security:
```
pad = prevBlock XOR treeRoot
PoW Hash = Blake2B-256( Blake2B-512(data) ‖ pad32 ‖ SHA3-256(data ‖ pad8) )
```
This multi-algorithm approach provides additional resistance against single-algorithm weaknesses.

### Network Specifications

- **Coin Ticker**: ZEEV
- **Consensus Algorithm**: Proof of Work (PoW)
- **Block Time**: 20 seconds
- **Block Size**: 2 MB maximum
- **Block Reward**: 16 ZEEV
- **Maximum Supply**: 1,013,000,000 ZEEV
- **Subsidy Decrease**: 0.05 ZEEV per subsidy decrease (~2 months)
- **Subsidy Interval**: 262980 blocks
- **Target Difficulty Time**: 20 minutes (60 blocks)

### Network Parameters

#### Mainnet (ZEEVMain)
- **Default Port**: 4927
- **RPC Port**: 31350
- **API Port**: 30566
- **Magic Bytes**: 0x7a656576 ("zeev")
- **Bech32 Prefix**: "zv"
- **Coinbase Maturity**: 3000
- **Confirmation Window**: 131490

#### Testnet (ZEEVTest)
- **Default Port**: 4927
- **RPC Port**: 31350
- **API Port**: 30566
- **Magic Bytes**: 0x7665657a ("veez")
- **Bech32 Prefix**: "zv"
- **Coinbase Maturity**: 1
- **Confirmation Window**: 13149

### Block and Transaction Specifications

- **Maximum Block Size**: 2 MB
- **Maximum Block Weight**: 8 MB
- **Maximum Transaction Weight**: 0.8 MB
- **Minimum Transaction Fee Rate**: 200 planck
- **Maximum Transaction Fee**: 100,000,000 planck (1 ZEEV)
- **Minimum Relay Fee Rate**: 200 planck
- **Minimum Block Fee Rate**: 200 planck
- **Theoretical Max TPS**: ~60 TPS (based on 2MB blocks, 20s block time, ~1680 bytes per transaction with Falcon signatures)

### Address Formats

#### Base58 Prefixes
- **Public Key Address**: 80 (P prefix)
- **Script Address**: 142 (p prefix)
- **Private Key**: 125 (M prefix)
- **Extended Public Key**: 0x776f6c66
- **Extended Private Key**: 0x666c6f77

#### Bech32 Addresses
- **Prefix**: "zv"
- **Witness Public Key**: Supported
- **Witness Script**: Supported

### Money Unit
- **ZEEV**: 100000000 (Full coin)
- **Photon**: 100000 (0.001 ZEEV)
- **Pulse**: 100 (0.000001 ZEEV)
- **Planck**: 1 (0.00000001 ZEEV)

## Architecture

### Core Components

#### 1. Network Implementation
- **Blockcore.Networks.ZEEV**: ZEEV network configuration and consensus
- **ZEEVMain**: Mainnet network configuration
- **ZEEVTest**: Testnet network configuration
- **ZEEVConsensus**: Custom consensus implementation
- **ZEEVLWMA**: Linear Weighted Moving Average difficulty adjustment

#### 2. Consensus Features
- **BIP34**: Height in coinbase (active from genesis)
- **BIP65**: CHECKLOCKTIMEVERIFY (active from genesis)
- **BIP66**: Strict signature validation (active from genesis)
- **CSV**: CHECKSEQUENCEVERIFY (always active)
- **Segwit**: Segregated Witness (always active)
- **Post-Quantum Signatures**: Falcon-512 lattice-based signatures for all transactions

## Testing and Benchmarking Suite

The project includes comprehensive testing and benchmarking tools for performance analysis and network validation.

### TPS Testing Suite (TESTZEEVTPS)

The `TESTZEEVTPS` project provides advanced transaction throughput testing capabilities:

#### Key Components

1. **RealTransactionGenerator**
   - Generates cryptographically valid signed transactions
   - Supports batch transaction generation
   - Provides transaction validation and analysis
   - Simulates realistic blockchain constraints
   - UTXO management and tracking

2. **TPSBenchmark**
   - Professional benchmarking using BenchmarkDotNet
   - Sequential and parallel transaction processing tests
   - Memory and hardware counter diagnostics
   - Configurable batch sizes (100, 1000, 5000 transactions)

3. **Performance Test Suite**
   - `TPSPerformanceTests.cs`: Comprehensive performance testing
   - `SimpleTpsTest.cs`: Basic TPS validation
   - `RealTransactionTPSTests.cs`: Real transaction-based TPS testing

#### Transaction Generation Features

- **Multiple Transaction Types**: Simple, complex, and high-volume transaction patterns
- **Configurable Parameters**: Input/output counts, fees, complexity levels
- **Real Signatures**: Full cryptographic signature validation
- **UTXO Management**: Automatic UTXO set updates and tracking
- **Block Simulation**: Simulate block generation with real constraints

#### Usage Examples

Run TPS benchmarks:
```bash
cd src/TESTZEEVTPS
dotnet run benchmark
```

Run quick TPS tests:
```bash
dotnet run quick
```

Run real transaction tests:
```bash
dotnet run real
```

Run comparison tests:
```bash
dotnet run compare
```

### Other Testing Tools

- **TESTZEEV**: Basic ZEEV network testing
- **TESTCompression**: Compression algorithm testing
- **TESTFalcon**: Falcon signature testing
- **TESTHandshake**: Network handshake testing

## Getting Started

### Prerequisites

- .NET 11.0 SDK or later
- Visual Studio 2022 or compatible IDE
- Git for version control

### Building the Project

For detailed build instructions and environment setup, please follow the official guide:
[Guide to Building and Running a ZEEV Node](https://github.com/orgs/ZEEV-Platform/discussions/8)

Additional guides, tips, and community tutorials can be found in the [ZEEV Platform Discussions](https://github.com/orgs/ZEEV-Platform/discussions).

### Running a ZEEV Node

For complete step-by-step instructions on configuring, synchronizing, and running a ZEEV node, refer to the [ZEEV Node Startup Guide](https://github.com/orgs/ZEEV-Platform/discussions/8).

Additional configuration options, troubleshooting tips, and community support are available in the [ZEEV Platform Discussions](https://github.com/orgs/ZEEV-Platform/discussions).

## Performance Analysis

The testing suite provides detailed performance metrics:

### Transaction Analysis
- Transaction size and fee analysis
- Script type distribution
- Space efficiency calculations
- Block constraint validation

### Block Generation Simulation
- Real-time block filling simulation
- Transaction throughput measurement
- Success rate analysis
- Performance bottleneck identification

### Benchmarking Results
The BenchmarkDotNet integration provides:
- Precise TPS measurements
- Memory allocation analysis
- Hardware counter metrics
- Performance regression detection

## Development

### Project Structure

```
src/
├── Blockcore.sln                    # Main solution file
├── Blockcore/                       # Core blockchain implementation
├── Networks/
│   └── Blockcore.Networks.ZEEV/     # ZEEV network implementation
├── TESTZEEVTPS/                     # TPS testing and benchmarking
│   ├── RealTransactionGenerator.cs  # Real transaction generation
│   ├── TPSBenchmark.cs             # BenchmarkDotNet tests
│   ├── TPSPerformanceTests.cs      # Performance test suite
│   └── Program.cs                  # Test runner
├── TESTZEEV/                       # Basic ZEEV testing
├── TESTCompression/                # Compression testing
├── TESTFalcon/                     # Falcon signature testing
└── TESTHandshake/                  # Handshake testing
```

### Key Classes

#### Network Implementation
- **ZEEVMain**: Mainnet configuration
- **ZEEVTest**: Testnet configuration
- **ZEEVConsensus**: Consensus rules and parameters

#### Testing Framework
- **RealTransactionGenerator**: Creates valid signed transactions
- **TransactionGenerationOptions**: Configures transaction parameters
- **SignedTransactionData**: Represents complete transaction data
- **TransactionAnalysis**: Provides transaction analysis metrics
- **BlockGenerationResult**: Block simulation results

### Extending the Testing Suite

To add new performance tests:

1. Create test classes in the `TESTZEEVTPS` project
2. Implement benchmark methods using BenchmarkDotNet attributes
3. Add test scenarios to the Program.cs runner
4. Use RealTransactionGenerator for realistic transaction data

## Deployment

### Production Build

1. Build in release mode:
2. Configure production settings
3. Deploy with monitoring and security measures

### Performance Monitoring

The testing suite generates comprehensive reports including:
- Transaction throughput metrics
- Memory usage analysis
- Hardware performance counters
- Block constraint compliance

## Contributing

1. Fork the repository
2. Create a feature branch
3. Implement changes with comprehensive tests
4. Run the TPS test suite to validate performance
5. Submit a pull request

### Code Standards
- Follow C# coding conventions
- Include performance tests for new features
- Document public APIs thoroughly
- Validate changes with the benchmarking suite

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Support

For support and questions:
- **GitHub Issues**: Report bugs and feature requests
- **Performance Issues**: Include TPS test results when reporting
- **Testing**: Use the comprehensive test suite for validation

---

*This documentation reflects the current ZEEV network implementation with comprehensive TPS testing and benchmarking capabilities. For detailed performance metrics and technical specifications, run the test suite and refer to the generated reports.*
