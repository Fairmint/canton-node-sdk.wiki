# stellarPublicKeyToHex

Returns **`keypair.rawPublicKey().toString('hex')`**.

## Setup

```ts
import { generateStellarKeypair, stellarPublicKeyToHex } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const hex = stellarPublicKeyToHex(generateStellarKeypair());
console.log(hex);
```

## Parameters

- **`keypair`** — **`Keypair`** whose raw public bytes convert to lowercase hex without **`0x`**.

## Returns

`string` — Hex-encoded raw key (**64** chars).

## Source

[`src/utils/external-signing/stellar-utils.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/stellar-utils.ts)
