# parseFeesFromUpdate

Requires **`TreeEvent`** containing **`ExercisedTreeEvent`** with **`choice === 'AmuletRules_Transfer'`**. Validates **`exerciseResult.summary`** shape via internal guards, aggregates **`holdingFees`**, **`outputFees`**, **`senderChangeFee`** using decimal-string addition, derives **`balanceChanges`**, computes **`feeValidation.isBalanced`** by comparing **`totalBalanceChange`** vs **`totalFees`** within **`1e-8`** tolerance.

Throws **`ValidationError`** when shape mismatched.

## Setup

```ts
import { parseFeesFromUpdate } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const analysis = parseFeesFromUpdate(treeEvent);

console.log(analysis.feeBreakdown.holdingFees);
```

## Parameters

- **`treeEvent`** — Single exercised **`TreeEvent`** extracted from **`eventTree`**.

## Returns

`FeeAnalysis`.

## Errors

Throws **`ValidationError`** when choice differs or **`summary`** incomplete.

## See also

- [`parseFeesFromEventTree`](../parse-fees-from-event-tree)

## Source

[`src/utils/parsers/fee-parser.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/parsers/fee-parser.ts)
