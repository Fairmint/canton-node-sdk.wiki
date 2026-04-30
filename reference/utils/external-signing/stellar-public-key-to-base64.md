# stellarPublicKeyToBase64

Delegates to **`wrapEd25519PublicKeyInDER(Keypair.rawPublicKey())`** then **`toString('base64')`**.

Use before **`generateExternalPartyTopology`** **`publicKey.keyData`** payloads.

## Setup

```ts
import { Keypair } from '@stellar/stellar-base';
import { stellarPublicKeyToBase64 } from '@fairmint/canton-node-sdk';

const keypair = Keypair.random();
```

## Minimal example

```ts
const encoded = stellarPublicKeyToBase64(keypair);
console.log(encoded);
```

## Parameters

- **`keypair`** — **`Keypair`** from **`@stellar/stellar-base`**.

## Returns

`string` — Base64 DER SubjectPublicKeyInfo blob.

## Errors

Propagates **`ValidationError`** from **`wrapEd25519PublicKeyInDER`** when raw key malformed.

## Source

[`src/utils/external-signing/stellar-utils.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/stellar-utils.ts)
