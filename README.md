# x402-fetch

<p align="center">
  <img src="social/card.png" alt="x402-fetch" width="100%">
</p>

Drop-in fetch wrapper that auto-pays HTTP 402 endpoints on Abstract.

One function. Wraps native `fetch()`, detects 402 responses, signs the payment, retries with the payment header. Zero config required.

## Install

```bash
npm install x402-fetch viem
```

`viem` is a peer dependency. You need it for wallet creation.

## Quick Start

```typescript
import { createX402Fetch } from "x402-fetch";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { abstractTestnet } from "viem/chains";

const wallet = createWalletClient({
  account: privateKeyToAccount("0x..."),
  chain: abstractTestnet,
  transport: http(),
});

const x402fetch = createX402Fetch(wallet);

// Use like normal fetch. Payments handled automatically.
const res = await x402fetch("https://api.example.com/premium-data");
const data = await res.json();
```

## Custom EVM example: Chain 138

The wrapper also works with custom `viem` chains. For example, a Chain 138
buyer can pay an x402-compatible route on **DeFi Oracle Meta Mainnet**
(`eip155:138`) with a normal wallet client:

```typescript
import { createX402Fetch } from "x402-fetch";
import { createWalletClient, defineChain, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const chain138 = defineChain({
  id: 138,
  name: "DeFi Oracle Meta Mainnet",
  nativeCurrency: { name: "ETH", symbol: "ETH", decimals: 18 },
  rpcUrls: {
    default: { http: ["https://rpc-http-pub.d-bis.org"] },
  },
  blockExplorers: {
    default: { name: "DBIS Explorer", url: "https://explorer.d-bis.org" },
  },
});

const wallet = createWalletClient({
  account: privateKeyToAccount("0x..."),
  chain: chain138,
  transport: http(),
});

const x402fetch = createX402Fetch(wallet, {
  onPayment: (details) => {
    console.log(`Paying ${details.amount} on ${details.network}`);
  },
});

const res = await x402fetch("https://x402.d-bis.org/api/catalog");
```

## Atomic x402 compatibility

Some merchants expose a standard x402 challenge but fulfill the invoice
through a broader **atomic intent** path, where settlement and downstream
delivery may involve an additional executor or filler. That still fits this
wrapper well because it only handles:

1. detecting the `402 Payment Required` challenge,
2. signing the ERC-3009 payload,
3. retrying with the payment header.

The merchant remains free to validate that header against either direct
settlement or an intent-driven corridor.

## How it works

1. Your code calls `x402fetch()` exactly like `fetch()`
2. If the server responds 200, the response passes through unchanged
3. If the server responds 402 Payment Required, the wrapper reads the payment requirements from the response body
4. It signs an ERC-3009 `transferWithAuthorization` using your viem wallet client
5. It retries the original request with the signed payment in the `X-PAYMENT` header (base64 JSON)

The server's facilitator verifies the signature and settles the payment onchain. Your code just gets the response.

## API Reference

### `createX402Fetch(wallet, config?)`

Returns a fetch function that handles 402 payment flows automatically.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `wallet` | `WalletClient` | A viem wallet client with an account and chain attached |
| `config` | `X402Config` | Optional configuration (see below) |

**Returns:** `(input: string \| URL \| Request, init?: RequestInit) => Promise<Response>`

### Types

```typescript
interface PaymentRequirements {
  x402Version: number;
  scheme: string;
  network: string;
  amount: string;
  asset: string;
  recipient: string;
  extra?: { name?: string; description?: string };
}

interface PaymentDetails {
  url: string;
  amount: string;
  asset: string;
  recipient: string;
  network: string;
  name?: string;
  description?: string;
}

interface X402Config {
  maxPayment?: string;
  onPayment?: (details: PaymentDetails) => void | Promise<void>;
}
```

## Configuration

### `maxPayment`

Set a ceiling on automatic payments. If a server requests more than this amount, the wrapper throws instead of signing.

```typescript
const x402fetch = createX402Fetch(wallet, {
  maxPayment: "0.01", // in token units
});
```

### `onPayment`

Callback invoked before each payment is signed. Useful for logging, analytics, or user confirmation flows.

```typescript
const x402fetch = createX402Fetch(wallet, {
  onPayment: (details) => {
    console.log(`Paying ${details.amount} to ${details.recipient} for ${details.name}`);
  },
});
```

## Part of the Abstract Developer Toolkit

| Tool | What it does |
|------|-------------|
| [abstract-audit](https://github.com/LoserLab/abstract-audit) | Catch EVM incompatibilities in your Solidity contracts |
| **x402-fetch** (this package) | Auto-pay HTTP 402 endpoints on Abstract |
| [abstract-gas](https://github.com/LoserLab/abstract-gas) | Estimate gas costs on Abstract vs Ethereum |

## Author

Created by [**Heathen**](https://x.com/heathenft)

Built in [Mirra](https://mirra.app)

## License

MIT License

Copyright (c) 2026 Heathen
