# ledger.getActiveContracts

Uses **`WebSocketClient`** on **`/v2/state/active-contracts`** (not REST). Builds **`eventFormat`**
via **`buildPartyList()`** when **`parties`** omitted; defaults **`activeAtOffset`** from
[`getLedgerEnd`](../get-ledger-end) when omitted. Optional **`onItem`** streams each
**`JsGetActiveContractsResponseItem`** before resolve.

**Receiver:** `await canton.ledger.getActiveContracts`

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
const acs = await canton.ledger.getActiveContracts({
  templateIds: ['#pkg:Mod:T'],
});
```

## Parameters — `GetActiveContractsParams`

Core (**`ActiveContractsParamsSchema`**): optional **`parties`**, **`templateIds`**,
**`interfaceIds`**, **`includeInterfaceView`**, **`includeCreatedEventBlob`**, and
**`activeAtOffset`**. Extended: **`onItem`** callback per contract row before aggregated resolve.

## Returns — `JsGetActiveContractsResponse`

Array of **`JsGetActiveContractsResponseItem`** pushed until socket closes cleanly after snapshot
delivery.

## Errors

Non-item Canton frames become **`ApiError`**; transport errors reject the promise.

- Malformed JSON invokes `onError` and closes with WebSocket code `1003` (`Invalid JSON received`).
- A syntactically valid but malformed active-contract frame rejects with `ApiError` and closes with
  code `1011` (`Message handler failed`); it is never accepted as an empty snapshot.
- A consumer `onOpen` exception invokes `onError` and closes with code `1011`
  (`Open handler failed`). It is logged as `open_handler_error`, not as a socket send failure.
- A consumer `onMessage` exception invokes `onError` and closes with code `1011`
  (`Message handler failed`).
- Request/response logging is fire-and-forget. A failed, slow, or never-settling logger does not
  delay, close, or reject an otherwise healthy stream.

## Ordering guarantee

Canton closes this endpoint immediately after the final snapshot frame. `WebSocketClient` dispatches
each parsed message independently of logging and observes any promise returned by `onMessage`.
`onClose` waits for every message callback already dispatched, so an aggregated snapshot cannot
resolve before its final contract or error frame is observed.

Do not move async work in front of `onMessage` without preserving this invariant. A regression can
look like an intermittent missing contract because a one-contract snapshot resolves as an empty
array. It can also turn a Canton error frame into false empty success.

## Template filter identifiers

Ledger event filters require **package-name identifiers**, for example:

```ts
templateIds: ['#EquityTokens-v05:Fairmint.EquityTokens.EquityHolding:EquityHolding'];
```

Do not use an exact package hash in `templateIds`. Canton rejects it with `INVALID_FIELD` because
this filter position expects a package name. Exact package IDs remain appropriate for command
template IDs and disclosed contracts where the Ledger API requires an exact package.

If a contract appears in canton-ops but an older SDK intermittently returns an empty active-contract
snapshot, verify the WebSocket fixes in
[PR #375](https://github.com/Fairmint/canton-node-sdk/pull/375) and
[PR #379](https://github.com/Fairmint/canton-node-sdk/pull/379) are present before adding
application-level retries.

## Auth and party

Bearer token; parties default to client **`buildPartyList()`**.

## See also

- [`getLedgerEnd`](../get-ledger-end)

## Source

[`operations/v2/state/get-active-contracts.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/state/get-active-contracts.ts)
