# listTokenStandardTransfers

`listTokenStandardTransfers` complements [`createTokenStandardTransfer`](reference/validator/create-token-standard-transfer) polling dashboards enumerating outstanding versus settled flows referencing identical tracking identifiers.

## Setup

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'devnet',
  provider: '5n',
  partyId: 'OWN_PARTY_ID',
});
```

## Import and receiver

```ts
import { Canton } from '@fairmint/canton-node-sdk';
```

Receiver: `canton.validator.listTokenStandardTransfers`.

## Minimal example

```ts
const list = await canton.validator.listTokenStandardTransfers();
```

## Parameters

None.

## Returns

Wallet-internal JSON enumerating token-standard transfer rows—structures mirror wallet OpenAPI snapshots bundled release-to-release (inspect generator typings alongside canton-node-sdk distribution).

## Errors and pitfalls

- Empty arrays distinguish cleanly from wallet-not-ready states—cross-check [`getUserStatus`](reference/validator/get-user-status).

## Auth and party

Bearer token binding Canton wallet identity referencing OAuth scopes minted previously.

## See also

- [`createTokenStandardTransfer`](reference/validator/create-token-standard-transfer)

## Source

[`src/clients/validator-api/operations/v0/wallet/token-standard/transfers/list.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/wallet/token-standard/transfers/list.ts) on GitHub.
