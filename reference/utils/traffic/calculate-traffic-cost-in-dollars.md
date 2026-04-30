# calculateTrafficCostInDollars

`calculateTrafficCostInDollars` forwards to **`calculateTrafficCostInCents`** and divides by **`100`**, sharing the same **`pricePerMBCents`** default.

## Setup

```ts
import { calculateTrafficCostInDollars } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const dollars = calculateTrafficCostInDollars(55 * 1024);
console.log(dollars.toFixed(2));
```

## Parameters

- **`bytes`** — Byte total to price.
- **`pricePerMBCents`** *(optional)* — Pricing override.

## Returns

`number` — US dollar float (still imprecise for money; prefer cents for accounting).

## See also

- [`calculateTrafficCostInCents`](../calculate-traffic-cost-in-cents)

## Source

[`src/utils/traffic/types.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/traffic/types.ts)
