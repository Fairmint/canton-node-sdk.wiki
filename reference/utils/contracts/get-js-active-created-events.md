# getJsActiveCreatedEvents

Equivalent to **`getJsActiveContractItems(...).map(item => item.contractEntry.JsActiveContract.createdEvent)`**.

## Setup

```ts
import { getJsActiveCreatedEvents } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const events = getJsActiveCreatedEvents(activeContractsResponse);
console.log(events[0]?.templateId);
```

## Parameters

- **`items`** — **`readonly JsGetActiveContractsResponseItem[]`**.

## Returns

`readonly JsActiveCreatedEvent[]`.

## Errors

Inherits **`ValidationError`** pathway from **`getJsActiveContractItems`**.

## Source

[`src/utils/contracts/jsActiveContract.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/contracts/jsActiveContract.ts)
