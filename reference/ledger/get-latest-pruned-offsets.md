# ledger.getLatestPrunedOffsets

Calls **GET** `/v2/state/latest-pruned-offsets`. Params schema is **`{}`** — pass **`{}`**.

**Receiver:** `await canton.ledger.getLatestPrunedOffsets`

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
const pruned = await canton.ledger.getLatestPrunedOffsets({});
```

## Parameters — `GetLatestPrunedOffsetsParams`

Empty object **`{}`**.

## Returns — `GetLatestPrunedOffsetsResponse`

OpenAPI payload with latest pruned offsets per Canton semantics.

## Auth and party

Standard bearer auth.

## Source

[`operations/v2/state/get-latest-pruned-offsets.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/state/get-latest-pruned-offsets.ts)
