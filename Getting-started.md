# Quickstart

## Install

```bash
npm install @fairmint/canton-node-sdk
```

Requirements: **Node.js ≥ 22**. TypeScript recommended.

## Choose a client

### Unified `Canton` (typical)

```typescript
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'localnet' });

const version = await canton.ledger.getVersion();
const balance = await canton.validator.getWalletBalance();
```

`canton.ledger`, `canton.validator`, and `canton.scan` share auth and config. Use **`getPartyId` / `setPartyId`** when your process acts as different parties. Browse the searchable **[Reference](Reference)** catalog for unified client rows.

### Single client + `CantonRuntime`

```typescript
import { CantonRuntime, EnvLoader, LedgerJsonApiClient } from '@fairmint/canton-node-sdk';

const config = EnvLoader.getConfig('LEDGER_JSON_API', {
  network: 'devnet',
  provider: '5n',
});

const runtime = new CantonRuntime(config);
const ledger = new LedgerJsonApiClient(runtime);

console.log((await ledger.getVersion()).version);
```

## Configure with environment variables

Minimal `.env` shape (names vary slightly by network — see generated `EnvLoader` docs in repo):

```text
CANTON_CURRENT_NETWORK=devnet
CANTON_CURRENT_PROVIDER=5n

CANTON_DEVNET_5N_AUTH_URL=https://devnet.5n.canton.com/oauth2/token
CANTON_DEVNET_5N_PARTY_ID=Alice::1220
CANTON_DEVNET_5N_USER_ID=alice

CANTON_DEVNET_5N_LEDGER_JSON_API_URI=https://devnet.5n.canton.com/ledger-json-api
CANTON_DEVNET_5N_LEDGER_JSON_API_CLIENT_ID=…
CANTON_DEVNET_5N_LEDGER_JSON_API_CLIENT_SECRET=…

CANTON_DEVNET_5N_VALIDATOR_API_URI=https://devnet.5n.canton.com/validator-api
CANTON_DEVNET_5N_VALIDATOR_API_CLIENT_ID=…
CANTON_DEVNET_5N_VALIDATOR_API_CLIENT_SECRET=…
```

The **[Reference](Reference)** catalog lists **`CantonConfig`**-related keywords (managed parties, `apis` overrides, `debug`).

## Where next

| Goal | Link |
| ---- | ---- |
| Task recipes | **[Guides hub](Guides)** |
| API catalog (searchable) | **[Reference](Reference)** |
| Runnable scripts | **[Examples](Examples)** |
| External parties | **[External signing](External-signing)** |
| Local Canton | **[LocalNet](LocalNet-testing)** |
| Contributor patterns | **[Contributing](Contributing)** |

---

_For contribution workflows, see the [README](https://github.com/Fairmint/canton-node-sdk/blob/main/README.md)._
