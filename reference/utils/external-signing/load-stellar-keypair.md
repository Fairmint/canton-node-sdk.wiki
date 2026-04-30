# loadStellarKeypair

Thin wrapper returning **`Keypair.fromSecret(secret)`**.

## Setup

```ts
import { loadStellarKeypair } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const keypair = loadStellarKeypair('STELLAR_SECRET_SEED_STRING');
```

## Parameters

- **`secret`** — **`S`-prefixed Stellar secret seed string.

## Returns

`Keypair`.

## Errors

Propagates **`stellar-base`** parsing exceptions when malformed.

## Source

[`src/utils/external-signing/stellar-utils.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/stellar-utils.ts)
