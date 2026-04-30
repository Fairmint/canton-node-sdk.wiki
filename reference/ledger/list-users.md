# ledger.listUsers

Calls **GET** `/v2/users` exposing **`pageSize`**, **`pageToken`** (`operations/v2/users/list-users.ts`).

**Receiver:** `await canton.ledger.listUsers`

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
const page = await canton.ledger.listUsers({ pageSize: 50 });
```

## Parameters — `ListUsersParams`

Optional **`pageSize`**, **`pageToken`**.

## Returns — `ListUsersResponse`

Paged **`users`** arrays plus **`nextPageToken`** per Canton semantics.

## Auth and party

Admin-scope bearer enumerating identities Canton exposes participant-wide.

## Source

[`operations/v2/users/list-users.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/users/list-users.ts)
