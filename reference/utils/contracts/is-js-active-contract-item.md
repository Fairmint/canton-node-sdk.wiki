# isJsActiveContractItem

Runs **`JsActiveContractSchema.safeParse`** against **`contractEntry.JsActiveContract`** ensuring ACS snapshots align with canonical wallet tooling expectations.

Returns **`false`** for **`JsEmpty`** rows or malformed payloads.

## Setup

```ts
import { isJsActiveContractItem } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
for (const row of activeContracts) {
  if (!isJsActiveContractItem(row)) {
    continue;
  }
  console.log(row.contractEntry.JsActiveContract.createdEvent);
}
```

## Parameters

- **`item`** — Unknown row from **`getActiveContracts`**.

## Returns

`item is JsActiveContractItem`.

## Errors

Never throws — boolean guard only.

## See also

- [`getJsActiveContractItems`](../get-js-active-contract-items)

## Source

[`src/utils/contracts/jsActiveContract.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/contracts/jsActiveContract.ts)
