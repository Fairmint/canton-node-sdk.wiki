# MiningRoundClient interface

Defined as:

```ts
export interface MiningRoundClient {
  getOpenAndIssuingMiningRounds: () => Promise<GetOpenAndIssuingMiningRoundsResponse>;
}
```

Implementations in the wild are typically **`ValidatorApiClient`**, but tests can stub **`getOpenAndIssuingMiningRounds`** with fixture JSON.

## Usage

Pass any compatible object into **`getCurrentMiningRoundContext`**, **`getCurrentMiningRoundDomainId`**, **`getCurrentRoundNumber`**, **`waitForRoundChange`**.

## Source

[`src/utils/mining/mining-rounds.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/mining/mining-rounds.ts)
