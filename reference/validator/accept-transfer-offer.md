# acceptTransferOffer

`acceptTransferOffer` exercises acceptance workflows referencing contract identifiers surfaced [`listTransferOffers`](reference/validator/list-transfer-offers)—receiver persona executes POST accepting counterpart obligations atomically.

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

Receiver: `canton.validator.acceptTransferOffer`.

## Minimal example

```ts
const res = await canton.validator.acceptTransferOffer({
  contractId: '<offer-contract-id>',
});
console.log(res.accepted_offer_contract_id);
```

## Parameters

- `contractId` *(required, string)* — Offer contract identifier embedded REST path segments referencing inbound proposal awaiting acceptance.

## Returns

- `accepted_offer_contract_id` *(string)* — Canonical identifier referencing exercised contract correlating ledger acceptance transitions.

## Errors and pitfalls

- Accepting expired offers yields descriptive HTTP failures—cross-check [`getTransferOfferStatus`](reference/validator/get-transfer-offer-status).

## Auth and party

Bearer token binding receiver wallet identity authorized settling inbound obligations referencing Canton ACS visibility expectations.

## See also

- [`rejectTransferOffer`](reference/validator/reject-transfer-offer)

## Source

[`src/clients/validator-api/operations/v0/wallet/transfer-offers/accept.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/wallet/transfer-offers/accept.ts) on GitHub.
