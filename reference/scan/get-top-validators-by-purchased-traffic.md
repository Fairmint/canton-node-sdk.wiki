# getTopValidatorsByPurchasedTraffic

Gets top validators by purchased traffic. This method delegates to the generated Scan operation with the same name in [`ScanApiClient.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/scan-api/ScanApiClient.ts).

## Setup

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({
  network: 'NETWORK_NAME',
});
```

## Minimal example

```ts
const result = await canton.scan.getTopValidatorsByPurchasedTraffic();
```

## Parameters

None — this Scan route takes no query string or JSON body.


## Returns

Promise resolving to the Scan API JSON payload for this route (TypeScript types derive from the generated OpenAPI client). Inspect your editor tooltip or the Scan schema package under `generated/apps/scan` in the SDK repo.

## Errors

Throws [`ApiError`](../../errors) when the HTTP layer receives an error response. Throws [`NetworkError`](../../errors) on transport failures before a response body exists.

Rotation across SV Scan bases applies only to retry-eligible failures — **client-side validation errors** from Scan (`4xx` excluding rate limits/timeouts) surface directly without advancing to another endpoint.

## Auth and party

Scan endpoints do **not** require OAuth2 bearer tokens. Some routes still require identifiers such as domain IDs or party IDs as documented on each route.

## See also

- [Scan overview](../)
- [`scan.ts` implementation](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/scan-api/operations/v0/scan.ts)

## Source

[`ScanApiClient.ts` · `getTopValidatorsByPurchasedTraffic`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/scan-api/ScanApiClient.ts)
