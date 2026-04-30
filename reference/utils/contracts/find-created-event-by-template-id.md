# findCreatedEventByTemplateId

Compares **`expectedTemplateId`** against each **`CreatedTreeEvent.value.templateId`** by trimming everything before the **first colon** on both sides so package-qualified IDs remain comparable even when prefixes differ.

Returns **`undefined`** when no **`CreatedTreeEvent`** matches.

## Setup

```ts
import { findCreatedEventByTemplateId } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const created = findCreatedEventByTemplateId(response, 'Module.Template:Foo');

console.log(created?.CreatedTreeEvent.value.contractId);
```

## Parameters

- **`response`** — **`SubmitAndWaitForTransactionTreeResponse`** containing **`transactionTree.eventsById`**.
- **`expectedTemplateId`** — Expected template identifier string.

## Returns

`CreatedTreeEventWrapper | undefined`.

## Errors

Pure traversal — never throws.

## Auth and party

Consumes ledger responses already authorized via **`submitAndWaitForTransactionTree`**.

## See also

- [`findCreatedEventByTemplateName`](../../transactions/find-created-event-by-template-name)

## Source

[`src/utils/contracts/findCreatedEvent.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/contracts/findCreatedEvent.ts)
