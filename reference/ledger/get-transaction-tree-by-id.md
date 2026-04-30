# ledger.getTransactionTreeById

**GET** path substitutes **`{update-id}`**. **`GetTransactionTreeByIdParams`**: **`updateId`**, optional **`verbose`**, **`parties`**. SDK merges **`client.getPartyId()`** with **`parties`** for **`parties`** query repeats.

**Receiver:** `await canton.ledger.getTransactionTreeById`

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
const tree = await canton.ledger.getTransactionTreeById({
  updateId: 'UPDATE_ID',
});
```

## Parameters — `GetTransactionTreeByIdParams`

**`updateId`**, optional **`verbose`**, **`parties`**.

## Returns — `GetTransactionTreeByIdResponse`

Nested exercise/create/archive structure OpenAPI typing.

## Auth and party

Merged **`parties`** must align read-as grants.

## See also

- [`getTransactionTreeByOffset`](../get-transaction-tree-by-offset)

## Source

[`operations/v2/updates/get-transaction-tree-by-id.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/updates/get-transaction-tree-by-id.ts)
