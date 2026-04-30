# ledger.deleteIdentityProviderConfig

Removes the identity provider configuration keyed by **`idpId`**.

**Receiver:** `await canton.ledger.deleteIdentityProviderConfig`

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
await canton.ledger.deleteIdentityProviderConfig({ idpId: 'my-idp' });
```

## Parameters — `DeleteIdentityProviderConfigParams`

- `idpId` *(required, string)* — Identity provider identifier path segment.

## Returns — `DeleteIdentityProviderConfigResponse`

SDK/OpenAPI payload acknowledging deletion.

## Errors and pitfalls

Deleting active providers can strand users—coordinate migrations via [`updateIdentityProviderConfig`](../update-identity-provider-config) first.

## Auth and party

Requires participant identity-provider admin privileges available to your token.

## See also

- [`listIdentityProviderConfigs`](../list-identity-provider-configs)

## Source

[`operations/v2/idps/delete-idp.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/idps/delete-idp.ts)
