# ledger.createIdentityProviderConfig

Creates a provider configuration (**issuer**, **jwksUrl**, optional **audience**, **`isDeactivated`**) under **`identityProviderId`**.

**Receiver:** `await canton.ledger.createIdentityProviderConfig`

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
await canton.ledger.createIdentityProviderConfig({
  identityProviderConfig: {
    identityProviderId: 'custom-oidc',
    isDeactivated: false,
    issuer: 'https://issuer.example',
    jwksUrl: 'https://issuer.example/.well-known/jwks.json',
    audience: 'ledger-api',
  },
});
```

## Parameters — `CreateIdentityProviderConfigParams`

- `identityProviderConfig` *(required)* — Fields enumerated by **`CreateIdentityProviderConfigParamsSchema`**.

## Returns — `CreateIdentityProviderConfigResponse`

Echo / acknowledgement payload.

## Errors and pitfalls

Duplicate **`identityProviderId`** collisions reject create attempts—retrieve via [`getIdentityProviderConfig`](../get-identity-provider-config) before deciding between patch vs create.

## Auth and party

Participant identity-provider admin privileges required.

## See also

- [`updateIdentityProviderConfig`](../update-identity-provider-config)

## Source

[`operations/v2/idps/post.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/operations/v2/idps/post.ts)
