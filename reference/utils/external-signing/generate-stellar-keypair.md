# generateStellarKeypair

Returns **`Keypair.random()`**.

## Setup

```ts
import { generateStellarKeypair } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const keypair = generateStellarKeypair();
console.log(keypair.publicKey());
```

## Parameters

None.

## Returns

`Keypair`.

## Source

[`src/utils/external-signing/stellar-utils.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/stellar-utils.ts)
