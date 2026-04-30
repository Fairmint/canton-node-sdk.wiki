# ledger.listParties

Identical behavior to [`getParties`](../get-parties): **`fetchAllParties`** loops Canton paging (**pageSize 5000**) concatenating **`partyDetails`** until **`nextPageToken`** empties.

**Receiver:** `await canton.ledger.listParties`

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
const roster = await canton.ledger.listParties({});
```

## Parameters — `ListPartiesParams`

Matches **`PartiesAggregationParams`** (**optional `pageToken`**).

## Returns — `ListPartiesResponse`

Aggregated **`partyDetails`** arrays identical **`GetPartiesResponse`** bridging aggregator bridging **`fetchAllParties`**.

## Errors and pitfalls

Same pagination safeguard throwing when tokens stagnate—watch Canton upgrades altering paging semantics.

## Auth and party

Participant enumeration privileges identical **`getParties`**.

## See also

- [`getParties`](../get-parties)

## Source

[`operations/v2/parties/list.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/parties/list.ts)
