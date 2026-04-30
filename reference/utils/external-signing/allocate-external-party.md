# allocateExternalParty

`allocateExternalParty` wraps **`ledgerClient.allocateExternalParty`** with **`synchronizer`**, **`identityProviderId`**, **`onboardingTransactions`**, **`multiHashSignatures`**.

Typically invoked after **`generateExternalPartyTopology`** + signing workflow (`createExternalParty` composes these automatically).

## Setup

```ts
import { allocateExternalParty } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'NETWORK_NAME',
  partyId: 'PARTY_ID',
});
```

## Minimal example

```ts
await allocateExternalParty({
  ledgerClient: canton.ledger,
  synchronizerId: 'SYNCHRONIZER_ID',
  identityProviderId: 'IDENTITY_PROVIDER_ID',
  onboardingTransactions: [{ transaction: 'BASE64_TX' }],
  multiHashSignatures: SIGNATURES_PLACEHOLDER,
});
```

## Parameters

`AllocateExternalPartyOptions` — mirrors ledger operation:

- `ledgerClient` *(required)*
- `synchronizerId` *(required)*
- `identityProviderId` *(required)*
- `onboardingTransactions` *(optional)*
- `multiHashSignatures` *(optional)*

## Returns

`Promise<AllocateExternalPartyResponse>` — Ledger allocate payload (`partyId`, etc.).

## Errors

Propagates **`ApiError`** from **`allocateExternalParty`**.

## Auth and party

Requires ledger credentials authorized for external-party onboarding endpoints.

## See also

- [`createExternalParty`](../create-external-party)
- [`generateExternalPartyTopology`](../generate-external-party-topology)

## Source

[`src/utils/external-signing/allocate-external-party.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/allocate-external-party.ts)
