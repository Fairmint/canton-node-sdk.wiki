# dumpParticipantIdentities

`dumpParticipantIdentities` returns identity blobs used when diagnosing Canton participant connectivity, fingerprints, or HA setups.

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

Receiver: `canton.validator.dumpParticipantIdentities`.

## Minimal example

```ts
const ids = await canton.validator.dumpParticipantIdentities();
console.log(ids);
```

## Parameters

None.

## Returns

JSON body from the validator participant-identities endpoint. The SDK highlights `id` among participant identifiers—use this payload alongside Canton ops tooling rather than parsing casually.

## Errors and pitfalls

- **403/401**: Token lacks participant-identities scope.

## Auth and party

Requires bearer credentials permitted for participant introspection on this validator.

## See also

- [`submitExternalPartyTopology`](reference/validator/submit-external-party-topology)

## Source

[`src/clients/validator-api/operations/v0/admin/dump-participant-identities.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/admin/dump-participant-identities.ts) on GitHub.
