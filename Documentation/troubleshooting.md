# Troubleshooting

This document covers common issues and their solutions when working with ZEEV.

## Build Issues

### .NET SDK Not Found

**Error:**
```
The .NET SDK is not installed or cannot be found.
```

**Solution:**
1. Install .NET 11.0 SDK from [dotnet.microsoft.com](https://dotnet.microsoft.com/download)
2. Verify installation: `dotnet --version`
3. Restart terminal/IDE

### NuGet Restore Fails

**Error:**
```
Unable to load the service index for source https://api.nuget.org/v3/index.json
```

**Solution:**
1. Check internet connection
2. Clear NuGet cache: `dotnet nuget locals all --clear`
3. Try restore again: `dotnet restore`

### Build Fails with Missing References

**Error:**
```
The type or namespace name 'X' could not be found
```

**Solution:**
```bash
# Clean and rebuild
dotnet clean
dotnet restore
dotnet build
```

### FASTER KV Build Error

**Error:**
```
The name 'FasterKV' does not exist in the current context
```

**Solution:**
Ensure `Microsoft.FASTER.Core` package is restored:
```bash
dotnet restore src/Features/Blockcore.Features.Consensus/Blockcore.Features.Consensus.csproj
```

---

## Runtime Issues

### Node Won't Start

**Symptoms:** Node exits immediately after starting.

**Solution:**
1. Check logs in `~/.blockcore/zeev/log/` (Linux) or `%APPDATA%\Blockcore\zeev\log\` (Windows)
2. Check port conflicts:
   ```bash
   # Linux/macOS
   netstat -tlnp | grep 4927
   
   # Windows
   netstat -ano | findstr 4927
   ```
3. Try different ports:
   ```bash
   dotnet run -- --port=4928 --rpcport=31351 --apiport=30567
   ```

### Out of Memory

**Symptoms:** Node crashes with `OutOfMemoryException`.

**Solution:**
1. Increase system memory
2. Reduce FASTER KV log size in configuration:
   ```ini
   coindblogsize=16
   ```
3. Close other applications

### Database Corruption

**Symptoms:** Errors related to coin database or chain state.

**Solution:**
1. Stop the node
2. Delete the corrupted database:
   ```bash
   # Linux/macOS
   rm -rf ~/.blockcore/zeev/coins/
   
   # Windows
   rmdir /s /q %APPDATA%\Blockcore\zeev\coins\
   ```
3. Restart the node — it will re-sync the coin database

### Connection Issues

**Symptoms:** Node shows 0 connections.

**Solution:**
1. Check firewall settings — allow port 4927
2. Add peers manually:
   ```bash
   dotnet run -- --addnode=peer1.example.com:4927 --addnode=peer2.example.com:4927
   ```
3. Check DNS seeds are accessible
4. Verify network connectivity

---

## Wallet Issues

### Cannot Create Wallet

**Error:**
```
Failed to create wallet
```

**Solution:**
1. Ensure wallet name is unique
2. Check disk space
3. Verify password meets requirements
4. Check logs for detailed error

### Cannot Send Transaction

**Error:**
```
Insufficient funds
```

**Solution:**
1. Verify balance: `GET /api/wallet/balance?walletName=mywallet`
2. Check for pending transactions
3. Ensure amount + fee doesn't exceed balance
4. Wait for coinbase maturity (3000 blocks for mined coins)

### Lost Password

**Solution:**
If you have your mnemonic phrase:
1. Delete the wallet file
2. Recreate wallet using the mnemonic:
   ```json
   POST /api/wallet/create
   {
     "name": "mywallet",
     "password": "newpassword",
     "mnemonic": "your mnemonic words here"
   }
   ```

**Warning:** Without the mnemonic phrase, funds cannot be recovered.

---

## Mining Issues

### Mining Not Starting

**Symptoms:** Mining shows as not active.

**Solution:**
1. Ensure wallet is unlocked
2. Verify mining address is valid
3. Check node is fully synced
4. Verify sufficient connections

### Low Hash Rate

**Symptoms:** Hash rate is lower than expected.

**Solution:**
1. Check CPU usage — other processes may be consuming resources
2. Verify HandShake algorithm is being used
3. Check system thermals — CPU may be throttling
4. Consider using dedicated mining hardware

### Blocks Not Accepted

**Symptoms:** Mined blocks are rejected by network.

**Solution:**
1. Verify node is synced to latest block
2. Check block timestamp is not too far in future
3. Verify difficulty target is correct
4. Check for consensus rule violations in logs

---

## Network Issues

### Slow Sync

**Symptoms:** Initial block download is very slow.

**Solution:**
1. Check internet connection speed
2. Increase max connections:
   ```bash
   dotnet run -- --maxconnections=50
   ```
3. Use fast-sync if available
4. Ensure SSD storage for chain data

### Chain Reorganization

**Symptoms:** Blocks are being reorganized frequently.

**Solution:**
1. This is normal during initial sync
2. Wait for more confirmations
3. Check for network forks
4. Verify you're on the correct network (mainnet vs testnet)

---

## API Issues

### API Not Responding

**Symptoms:** API requests timeout or fail.

**Solution:**
1. Verify API is enabled:
   ```bash
   dotnet run -- --api=1 --apiport=30566
   ```
2. Check firewall allows port 30566
3. Verify node is running and synced
4. Check API logs

### RPC Authentication Failed

**Error:**
```
401 Unauthorized
```

**Solution:**
1. Verify credentials in `node.config`:
   ```ini
   rpcuser=admin
   rpcpassword=yourpassword
   ```
2. Ensure correct authentication method (Basic Auth)
3. Restart node after config changes

---

## Log Analysis

### Log Locations

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\Blockcore\zeev\log\` |
| Linux | `~/.blockcore/zeev/log/` |
| macOS | `~/.blockcore/zeev/log/` |

### Log Levels

Configure in `node.config`:
```ini
loglevel=Debug    # Trace, Debug, Information, Warning, Error, Critical
```

### Common Log Messages

| Message | Meaning | Action |
|---------|---------|--------|
| `Block received` | New block from peer | Normal |
| `Transaction received` | New transaction | Normal |
| `Block validation failed` | Invalid block | Check peer |
| `Connection refused` | Peer rejected connection | Check firewall |
| `Database error` | Storage issue | Check disk space |

---

## Performance Tuning

### Increase Throughput

```ini
# In node.config
maxblocksize=2000000
mempoolcapacity=100000000
maxmempoolsize=300
```

### Reduce Memory Usage

```ini
# In node.config
coindblogsize=16
maxconnections=25
dbcache=100
```

### Faster Initial Sync

```ini
# In node.config
dbcache=2000
maxconnections=50
```

---

## Getting Help

### Before Asking

1. Check this troubleshooting guide
2. Search existing issues on GitHub
3. Check log files for error details
4. Note your environment (OS, .NET version, ZEEV version)

### Providing Information

When asking for help, include:

- **OS and version** — Windows 11, Ubuntu 22.04, etc.
- **ZEEV version** — `dotnet run -- --version`
- **.NET version** — `dotnet --version`
- **Log output** — Relevant log entries
- **Configuration** — `node.config` (redact sensitive data)
- **Steps to reproduce** — How to trigger the issue

### Support Channels

- **GitHub Issues** — Bug reports
- **GitHub Discussions** — Questions and help
- **Documentation** — Check other docs first

---

## Related Documentation

- [Getting Started](./getting-started.md) — Build and run instructions
- [Architecture](./architecture.md) — System architecture
- [Network Specification](./network-specification.md) — Network parameters
