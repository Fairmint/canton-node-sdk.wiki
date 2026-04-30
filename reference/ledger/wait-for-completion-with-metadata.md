# waitForCompletionWithMetadata

`waitForCompletionWithMetadata` mirrors [`waitForCompletion`](../wait-for-completion): it opens [`subscribeToCompletions`](../subscribe-to-completions), waits for the **`submissionId`**, and resolves with structured metadata instead of a bare string.

When Canton includes **`paidTrafficCost`** on the completion value, it is surfaced as **`bigint`** on the result (parsed from JSON number or decimal string per the SDK).

## Setup

```ts
import { Canton, waitForCompletionWithMetadata } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'devnet',
  provider: '5n',
  partyId: 'OWN_PARTY_ID',
});
```

**Signature:** `waitForCompletionWithMetadata(ledgerClient: LedgerJsonApiClient, params: WaitForCompletionParams): Promise<WaitForCompletionResult>`

## Minimal example

```ts
const result = await waitForCompletionWithMetadata(canton.ledger, {
  submissionId,
  partyId: canton.getPartyId(),
  userId: canton.getUserId()!,
  beginExclusive: checkpointOffset,
});

console.log(result.updateId);
if (result.paidTrafficCost !== undefined) {
  console.log('paidTrafficCost', result.paidTrafficCost.toString());
}
```

## Parameters — `WaitForCompletionParams`

Same as [`waitForCompletion`](../wait-for-completion): **`submissionId`**, **`partyId`**, **`userId`**, **`beginExclusive`**, optional **`timeoutMs`**.

## Returns — `WaitForCompletionResult`

- `updateId` *(string)* — Canonical transaction identifier for the submission.
- `paidTrafficCost` *(optional, bigint)* — Present when the Ledger API includes **`paidTrafficCost`** on the completion (Canton versions that expose traffic billing metadata).

## Errors

Same rejection cases as [`waitForCompletion`](../wait-for-completion): failed completion status, missing **`updateId`**, stream error or early close, timeout.

## Auth and party

Identical to [`waitForCompletion`](../wait-for-completion).

## See also

- [`waitForCompletion`](../wait-for-completion)
- [`subscribeToCompletions`](../subscribe-to-completions)

## Source

[`src/clients/ledger-json-api/completion-stream.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/completion-stream.ts)
