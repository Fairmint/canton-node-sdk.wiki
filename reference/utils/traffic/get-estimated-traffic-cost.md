# getEstimatedTrafficCost

`getEstimatedTrafficCost` inspects **`InteractiveSubmissionPrepareResponse.costEstimation`**. When absent it returns **`undefined`**. Otherwise it aggregates **`confirmationRequestTrafficCostEstimation`**, **`confirmationResponseTrafficCostEstimation`**, adds **`UPDATE_CONFIRMATION_OVERHEAD_BYTES`**, and derives **`costInCents`** / **`costInDollars`** via **`calculateTrafficCostInCents`** / **`calculateTrafficCostInDollars`**.

## Setup

```ts
import { getEstimatedTrafficCost } from '@fairmint/canton-node-sdk';
```

## Minimal example

```ts
const prepared = await ledgerClient.interactiveSubmissionPrepare({
  commands: COMMAND_ARRAY_PLACEHOLDER,
  commandId: 'COMMAND_ID',
  userId: 'USER_ID',
  actAs: ['PARTY_ID'],
  readAs: [],
  synchronizerId: 'SYNCHRONIZER_ID',
  verboseHashing: false,
  packageIdSelectionPreference: [],
});

const estimate = getEstimatedTrafficCost(prepared);
console.log(estimate?.costInDollars);
```

## Parameters

- **`preparedTransaction`** — Raw **`InteractiveSubmissionPrepareResponse`** instance.

## Returns

`TrafficCostEstimate | undefined` — Includes **`estimatedAt`** when server timestamps estimation.

## Errors

Pure shaping logic — never throws unless malformed numeric coercion fails indirectly.

## Auth and party

Not networked — consumes previously retrieved prepare payloads.

## See also

- [`traffic-types-and-pricing`](../traffic-types-and-pricing)
- [`prepareExternalTransaction`](../../external-signing/prepare-external-transaction)

## Source

[`src/utils/traffic/get-estimated-traffic-cost.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/traffic/get-estimated-traffic-cost.ts)
