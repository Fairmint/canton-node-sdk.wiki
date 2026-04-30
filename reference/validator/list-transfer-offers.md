# listTransferOffers

`listTransferOffers` surfaces pending versus terminal offers enabling dashboards referencing [`acceptTransferOffer`](reference/validator/accept-transfer-offer), [`rejectTransferOffer`](reference/validator/reject-transfer-offer), [`withdrawTransferOffer`](reference/validator/withdraw-transfer-offer).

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

Receiver: `canton.validator.listTransferOffers`.

## Minimal example

```ts
const { offers } = await canton.validator.listTransferOffers();
```

## Parameters

None.

## Returns

- `offers` *(array)* — Each row includes `contract_id`, counterpart `receiver_party_id`, decimal-string `amount`, memo `description`, expiry `expires_at`, `tracking_id`, optional string `status`.

## Errors and pitfalls

- Empty arrays distinguish cleanly from wallet-not-ready flows—cross-check [`getUserStatus`](reference/validator/get-user-status).

## Auth and party

Bearer token binding Canton wallet persona referencing OAuth scopes minted previously provisioning identities.

## See also

- [`createTransferOffer`](reference/validator/create-transfer-offer)

## Source

[`src/clients/validator-api/operations/v0/wallet/transfer-offers/list.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/wallet/transfer-offers/list.ts) on GitHub.
