# ledger.getLedgerEnd

Calls **GET** `/v2/state/ledger-end`. **`GetLedgerEndParams`** is **`{}`**.

**Receiver:** `await canton.ledger.getLedgerEnd`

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
const { offset } = await canton.ledger.getLedgerEnd({});
```

## Parameters — `GetLedgerEndParams`

Empty object **`{}`**.

## Returns — `GetLedgerEndResponse`

Includes **`offset`** (number) used by [`subscribeToUpdates`](../subscribe-to-updates), [`getActiveContracts`](../get-active-contracts), completion cursors.

## Auth and party

Bearer token.

## See also

- [`subscribeToUpdates`](../subscribe-to-updates)

## Source

[`operations/v2/state/get-ledger-end.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/state/get-ledger-end.ts)
