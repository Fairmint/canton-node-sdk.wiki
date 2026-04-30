# withdrawTransferOffer

`withdrawTransferOffer` walks back offers created [`createTransferOffer`](reference/validator/create-transfer-offer) prior counterpart acceptance—ideal cancellation UX referencing [`listTransferOffers`](reference/validator/list-transfer-offers).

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

Receiver: `canton.validator.withdrawTransferOffer`.

## Minimal example

```ts
const res = await canton.validator.withdrawTransferOffer({
  contractId: '<offer-contract-id>',
});
console.log(res.withdrawn_offer_contract_id);
```

## Parameters

- `contractId` *(required, string)* — Offer contract identifier sender withdraws referencing outbound ledger workflows awaiting counterpart acceptance.

## Returns

- `withdrawn_offer_contract_id` *(string)* — Echo correlating withdrawn transitions surfaced explorers referencing instrumentation dashboards.

## Errors and pitfalls

- Withdrawing already-settled offers yields descriptive HTTP failures—confirm ACS watchers verifying terminal states beforehand.

## Auth and party

Bearer token binding sender wallet identity exercising Canton authorization referencing outbound obligations exclusively belonging caller personas.

## See also

- [`getTransferOfferStatus`](reference/validator/get-transfer-offer-status)

## Source

[`src/clients/validator-api/operations/v0/wallet/transfer-offers/withdraw.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/wallet/transfer-offers/withdraw.ts) on GitHub.
