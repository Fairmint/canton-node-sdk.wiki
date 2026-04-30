# ledger.submitAndWait

`submitAndWait` posts **`POST /v2/commands/submit-and-wait`**. When the promise resolves, the participant has processed your atomic batch. Reach for it when you only need acknowledgement and identifiers (**`updateId`**, **`completionOffset`**), not the full transaction body in the same round-trip.

**Receiver:** `await canton.ledger.submitAndWait`

## Setup

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'devnet',
  provider: '5n',
  partyId: 'OWN_PARTY_ID',
});
```

## Minimal example

```ts
const result = await canton.ledger.submitAndWait({
  commands: [
    {
      ExerciseCommand: {
        templateId: '#pkg:Mod:T',
        contractId: 'CID',
        choice: 'Archive',
        choiceArgument: {},
      },
    },
  ],
});

console.log(result.updateId, result.completionOffset);
```

If **`commandId`** or **`actAs`** are omitted, the SDK fills them in (`submit-and-wait-<timestamp>-…`, **`[canton.getPartyId()]`**).

## Parameters — `SubmitAndWaitParams`

- `commands` *(required, `CompositeCommand[]`)* — Tagged union commands executed atomically.
- `commandId` *(optional, string)* — Idempotent retries should pin a stable value.
- `actAs` *(optional, string[])* — Defaults to **[client party]**.
- `userId` *(optional, string)* — Ledger user submitting when auth allows multiple users.
- `readAs` *(optional, string[])* — Additional visibility for contract resolution.
- `workflowId` *(optional, string)* — Correlates downstream ledger outputs.
- `deduplicationPeriod` *(optional)* — Bounds **`commandId`** deduplication.
- `minLedgerTimeAbs` / `minLedgerTimeRel` *(optional)* — Minimum ledger time constraints.
- `submissionId` *(optional, string)* — Echoed on completions for correlation with streams.
- `disclosedContracts` *(optional)* — Contracts disclosed when templates resolve outside **`actAs`/`readAs`** visibility.
- `synchronizerId` *(optional, string)* — Target synchronizer override.
- `packageIdSelectionPreference` *(optional, string[])* — Preferred package version ordering.
- `prefetchContractKeys` *(optional)* — Resolver hints for keyed contracts.

## Returns — `SubmitAndWaitResponse`

OpenAPI-generated. Typical fields:

- `updateId` *(string)* — Canonical transaction id; correlate with [`getTransactionById`](../get-transaction-by-id), [`getUpdateById`](../get-update-by-id), etc.
- `completionOffset` *(string)* — Cursor compatible with [`subscribeToUpdates`](../subscribe-to-updates).

Additional keys may exist depending on Canton version.

## Errors and pitfalls

- Failed interpretation or authorization rejects the batch (**`ApiError`**).
- Duplicate **`commandId`** inside dedup window yields prior outcome semantics per participant policy.
- Forgetting **`disclosedContracts`** for invisible-but-required contracts surfaces resolution failures.

## Auth and party

OAuth token bound to **`Canton`**. Token user must have act-as for **`actAs`** parties and appropriate read-as visibility.

## See also

- [`submitAndWaitForTransaction`](../submit-and-wait-for-transaction)
- [`asyncSubmit`](../async-submit)
- [`subscribeToCompletions`](../subscribe-to-completions)

## Source

[`operations/v2/commands/submit-and-wait.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/commands/submit-and-wait.ts)
