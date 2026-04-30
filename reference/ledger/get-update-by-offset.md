# ledger.getUpdateByOffset

Calls **POST** `/v2/updates/update-by-offset`. **`GetUpdateByOffsetParams`**: **`offset`** number + **`updateFormat`** (**UpdateFormatSchema** — transactions / reassignments / topology toggles).

**Receiver:** `await canton.ledger.getUpdateByOffset`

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
const upd = await canton.ledger.getUpdateByOffset({
  offset: 100,
  updateFormat: {
    includeTransactions: {
      transactionShape: 'TRANSACTION_SHAPE_LEDGER_EFFECTS',
      eventFormat: { filtersByParty: {}, verbose: true },
    },
  },
});
```

## Parameters — `GetUpdateByOffsetParams`

Validated **`GetUpdateByOffsetParamsSchema`**.

## Returns — `GetUpdateByOffsetResponse`

OpenAPI **`JsUpdate`** / Canton **`Update`** JSON envelope depending codegen revision.

## Auth and party

Bearer; **`updateFormat`** scopes witnesses deterministically via Canton filtering semantics.

## See also

- [`getUpdateById`](../get-update-by-id)

## Source

[`operations/v2/updates/get-update-by-offset.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/updates/get-update-by-offset.ts)
