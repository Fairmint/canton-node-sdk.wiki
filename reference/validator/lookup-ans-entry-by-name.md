# lookupAnsEntryByName

`lookupAnsEntryByName` resolves catalogue rows identical to [`lookupAnsEntryByParty`](reference/validator/lookup-ans-entry-by-party) but keyed lexically.

## Setup

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'devnet',
  provider: '5n',
  partyId: 'OWN_PARTY_ID',
});
```

## Import and receiver

```ts
import { Canton } from '@fairmint/canton-node-sdk';
```

Receiver: `canton.validator.lookupAnsEntryByName`.

## Minimal example

```ts
const entry = await canton.validator.lookupAnsEntryByName({ name: 'my-app' });
```

## Parameters

- `name` *(required, string)* — Exact advertised alias inserted URL-encoded into the REST route.

## Returns

Scan-proxy JSON exposing resolved metadata for the given name.

## Errors and pitfalls

- Missing registrations bubble HTTP failures surfaced via usual SDK exception wrappers.

## Auth and party

Bearer token authorized against validator scan-proxy GET endpoints.

## See also

- [`lookupAnsEntryByParty`](reference/validator/lookup-ans-entry-by-party)

## Source

[`src/clients/validator-api/operations/v0/ans/lookup-by-name.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/ans/lookup-by-name.ts) on GitHub.
