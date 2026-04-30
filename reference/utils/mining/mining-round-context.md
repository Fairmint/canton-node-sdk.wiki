# MiningRoundContext interface

Fields:

| Field | Purpose |
| --- | --- |
| `openMiningRound` | Contract ID string referencing active **`OpenMiningRound`**. |
| `openMiningRoundContract` | **`DisclosedContract`** describing blob + synchronizer metadata for ledger submissions. |
| `issuingMiningRound` tuple array | `{ round: number; contractId: string }[]` sourced from **`issuing_mining_rounds`** (**`IssuingMiningRound`** payloads). |

Consume **`openMiningRound`** when **`choiceArgument.context`** references **`openMiningRound`**.

## Related helpers

- [`getCurrentMiningRoundContext`](../get-current-mining-round-context)

## Source

[`src/utils/mining/mining-rounds.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/utils/mining/mining-rounds.ts)
