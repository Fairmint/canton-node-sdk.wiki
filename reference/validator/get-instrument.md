# getInstrument

`getInstrument` hits token-metadata registry routes proxied under validator scan-proxy—ideal before composing bespoke ledger integrations keyed off canonical identifiers.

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

Receiver: `canton.validator.getInstrument`.

## Minimal example

```ts
const instrument = await canton.validator.getInstrument({
  instrumentId: '<canonical-id-from-listInstruments>',
});
console.log(instrument.symbol, instrument.decimals);
```

## Parameters

- `instrumentId` *(required, string)* — Registry-assigned identifier from listings.

## Returns

Instrument descriptor covering identifiers (`id`, `name`, `symbol`), decimal precision, optional supply metadata timestamps, and `supportedApis` map describing callable splice endpoints.

## Errors and pitfalls

- Missing IDs yield HTTP errors cached aggressively—retry after verifying instrumentation catalogs refreshed via [`listInstruments`](reference/validator/list-instruments).

## Auth and party

Authenticated bearer token; purely descriptive reads seldom gate beyond OAuth issuance success.

## See also

- [`listInstruments`](reference/validator/list-instruments)

## Source

[`src/clients/validator-api/operations/v0/scan-proxy/registry/metadata/v1/get-instrument.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/scan-proxy/registry/metadata/v1/get-instrument.ts) on GitHub.
