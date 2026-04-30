# ledger.getConnectedSynchronizers

Calls **GET** `/v2/state/connected-synchronizers` with query **`party`** (required) and optional **`participantId`**.

**Receiver:** `await canton.ledger.getConnectedSynchronizers`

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
const sync = await canton.ledger.getConnectedSynchronizers({
  party: canton.getPartyId(),
});
```

## Parameters — `GetConnectedSynchronizersParams`

- `party` *(required, string)*
- `participantId` *(optional, string)*

## Returns — `GetConnectedSynchronizersResponse`

OpenAPI JSON listing synchronizer connectivity.

## Auth and party

OAuth scope exposing participant topology introspection for **`party`**.

## Source

[`operations/v2/state/get-connected-synchronizers.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/state/get-connected-synchronizers.ts)
