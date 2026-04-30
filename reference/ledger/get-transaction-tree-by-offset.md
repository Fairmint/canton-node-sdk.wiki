# ledger.getTransactionTreeByOffset

Path **`{offset}`** uses **`offset`** string (not necessarily numeric formatting Canton expects — supply ledger offset representation verbatim). Same **`verbose`** / **`parties`** merge as [`getTransactionTreeById`](../get-transaction-tree-by-id).

**Receiver:** `await canton.ledger.getTransactionTreeByOffset`

## Setup

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'devnet',
  provider: '5n',
  partyId: 'OWN_PARTY_ID',
});
```

## Minimal example

```ts
const tree = await canton.ledger.getTransactionTreeByOffset({
  offset: '1000',
});
```

## Parameters — `GetTransactionTreeByOffsetParams`

**`offset`** string, optional **`verbose`**, **`parties`**.

## Returns — `GetTransactionTreeByOffsetResponse`

OpenAPI transaction tree JSON.

## Auth and party

Same party-merge semantics as by-id variant.

## Source

[`operations/v2/updates/get-transaction-tree-by-offset.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/updates/get-transaction-tree-by-offset.ts)
