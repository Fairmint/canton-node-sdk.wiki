# ledger.getTransactionById

Calls **POST** `/v2/updates/transaction-by-id`. Body **`GetTransactionByIdParams`**: **`updateId`**, **`transactionFormat`** (**eventFormat** + **`transactionShape`** per **`TransactionFormatSchema`**).

**Receiver:** `await canton.ledger.getTransactionById`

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
const tx = await canton.ledger.getTransactionById({
  updateId: 'UPDATE_ID',
  transactionFormat: {
    transactionShape: 'TRANSACTION_SHAPE_LEDGER_EFFECTS',
    eventFormat: { filtersByParty: {}, verbose: true },
  },
});
```

## Parameters — `GetTransactionByIdParams`

See **`schemas/operations/updates.ts`** — **`updateId`**, **`transactionFormat`** required.

## Returns — `GetTransactionByIdResponse`

OpenAPI transaction JSON.

## Auth and party

Read-as visibility for filtered parties inside **`transactionFormat.eventFormat`**.

## See also

- [`getTransactionByOffset`](../get-transaction-by-offset)

## Source

[`operations/v2/updates/get-transaction-by-id.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/updates/get-transaction-by-id.ts)
