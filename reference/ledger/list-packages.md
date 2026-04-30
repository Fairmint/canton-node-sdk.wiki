# ledger.listPackages

Lists hashed **`package_id`** entries advertised via **`GET /v2/packages`**.

**Receiver:** `await canton.ledger.listPackages()`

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
const pkgs = await canton.ledger.listPackages();
```

## Parameters

No parameters — invoke **`()`**.

## Returns — `ListPackagesResponse`

Array/`packageIds` style listing depending on Canton version typings—consult SDK **`schemas/api`** for authoritative arrays.

## Errors and pitfalls

Empty participant archives yield zero-length responses—not necessarily failures.

## Auth and party

Standard bearer authorization envelope.

## See also

- [`getPackageStatus`](../get-package-status)

## Source

[`operations/v2/packages/get.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/packages/get.ts)
