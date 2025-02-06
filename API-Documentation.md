Welcome to the CardanoNativeTokenDistributor wiki!
<h1 data-pm-slice="1 1 []"><span>Cardano Native Token Distributor - API Documentation</span></h1><h2><span>Overview</span></h2><p><span>The Cardano Native Token Distributor API enables developers to integrate a staking-like reward distribution system into their applications. This API allows wallets to claim their allocated native tokens based on an epoch-based distribution schedule, reducing UTXO congestion and minimizing transaction fees while preventing Franken Address issues.</span></p><h2><span>Base URL</span></h2><pre><code><span>https://api.cardano-native-token-distributor.com/v1</span></code></pre><h2><span>Authentication</span></h2><p><span>All API calls require authentication using an API key. Include the key in the </span><code><span>Authorization</span></code><span> header:</span></p><pre><code><span>Authorization: Bearer YOUR_API_KEY</span></code></pre><h2><span>Endpoints</span></h2><h3><span>1. Validate Wallet Address</span></h3><p><span>Checks if a wallet address is valid and prevents Franken Address issues.</span></p><p><span><strong>Endpoint:</strong></span></p><pre><code><span>POST /validate-address</span></code></pre><p><span><strong>Request Body:</strong></span></p><pre><code><span>{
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

<p><span>For higher limits, contact </span><code><span>support@cardano-native-token-distributor.com</span></code><span>.</span></p><div><hr></div><h2></h2>

Contact & Support

Telegram: https://t.me/TIGERpool