# ledger.getIdentityProviderConfig

Fetches metadata (**issuer**, **jwksUrl**, optional **audience**, activation flags) for **`idpId`**.

**Receiver:** `await canton.ledger.getIdentityProviderConfig`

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
const idp = await canton.ledger.getIdentityProviderConfig({ idpId: 'default' });
```

## Parameters — `GetIdentityProviderConfigParams`

- `idpId` *(required, string)* — Provider identifier.

## Returns — `GetIdentityProviderConfigResponse`

Structured identity provider configuration.

## Errors and pitfalls

Missing identifiers yield **`404`** style **`ApiError`** translations depending on Canton responses.

## Auth and party

Participant identity provider read privileges required.

## See also

- [`createIdentityProviderConfig`](../create-identity-provider-config)

## Source

[`operations/v2/idps/get-idp.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/idps/get-idp.ts)
