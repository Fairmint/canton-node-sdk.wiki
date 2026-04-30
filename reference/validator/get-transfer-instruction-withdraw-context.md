# getTransferInstructionWithdrawContext

`getTransferInstructionWithdrawContext` exposes disclosure bundles analogous to accept/reject helpers so senders can unwind outstanding instructions without guessing disclosed contract blobs.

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

Receiver: `canton.validator.getTransferInstructionWithdrawContext`.

## Minimal example

```ts
const ctx = await canton.validator.getTransferInstructionWithdrawContext({
  transferInstructionId: '<transfer-instruction-id>',
});
```

## Parameters

- `transferInstructionId` *(required, string)* — Identifier embedded in path.
- `meta` *(optional, string record)* — Optional POST-body hints when provided.
- `excludeDebugFields` *(optional, boolean)* — Defaults `false`.

## Returns

Choice context (`choiceContextData`, `disclosedContracts`) identical structural expectations accept/reject siblings share.

## Errors and pitfalls

- Withdraw-after-completion yields ledger-visible failures surfaced HTTP-wise—confirm ACS snapshots prior retries.

## Auth and party

Authenticated bearer token; exercising withdraw choices requires sender-side ledger authorization.

## See also

- [`getTransferInstructionRejectContext`](reference/validator/get-transfer-instruction-reject-context)

## Source

[`src/clients/validator-api/operations/v0/scan-proxy/registry/transfer-instruction/v1/get-transfer-instruction-withdraw-context.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/operations/v0/scan-proxy/registry/transfer-instruction/v1/get-transfer-instruction-withdraw-context.ts) on GitHub.
