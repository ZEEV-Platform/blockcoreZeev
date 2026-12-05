# ZEEV API Reference

ZEEV provides two API interfaces for interacting with the node:

- **REST API** — Modern HTTP/JSON API (port 30566)
- **RPC API** — Bitcoin-compatible JSON-RPC (port 31350)

---

## REST API

Base URL: `http://localhost:30566/api`

### Blockchain

#### Get Block by Hash

```http
GET /api/blockchain/block?hash={hash}
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| hash | string | Block hash |

**Response:**
```json
{
  "hash": "000000000000000000...",
  "height": 100000,
  "version": 1,
  "previousBlockHash": "000000000000000000...",
  "merkleRoot": "...",
  "time": 1701234567,
  "nonce": 12345,
  "bits": "1d00ffff",
  "difficulty": 1.0,
  "chainwork": "...",
  "tx": ["txid1", "txid2"]
}
```

#### Get Block by Height

```http
GET /api/blockchain/block?height={height}
```

#### Get Best Block Hash

```http
GET /api/blockchain/getbestblockhash
```

#### Get Block Count

```http
GET /api/blockchain/getblockcount
```

#### Get Transaction

```http
GET /api/blockchain/transaction?txid={txid}
```

#### Get Balance

```http
GET /api/blockchain/balance?address={address}
```

---

### Wallet

#### Create Wallet

```http
POST /api/wallet/create
Content-Type: application/json

{
  "name": "mywallet",
  "password": "securepassword",
  "mnemonic": "optional existing mnemonic",
  "passphrase": "optional passphrase"
}
```

**Response:**
```json
{
  "mnemonic": "word1 word2 word3 ...",
  "network": "ZEEV"
}
```

#### Get Wallet Balance

```http
GET /api/wallet/balance?walletName={name}
```

#### Send Transaction

```http
POST /api/wallet/send
Content-Type: application/json

{
  "walletName": "mywallet",
  "password": "securepassword",
  "recipients": [
    {
      "destinationAddress": "P...",
      "amount": "1.5"
    }
  ],
  "feeType": "medium"
}
```

**Response:**
```json
{
  "transactionId": "txid...",
  "outputs": [...]
}
```

#### Get Wallet History

```http
GET /api/wallet/history?walletName={name}&skip={skip}&take={take}
```

#### Get Unused Address

```http
GET /api/wallet/unusedaddress?walletName={name}
```

---

### Mining

#### Start Mining

```http
POST /api/mining/startmining
Content-Type: application/json

{
  "walletName": "mywallet",
  "walletPassword": "securepassword",
  "miningAddress": "P..."
}
```

#### Stop Mining

```http
POST /api/mining/stopmining
```

#### Get Mining Info

```http
GET /api/mining/getmininginfo
```

**Response:**
```json
{
  "blocks": 100000,
  "currentBlockSize": 1500000,
  "currentBlockTx": 250,
  "difficulty": 1.0,
  "networkHashPerSec": 1000000,
  "isMining": true
}
```

---

### Node

#### Get Node Status

```http
GET /api/node/status
```

**Response:**
```json
{
  "agent": "ZEEV",
  "version": "2.0.0",
  "network": "ZEEV",
  "state": "Running",
  "currentTime": 1701234567,
  "bestPeerHeight": 100000,
  "headers": 100000,
  "blocks": 100000,
  "connections": 8
}
```

#### Get Connection Count

```http
GET /api/node/connectioncount
```

#### Get Peers

```http
GET /api/node/peers
```

---

## RPC API

Base URL: `http://localhost:31350`

Authentication: HTTP Basic Auth (if configured)

### Blockchain RPCs

#### getblockchaininfo

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getblockchaininfo",
  "params": []
}
```

#### getblock

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getblock",
  "params": ["blockhash", verbosity]
}
```

#### getblockcount

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getblockcount",
  "params": []
}
```

#### getblockhash

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getblockhash",
  "params": [height]
}
```

#### gettxout

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "gettxout",
  "params": ["txid", n, includeMempool]
}
```

---

### Network RPCs

#### getpeerinfo

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getpeerinfo",
  "params": []
}
```

#### getconnectioncount

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getconnectioncount",
  "params": []
}
```

#### addnode

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "addnode",
  "params": ["node", "add|remove|onetry"]
}
```

---

### Mining RPCs

#### getmininginfo

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getmininginfo",
  "params": []
}
```

#### generate

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "generate",
  "params": [nblocks, maxtries]
}
```

#### generatetoaddress

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "generatetoaddress",
  "params": [nblocks, address, maxtries]
}
```

---

### Wallet RPCs

#### getbalance

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getbalance",
  "params": ["account", minconf]
}
```

#### getnewaddress

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "getnewaddress",
  "params": ["account"]
}
```

#### sendtoaddress

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "sendtoaddress",
  "params": ["address", amount, "comment", "commentto"]
}
```

#### listtransactions

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "listtransactions",
  "params": ["account", count, skip]
}
```

---

### Utility RPCs

#### help

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "help",
  "params": ["command"]
}
```

#### stop

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "stop",
  "params": []
}
```

---

## Error Codes

| Code | Description |
|:----:|-------------|
| -1 | Miscellaneous error |
| -2 | Invalid address or key |
| -3 | Invalid parameter |
| -4 | Wallet error |
| -5 | Invalid amount |
| -6 | Insufficient funds |
| -7 | RPC in warm-up |
| -8 | Server is in initial block download |

---

## Rate Limiting

The REST API implements rate limiting to prevent abuse:

| Endpoint | Limit |
|----------|-------|
| General | 100 requests/minute |
| Wallet | 30 requests/minute |
| Mining | 10 requests/minute |

---

## Authentication

### REST API

By default, the REST API has no authentication. For production use, configure authentication in `node.config`:

```ini
apiusername=admin
apipassword=securepassword
```

### RPC API

Configure RPC authentication in `node.config`:

```ini
rpcuser=admin
rpcpassword=securepassword
```

---

## Examples

### cURL Examples

#### Get Block Count

```bash
curl http://localhost:30566/api/blockchain/getblockcount
```

#### Get Balance

```bash
curl http://localhost:30566/api/wallet/balance?walletName=mywallet
```

#### Send Transaction

```bash
curl -X POST http://localhost:30566/api/wallet/send \
  -H "Content-Type: application/json" \
  -d '{
    "walletName": "mywallet",
    "password": "securepassword",
    "recipients": [{"destinationAddress": "P...", "amount": "1.0"}]
  }'
```

#### RPC: Get Blockchain Info

```bash
curl --user admin:password \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getblockchaininfo","params":[]}' \
  http://localhost:31350
```

---

## Related Documentation

- [Getting Started](./getting-started.md) — Build and run instructions
- [Architecture](./architecture.md) — System architecture
- [Network Specification](./network-specification.md) — Network parameters
