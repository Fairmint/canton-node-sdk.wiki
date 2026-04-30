# ledger.deleteUser

Calls **DELETE** `/v2/users/{userId}`.

**Receiver:** `await canton.ledger.deleteUser`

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
await canton.ledger.deleteUser({ userId: 'alice' });
```

## Parameters — `DeleteUserParams`

- **`userId`** *(required string)*

## Returns — `DeleteUserResponse`

Deletion acknowledgement JSON.

## Auth and party

Admin-scope bearer token.

## Source

[`operations/v2/users/delete-user.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/users/delete-user.ts)
