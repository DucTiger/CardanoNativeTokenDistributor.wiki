<html><head></head><body><h1>Cardano Native Token Distributor</h1>
<h2>Overview</h2>
<p>The Cardano Native Token Distributor API allows developers to integrate a staking-like reward distribution system into their applications. This API enables wallets to claim their allocated native tokens based on an epoch-based distribution schedule, reducing UTXO congestion and minimizing transaction fees.</p>
<h2>Base URL</h2>
<pre><code>https://api.affiso.net/v1
</code></pre>
<h2>Authentication</h2>
<p>All API calls require authentication using an API key. Include the key in the <code inline="">Authorization</code> header:</p>
<pre><code>Authorization: Bearer YOUR_API_KEY
</code></pre>
<h2>Endpoints</h2>
<h3>1. Get User Distribution Info</h3>
<p>Retrieve the token distribution status for a specific wallet.</p>
<p><strong>Endpoint:</strong></p>
<pre><code>GET /distribution/{wallet_address}
</code></pre>
<p><strong>Request Parameters:</strong></p>

Parameter | Type | Description
-- | -- | --
wallet_address | string | Cardano wallet address


<p>For higher limits, contact <code inline="">support@affiso.net</code>.</p>
<hr>
<h2>Contact &amp; Support</h2>
<ul>
<li>Documentation: <a href="https://affiso.net/">https://affiso.net</a></li>
<li>Telegram: <a href="https://t.me/TIGERViewVN">Tiger View</a></li>
<li>Email: <code inline="">duc.tigerpool@gmail.com</code></li>
</ul></body></html># Cardano Native Token Distributor - API Documentation

## Overview
The Cardano Native Token Distributor API allows developers to integrate a staking-like reward distribution system into their applications. This API enables wallets to claim their allocated native tokens based on an epoch-based distribution schedule, reducing UTXO congestion and minimizing transaction fees.

## Base URL
```
https://api.affiso.net/v1
```

## Authentication
All API calls require authentication using an API key. Include the key in the `Authorization` header:
```
Authorization: Bearer YOUR_API_KEY
```

## Endpoints

### 1. Get User Distribution Info
Retrieve the token distribution status for a specific wallet.

**Endpoint:**
```
GET /distribution/{wallet_address}
```

**Request Parameters:**
| Parameter      | Type   | Description                      |
|--------------|--------|----------------------------------|
| wallet_address | string | Cardano wallet address |

**Response:**
```json
{
  "wallet_address": "addr1q...xyz",
  "allocated_tokens": 5000,
  "last_claim_epoch": 450,
  "current_epoch": 455,
  "claimable_tokens": 250
}
```

---

### 2. Claim Tokens
Allows a wallet to claim its accumulated token rewards.

**Endpoint:**
```
POST /claim
```

**Request Body:**
```json
{
  "wallet_address": "addr1q...xyz",
  "signature": "signed_message",
  "current_epoch": 455
}
```

**Response:**
```json
{
  "transaction_id": "tx_hash_12345",
  "claimed_tokens": 250,
  "new_last_claim_epoch": 455
}
```

*Note: Users must sign a message with their wallet to verify ownership and prevent franken addresses.*

---

### 3. Get Contract Address
Retrieve the Cardano smart contract address for token distribution.

**Endpoint:**
```
GET /contract-address
```

**Response:**
```json
{
  "contract_address": "addr1q...abc"
}
```

---

### 4. Get System Status
Check the API and blockchain synchronization status.

**Endpoint:**
```
GET /status
```

**Response:**
```json
{
  "api_status": "online",
  "blockchain_sync": "99.8%",
  "latest_epoch": 455
}
```

---

## SDK Integration

### JavaScript SDK Usage
Install the SDK:
```bash
npm install cardano-native-token-distributor-sdk
```

Example Usage:
```javascript
const TokenDistributor = require('cardano-native-token-distributor-sdk');
const distributor = new TokenDistributor('YOUR_API_KEY');

distributor.claimTokens('addr1q...xyz', 'signed_message', 455)
  .then(response => console.log("Transaction submitted:", response.transaction_id))
  .catch(error => console.error("Error:", error));
```

---

## Webhooks
### Token Claim Event
Webhook to notify when a user claims tokens.

**Webhook Payload:**
```json
{
  "wallet_address": "addr1q...xyz",
  "claimed_tokens": 250,
  "transaction_id": "tx_hash_12345"
}
```

---

## Rate Limits
| Plan       | Requests per Minute |
|-----------|--------------------|
| Free      | 60                 |
| Premium   | 500                |
| Enterprise | 5000               |

For higher limits, contact `support@affiso.net`.

---

## Contact & Support
- Documentation: [https://affiso.net/](https://affiso.net)
- Telegram: [Tiger View](https://t.me/TIGERViewVN)
- Email: `duc.tigerpool@gmail.com`