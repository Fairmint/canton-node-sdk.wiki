# listAnsEntries

`listAnsEntries` backs dashboards scanning registered Canton ecosystem participants — responses follow the validator ANS listing schema.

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

Receiver: `canton.validator.listAnsEntries`.

## Minimal example

```ts
const catalog = await canton.validator.listAnsEntries();
```

## Parameters

None.

## Returns

ANS listing JSON from the validator `/entry/all` route.

## Errors and pitfalls

- Pagination-heavy catalogs might truncate depending on validator tuning—cross-check REST explorer docs.

## Auth and party

Bearer credentials permitting catalogue enumeration.

## See also

- [`lookupAnsEntryByParty`](reference/validator/lookup-ans-entry-by-party)

## Source

[`src/clients/validator-api/operations/v0/ans/list-entries-proxy.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/ans/list-entries-proxy.ts) on GitHub.
