Welcome to the CardanoNativeTokenDistributor wiki!
<h1 data-pm-slice="1 3 []"><span>Cardano Native Token Distributor</span></h1><h2><span>Overview</span></h2><p><span>The Cardano Native Token Distributor API enables developers to integrate a staking-like reward distribution system into their applications. This API allows wallets to claim their allocated native tokens based on an epoch-based distribution schedule, reducing UTXO congestion and minimizing transaction fees while preventing Franken Address issues.</span></p><h2><span>Base URL</span></h2><pre><code><span>https://api.cardano-native-token-distributor.com/v1</span></code></pre><h2><span>Authentication</span></h2><p><span>All API calls require authentication using an API key. Include the key in the </span><code><span>Authorization</span></code><span> header:</span></p><pre><code><span>Authorization: Bearer YOUR_API_KEY</span></code></pre><h2><span>Endpoints</span></h2><h3><span>1. Validate Wallet Address</span></h3><p><span>Checks if a wallet address is valid and prevents Franken Address issues.</span></p><p><span><strong>Endpoint:</strong></span></p><pre><code><span>POST /validate-address</span></code></pre><p><span><strong>Request Body:</strong></span></p><pre><code><span>{
  "wallet_address": "addr1q...xyz"
}</span></code></pre><p><span><strong>Response (Valid Address):</strong></span></p><pre><code><span>{
  "valid": true,
  "wallet_type": "Enterprise",
  "recommended": "addr1v...abc"
}</span></code></pre><p><span><strong>Response (Invalid Address - Franken Address Detected):</strong></span></p><pre><code><span>{
  "valid": false,
  "error": "Franken Address detected. Use a clean Enterprise Address."
}</span></code></pre><div><hr></div><h3><span>2. Get User Distribution Info</span></h3><p><span>Retrieve the token distribution status for a specific wallet.</span></p><p><span><strong>Endpoint:</strong></span></p><pre><code><span>GET /distribution/{wallet_address}</span></code></pre><p><span><strong>Request Parameters:</strong></span></p>
Parameter | Type | Description
-- | -- | --
wallet_address | string | Cardano wallet address

<p><span>For higher limits, contact </span><code><span>support@cardano-native-token-distributor.com</span></code><span>.</span></p><div><hr></div><h2><span>Contact &amp; Support</span></h2><ul data-spread="false"><li><p><span>Documentation: </span><span><a disabled="true">https://docs.cardano-native-token-distributor.com</a></span></p></li><li><p><span>Discord: </span><a href="https://discord.gg/cardano-dev" disabled="false"><span>Cardano Dev Community</span></a></p></li><li><p><span>Email: </span><code><span>support@cardano-native-token-distributor.com</span></code></p></li></ul>Cardano Native Token Distributor - API Documentation

Overview

The Cardano Native Token Distributor API enables developers to integrate a staking-like reward distribution system into their applications. This API allows wallets to claim their allocated native tokens based on an epoch-based distribution schedule, reducing UTXO congestion and minimizing transaction fees while preventing Franken Address issues.

Base URL

https://api.cardano-native-token-distributor.com/v1

Authentication

All API calls require authentication using an API key. Include the key in the Authorization header:

Authorization: Bearer YOUR_API_KEY

Endpoints

1. Validate Wallet Address

Checks if a wallet address is valid and prevents Franken Address issues.

Endpoint:

POST /validate-address

Request Body:

{
  "wallet_address": "addr1q...xyz"
}

Response (Valid Address):

{
  "valid": true,
  "wallet_type": "Enterprise",
  "recommended": "addr1v...abc"
}

Response (Invalid Address - Franken Address Detected):

{
  "valid": false,
  "error": "Franken Address detected. Use a clean Enterprise Address."
}

2. Get User Distribution Info

Retrieve the token distribution status for a specific wallet.

Endpoint:

GET /distribution/{wallet_address}

Request Parameters:

Parameter

Type

Description

wallet_address

string

Cardano wallet address

Response:

{
  "wallet_address": "addr1q...xyz",
  "allocated_tokens": 5000,
  "last_claim_epoch": 450,
  "current_epoch": 455,
  "claimable_tokens": 250
}

3. Secure Token Claim

Ensures a valid wallet address is used and prevents Franken Address issues.

Endpoint:

POST /secure-claim

Request Body:

{
  "wallet_address": "addr1q...xyz",
  "current_epoch": 455,
  "preferred_address": "addr1v...abc"
}

Response:

{
  "transaction_id": "tx_hash_67890",
  "claimed_tokens": 500,
  "new_last_claim_epoch": 455
}

4. Get Contract Address

Retrieve the Cardano smart contract address for token distribution.

Endpoint:

GET /contract-address

Response:

{
  "contract_address": "addr1q...abc"
}

5. Get System Status

Check the API and blockchain synchronization status.

Endpoint:

GET /status

Response:

{
  "api_status": "online",
  "blockchain_sync": "99.8%",
  "latest_epoch": 455
}

SDK Integration

JavaScript SDK Usage

Install the SDK:

npm install cardano-native-token-distributor-sdk

Example Usage:

const TokenDistributor = require('cardano-native-token-distributor-sdk');
const distributor = new TokenDistributor('YOUR_API_KEY');

distributor.claimTokens('addr1q...xyz', 455, 'addr1v...abc')
  .then(response => console.log("Transaction submitted:", response.transaction_id))
  .catch(error => console.error("Error:", error));

Webhooks

Token Claim Event

Webhook to notify when a user claims tokens.

Webhook Payload:

{
  "wallet_address": "addr1q...xyz",
  "claimed_tokens": 250,
  "transaction_id": "tx_hash_12345"
}

Rate Limits

Plan

Requests per Minute

Free

60

Premium

500

Enterprise

5000

For higher limits, contact duc.tigerpool@gmail.com.

Contact & Support

Telegram: https://t.me/TIGERpool