# ledger.interactiveSubmissionAllocateParty

Wraps **`POST /v2/interactive-submission/allocate-party`** with **`InteractiveSubmissionAllocatePartyParams`** (optional **`partyIdHint`**, **`displayName`**, **`isLocal`** pieces mirrored into JSON).

**Receiver:** `await canton.ledger.interactiveSubmissionAllocateParty`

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
const party = await canton.ledger.interactiveSubmissionAllocateParty({
  partyIdHint: 'alice-interactive',
  displayName: 'Alice',
  isLocal: true,
});
```

## Parameters — `InteractiveSubmissionAllocatePartyParams`

Optional strings/boolean knobs aligning with **`InteractiveSubmissionAllocatePartyParamsSchema`**.

## Returns — `InteractiveSubmissionAllocatePartyResponse`

Includes **`party`** record (**party**, **`displayName`**, **`isLocal`**).

## Errors and pitfalls

Interactive endpoints honor Canton routing gates—ensure participant exposes interactive submission.

## Auth and party

Same bearer authorization envelope as other ledger REST surfaces.

## See also

- [`allocateParty`](../allocate-party)

## Source

[`operations/v2/interactive-submission/allocate-party.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/interactive-submission/allocate-party.ts)
