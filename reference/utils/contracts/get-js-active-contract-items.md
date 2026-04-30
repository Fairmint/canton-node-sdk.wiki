# getJsActiveContractItems

Maps **`items`** ensuring **`isJsActiveContractItem`** passes per row — otherwise throws **`ValidationError`** capturing **`index`**, **`workflowId`**, and **`contractEntryKeys`** for debugging stale ACS snapshots.

## Setup

```ts
import { getJsActiveContractItems } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const normalized = getJsActiveContractItems(activeContractsResponse);
console.log(normalized.length);
```

## Parameters

- **`items`** — **`readonly JsGetActiveContractsResponseItem[]`** returned by **`getActiveContracts`**.

## Returns

Readonly **`JsActiveContractItem[]`**.

## Errors

Throws **`ValidationError`** describing first malformed row.

## Source

[`src/utils/contracts/jsActiveContract.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/contracts/jsActiveContract.ts)
