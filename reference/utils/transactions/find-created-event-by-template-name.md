# findCreatedEventByTemplateName

Uses **`isCreatedTreeEventWrapper`** guard; extracts **`fullTemplateId.split(':').pop()`** compared against **`templateName`** argument (**exact match**, unlike **`findCreatedEventByTemplateId`** suffix normalization).

Useful when matching **`Module.Namespace:Foo`** short names independent of package prefixes.

## Setup

```ts
import { findCreatedEventByTemplateName } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const marker = findCreatedEventByTemplateName(response, 'FeaturedAppActivityMarker');

console.log(marker?.CreatedTreeEvent.value.contractId);
```

## Parameters

- **`response`** — **`SubmitAndWaitForTransactionTreeResponse`**.
- **`templateName`** — Final segment string (no colons).

## Returns

`CreatedTreeEventWrapper | undefined`.

## Errors

Pure — no throws.

## See also

- [`findCreatedEventByTemplateId`](../../contracts/find-created-event-by-template-id)

## Source

[`src/utils/transactions/find-created-event.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/transactions/find-created-event.ts)
