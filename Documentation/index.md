# ZEEV Documentation

Welcome to the ZEEV blockchain documentation. This documentation provides comprehensive information about the ZEEV network, its architecture, and how to contribute.

## 📚 Documentation Index

### Getting Started
- [**Getting Started**](./getting-started.md) — Build, run, and interact with ZEEV node
  - Prerequisites and installation
  - Building from source
  - Running the node
  - Command line options
  - Data directory structure

### Understanding ZEEV
- [**Architecture Overview**](./architecture.md) — How ZEEV works internally
  - System architecture diagram
  - Core components (P2P, Consensus, Mining, Wallet)
  - Data flow and processing
  - Feature modules
  - Storage layer (FASTER KV, LevelDB)

- [**Cryptography**](./cryptography.md) — Quantum-resistant cryptographic stack
  - Falcon-512 post-quantum signatures
  - SHA-3 and Blake2B hash functions
  - HandShake PoW algorithm
  - ChaCha20-Poly1305 encryption
  - Argon2id key derivation
  - Address generation

- [**Network Specification**](./network-specification.md) — Complete technical specification
  - Consensus parameters
  - Network configuration (ports, magic bytes)
  - Address formats (Base58, Bech32)
  - Transaction structure
  - Block structure
  - Fee structure
  - Money units (ZEEV, Photon, Pulse, Planck)

### Development
- [**Coding Style**](./coding-style.md) — C# coding conventions
  - Formatting rules
  - Naming conventions
  - Code organization
  - Best practices

- [**Testing Guidelines**](./testing-guidelines.md) — How to write tests
  - Test naming conventions
  - Unit testing with xUnit and Moq
  - Integration testing
  - Test data builders
  - Code coverage targets

- [**Contributing**](./contributing.md) — How to contribute to ZEEV
  - Development workflow
  - Pull request process
  - Code review guidelines
  - Reporting issues

### Operations
- [**API Reference**](./api-reference.md) — REST and RPC API documentation
  - Blockchain API
  - Wallet API
  - Mining API
  - Node API
  - RPC commands

- [**Release Process**](./release-process.md) — How releases are made
  - Version numbering
  - Release workflow
  - Hotfix process
  - Automated releases

- [**Troubleshooting**](./troubleshooting.md) — Common issues and solutions
  - Build issues
  - Runtime issues
  - Wallet issues
  - Mining issues
  - Network issues
  - Performance tuning

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **README** | [../README.md](../README.md) |
| **CHANGELOG** | [../CHANGELOG.md](../CHANGELOG.md) |
| **LICENSE** | [../LICENSE](../LICENSE) |
| **Source Code** | [src/](../src/) |

## 🛡️ Quantum Resistance

ZEEV is a **quantum-resistant blockchain** using Falcon-512 post-quantum signatures. Learn more in the [Cryptography](./cryptography.md) documentation.

## 📊 Network Stats

| Parameter | Value |
|-----------|-------|
| Block Time | 20 seconds |
| Block Reward | 16 ZEEV |
| Max Supply | 1,013,000,000 ZEEV |
| Max TPS | ~60 |
| Signatures | Falcon-512 (post-quantum) |
| Hash Functions | SHA-3 + Blake2B |

See [Network Specification](./network-specification.md) for complete details.

## 🤝 Contributing

We welcome contributions! See [Contributing](./contributing.md) for guidelines.

## 📝 License

ZEEV is released under the [MIT License](../LICENSE).
