# ledger.getTransactionByOffset

Calls **POST** `/v2/updates/transaction-by-offset`. **`GetTransactionByOffsetParams`**: **`offset`** (number), **`transactionFormat`**.

**Receiver:** `await canton.ledger.getTransactionByOffset`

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
const tx = await canton.ledger.getTransactionByOffset({
  offset: 42,
  transactionFormat: {
    transactionShape: 'TRANSACTION_SHAPE_ACS_DELTA',
    eventFormat: { filtersByParty: {}, verbose: false },
  },
});
```

## Parameters — `GetTransactionByOffsetParams`

From **`GetTransactionByOffsetParamsSchema`**.

## Returns — `GetTransactionByOffsetResponse`

OpenAPI JSON.

## Auth and party

Bearer; **`filtersByParty`** must scope visible stakeholders.

## See also

- [`getTransactionById`](../get-transaction-by-id)

## Source

[`operations/v2/updates/get-transaction-by-offset.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/updates/get-transaction-by-offset.ts)
