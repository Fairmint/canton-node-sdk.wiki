# lookupTransferCommandCounterByParty

`lookupTransferCommandCounterByParty` pairs with [`lookupTransferCommandStatus`](reference/validator/lookup-transfer-command-status) when diagnosing asynchronous transfers referencing commanded workflows.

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

Receiver: `canton.validator.lookupTransferCommandCounterByParty`.

## Minimal example

```ts
const { counter } = await canton.validator.lookupTransferCommandCounterByParty({
  party: 'Alice::1220...',
});
```

## Parameters

- `party` *(required, string)* — Sender authority embedded REST path segment referencing hashed ledger identifiers.

## Returns

Object exposing:

- `counter` *(number)* — Next nonce expectation enforced server-side before accepting additional asynchronous commands.

## Errors and pitfalls

- Unknown parties produce REST failures identical canonical semantics—ensure hashed identities mirror ACS watchers.

## Auth and party

Authenticated bearer token referencing Validator scan-proxy GET semantics—must observe whichever visibility Canton grants caller referencing asynchronous pipeline statuses.

## See also

- [`lookupTransferCommandStatus`](reference/validator/lookup-transfer-command-status)

## Source

[`src/clients/validator-api/operations/v0/scan-proxy/lookup-transfer-command-counter-by-party.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/scan-proxy/lookup-transfer-command-counter-by-party.ts) on GitHub.
