# ledger.listUserRights

Adds **`identity-provider-id=`** empty query identical **`getUser`** (`list-user-rights.ts`).

**Receiver:** `await canton.ledger.listUserRights`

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
const r = await canton.ledger.listUserRights({ userId: 'alice' });
```

## Parameters — `ListUserRightsParams`

- **`userId`** *(required)*

## Returns — `ListUserRightsResponse`

Rights enumeration (`rights` entries typed Canton codegen exports).

## Auth and party

Readable identities aligning bearer **`ParticipantAdmin`** or delegated ACL nuances Canton exposes.

## Source

[`operations/v2/users/list-user-rights.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/users/list-user-rights.ts)
