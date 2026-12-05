# Getting Started with ZEEV

This guide will help you build, run, and interact with the ZEEV blockchain node.

## Prerequisites

### Required Software

- **.NET 11.0 SDK** or later — [Download here](https://dotnet.microsoft.com/download)
- **Git** — [Download here](https://git-scm.com/)
- **Visual Studio 2022** (optional) — or any compatible IDE (VS Code, Rider)

### Supported Platforms

| Platform | Architecture | Status |
|----------|-------------|--------|
| Windows | x64 | ✅ Fully supported |
| Linux | x64 | ✅ Fully supported |
| macOS | x64/ARM64 | ✅ Supported |

## Building from Source

### 1. Clone the Repository

```bash
git clone https://github.com/blockcorezeevsecurity/blockcorezeevsecurity.git
cd blockcorezeevsecurity
```

### 2. Restore Dependencies

```bash
cd src
dotnet restore Blockcore.sln
```

### 3. Build the Solution

```bash
dotnet build Blockcore.sln --configuration Release
```

### 4. Run the Node

```bash
cd Node/Blockcore.Node
dotnet run --configuration Release -- --chain=ZEEV
```

#### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `--chain=ZEEV` | Network to connect to | ZEEV |
| `--testnet` | Connect to testnet | false |
| `--server` | Enable RPC server | false |
| `--rpcport=<port>` | RPC server port | 31350 |
| `--apiport=<port>` | REST API port | 30566 |
| `--port=<port>` | P2P network port | 4927 |
| `--datadir=<path>` | Data directory path | ~/.blockcore/zeev |

### Example: Running with Custom Data Directory

```bash
dotnet run --configuration Release -- --chain=ZEEV --datadir=/data/zeev --server --rpcport=31350
```

## Running Tests

### Unit Tests

```bash
cd src
dotnet test --filter "FullyQualifiedName!~IntegrationTests"
```

### Integration Tests

```bash
cd src
dotnet test --filter "FullyQualifiedName~IntegrationTests"
```

### All Tests

```bash
cd src
dotnet test
```

## Project Structure

```
blockcorezeevsecurity/
├── Documentation/           # This documentation
├── src/
│   ├── Blockcore.sln        # Solution file
│   ├── Blockcore/           # Core blockchain library
│   ├── Networks/
│   │   └── Blockcore.Networks.ZEEV/  # ZEEV network definition
│   ├── Features/            # Feature modules
│   │   ├── Blockcore.Features.Consensus/
│   │   ├── Blockcore.Features.Wallet/
│   │   ├── Blockcore.Features.Miner/
│   │   └── ...
│   ├── Node/
│   │   └── Blockcore.Node/  # Node executable
│   ├── TESTZEEV/            # ZEEV-specific tests
│   ├── TESTZEEVTPS/         # TPS benchmarking
│   ├── TESTFalcon/          # Falcon cryptography tests
│   └── TESTHandshake/       # PoW HandShake tests
├── .github/workflows/       # CI/CD pipelines
├── README.md
├── CHANGELOG.md
└── LICENSE
```

## Data Directory

When you run the node for the first time, it creates a data directory:

| Platform | Default Path |
|----------|-------------|
| Windows | `%APPDATA%\Blockcore\zeev` |
| Linux | `~/.blockcore/zeev` |
| macOS | `~/.blockcore/zeev` |

### Data Directory Contents

```
zeev/
├── blocks/          # Downloaded block data
├── chain/           # Chain state (UTXO set, etc.)
├── coins/           # Coin database (FASTER KV store)
├── log/             # Log files
├── wallet/          # Wallet files
└── node.config      # Configuration file
```

## Configuration File

You can create a `node.config` file in the data directory:

```ini
# Network settings
server=1
rpcport=31350
apiport=30566

# Mining settings
mine=1
mine.address=<your_zeev_address>

# Logging
loglevel=Information
```

## Next Steps

- [Architecture Overview](./architecture.md) — Understand how ZEEV works
- [Cryptography](./cryptography.md) — Learn about quantum-resistant cryptography
- [Network Specification](./network-specification.md) — Consensus rules and parameters
- [API Reference](./api-reference.md) — REST API documentation
- [Contributing](./contributing.md) — How to contribute to ZEEV
