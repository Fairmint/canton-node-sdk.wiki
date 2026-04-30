# getDsoPartyId

`getDsoPartyId` answers governance lookups referencing [`getInstrument`](reference/validator/get-instrument) metadata referencing instrument admins.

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

Receiver: `canton.validator.getDsoPartyId`.

## Minimal example

```ts
const { dso_party_id } = await canton.validator.getDsoPartyId();
```

## Parameters

None.

## Returns

Object exposing:

- `dso_party_id` *(string)* — Canonical operator identifier required when validating splice disclosures offline.

## Errors and pitfalls

- Rare partial outages manifest when validator snapshot caches stale—refresh Canton topology watchers concurrently.

## Auth and party

Authenticated bearer token—endpoint sits behind scan-proxy GET semantics identical across deployments.

## See also

- [`getRegistryInfo`](reference/validator/get-registry-info)

## Source

[`src/clients/validator-api/operations/v0/scan-proxy/get-dso-party-id.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/scan-proxy/get-dso-party-id.ts) on GitHub.
