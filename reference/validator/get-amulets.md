# getAmulets

`getAmulets` surfaces ACS-backed wallet inventory needed before composing transfers or inspecting locking states—pairs naturally with [`getWalletBalance`](reference/validator/get-wallet-balance) aggregates.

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

Receiver: `canton.validator.getAmulets`.

## Minimal example

```ts
const holdings = await canton.validator.getAmulets();
console.log(holdings.amulets.length, holdings.locked_amulets.length);
```

## Parameters

None.

## Returns

- `amulets` *(array)* — Each row bundles nested contract metadata (`template_id`, `contract_id`, payload blobs), mining `round`, string quantities `accrued_holding_fee`, `effective_amount`.
- `locked_amulets` *(array)* — Same structural shape for coins temporarily locked by workflows.

## Errors and pitfalls

- Empty arrays simply indicate zero holdings—differentiate from wallet-not-installed flows via [`getUserStatus`](reference/validator/get-user-status).

## Auth and party

Bearer token tied to validator wallet identity; respects Canton visibility for acting party.

## See also

- [`getWalletBalance`](reference/validator/get-wallet-balance)

## Source

[`src/clients/validator-api/operations/v0/wallet/get-amulets.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/wallet/get-amulets.ts) on GitHub.
