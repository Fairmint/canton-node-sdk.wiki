# formatFeeAmount

Defaults **`decimals`** to **`10`**.

Note: Uses **`parseFloat`** — extremely large mantissas may lose precision; prefer retaining raw ledger strings when auditing funds.

## Setup

```ts
import { formatFeeAmount } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const readable = formatFeeAmount('12.34567890123456789', 6);
console.log(readable);
```

## Parameters

- **`amount`** — Fee decimal string.
- **`decimals`** *(optional)* — **`toFixed`** precision (**default `10`**).

## Returns

`string`.

## Source

[`src/utils/parsers/fee-parser.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/parsers/fee-parser.ts)
