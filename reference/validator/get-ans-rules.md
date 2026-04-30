# getAnsRules

`getAnsRules` inspects ANS rule snapshots powering moderation workflows—supply cached identifiers when you already fetched governance artifacts earlier.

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

Receiver: `canton.validator.getAnsRules`.

## Minimal example

```ts
const rules = await canton.validator.getAnsRules({
  cached_ans_rules_contract_id: '<prior-contract-id>',
  cached_ans_rules_domain_id: '<sync-domain>',
});
```

## Parameters

Both optional hints forwarded verbatim:

- `cached_ans_rules_contract_id`
- `cached_ans_rules_domain_id`

## Returns

Scan-proxy JSON documenting wrapped governance contracts controlling ANS evolution.

## Errors and pitfalls

- Omit hints entirely when performing cold reads—the validator computes freshest identifiers automatically.

## Auth and party

Bearer token capable of hitting validator scan-proxy POST endpoints.

## See also

- [`createAnsEntry`](reference/validator/create-ans-entry)

## Source

[`src/clients/validator-api/operations/v0/ans/get-rules.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/ans/get-rules.ts) on GitHub.
