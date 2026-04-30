# executeExternalTransaction

`executeExternalTransaction` forwards **`interactiveSubmissionExecute`** with defaults:

- **`hashingSchemeVersion`** → **`HASHING_SCHEME_VERSION_V2`**
- **`deduplicationPeriod`** → **`30s`** **`DeduplicationDuration`**

Provide **`partySignatures`** matching Canton interactive submission expectations.

## Setup

```ts
import { executeExternalTransaction } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'NETWORK_NAME',
  partyId: 'PARTY_ID',
});
```

## Minimal example

```ts
const executeResponse = await executeExternalTransaction({
  ledgerClient: canton.ledger,
  userId: 'USER_ID',
  preparedTransaction: PREPARED_BLOB_STRING,
  submissionId: 'SUBMISSION_ID',
  partySignatures: SIGNATURE_ARRAY_PLACEHOLDER,
});
```

## Parameters

`ExecuteExternalTransactionOptions`:

- `ledgerClient`, `userId`, `preparedTransaction`, `submissionId`, `partySignatures` *(required)* — Mirrors **`InteractiveSubmissionExecuteRequest`** keys.
- `hashingSchemeVersion`, `deduplicationPeriod` *(optional overrides)*.

## Returns

`Promise<InteractiveSubmissionExecuteResponse>` — Submission acknowledgement payload.

## Errors

Propagates ledger interactive submission failures (**`INVALID_ARGUMENT`**, consensus errors, signature mismatches).

## Auth and party

Uses **`userId`** session authorized for **`interactiveSubmissionExecute`**.

## See also

- [`prepareExternalTransaction`](../prepare-external-transaction)

## Source

[`src/utils/external-signing/execute-external-transaction.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/external-signing/execute-external-transaction.ts)
