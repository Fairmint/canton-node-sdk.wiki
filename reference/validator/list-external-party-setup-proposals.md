# listExternalPartySetupProposals

`listExternalPartySetupProposals` helps reconcile proposal workflows (`contracts`) whenever onboarding spans validator pushes plus ledger acceptance windows.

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

Receiver: `canton.validator.listExternalPartySetupProposals`.

## Minimal example

```ts
const res = await canton.validator.listExternalPartySetupProposals();
console.log(res.contracts);
```

## Parameters

None.

## Returns

Validator JSON; SDK examples surface a `contracts` array for proposal workflows.

## Errors and pitfalls

- **Unauthorized**: Missing admin capabilities yields HTTP failures surfaced as `ApiError`.

## Auth and party

Bearer token with admin scope reading proposal queues.

## See also

- [`generateExternalPartyTopology`](reference/validator/generate-external-party-topology)

## Source

[`src/clients/validator-api/operations/v0/admin/list-external-party-setup-proposals.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/admin/list-external-party-setup-proposals.ts) on GitHub.
