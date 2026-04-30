# Examples

Runnable TypeScript examples under `examples/` in the [canton-node-sdk](https://github.com/fairmint/canton-node-sdk) repository.

## Prerequisites

- cn-quickstart running with OAuth2 enabled
  - Clone: `https://github.com/digital-asset/cn-quickstart`
  - Setup: `cd quickstart && make setup` (choose "with OAuth2")
  - Start: `cd quickstart && make start`
- SDK: from repo root, `npm install`

## Scripts (quick lookup)

| Script | Command | What it shows |
| ------ | ------- | ------------- |
| Unified client | `npx tsx examples/canton-quickstart.ts` | `Canton` → ledger / validator / scan |
| OAuth2 local | `npx tsx examples/localnet-with-oauth2.ts` | Token flow against LocalNet |
| Create party | `npx tsx examples/create-party.ts [name] [amount]` | Party + funding |
| Transfer | `npx tsx examples/transfer-amulets.ts <receiver> [amount]` | Amulet transfer offer |
| External signing | `npx tsx examples/external-signing.ts` | Prepare / sign / execute |
| Scan + traffic | `npx tsx examples/scan-traffic-status.ts` | Scan reads + traffic |

## Examples

### `canton-quickstart.ts` — unified client

Demonstrates the `Canton` class which provides a unified entry point for all API clients:

```bash
npx tsx examples/canton-quickstart.ts
```

- Initializes all clients with shared configuration
- Shows how to use ledger, validator, and scan APIs
- Demonstrates dynamic party ID updates

### `localnet-with-oauth2.ts` — OAuth2 authentication

```bash
npx tsx examples/localnet-with-oauth2.ts
```

- Automatic token acquisition and refresh
- Bearer token injection in requests
- Keycloak/OAuth2 integration

### `create-party.ts` — create and fund a party

```bash
npx tsx examples/create-party.ts [party-name] [amount]
npx tsx examples/create-party.ts alice 100
```

- Creates user via Validator API
- Funds party via transfer offer
- Creates transfer preapproval contract

### `transfer-amulets.ts` — transfer via offer

```bash
npx tsx examples/transfer-amulets.ts <receiver-party-id> [amount]
npx tsx examples/transfer-amulets.ts alice::12345... 10
```

- Creates a transfer offer
- Accepts the offer as receiver
- Two-step transfer flow

### `external-signing.ts` — user-controlled keys

```bash
npx tsx examples/external-signing.ts
```

- Generates Ed25519 keypair
- Creates external party on ledger
- External signing flow

### `scan-traffic-status.ts` — network monitoring

```bash
npx tsx examples/scan-traffic-status.ts
```

## Quick reference

### Using the `Canton` class

```typescript
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'localnet' });

const version = await canton.ledger.getVersion();
const balance = await canton.validator.getWalletBalance();
const health = await canton.scan.getHealthStatus();
```

### Creating a party

```typescript
import { Canton, createParty } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'localnet' });

const { partyId, preapprovalContractId } = await createParty({
  ledgerClient: canton.ledger,
  validatorClient: canton.validator,
  partyName: 'alice',
  amount: '100',
});
```

### Transferring Amulets

```typescript
import { Canton, createTransferOffer, acceptTransferOffer } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'localnet' });

const offerId = await createTransferOffer({
  ledgerClient: canton.ledger,
  receiverPartyId: 'bob::123...',
  amount: '50',
  description: 'Payment',
});

await acceptTransferOffer({
  ledgerClient: canton.ledger,
  transferOfferContractId: offerId,
  acceptingPartyId: 'bob::123...',
});
```

### External signing

```typescript
import { Keypair } from '@stellar/stellar-base';
import { Canton, createExternalParty } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'localnet' });
const keypair = Keypair.random();

const { partyId } = await createExternalParty({
  ledgerClient: canton.ledger,
  keypair,
  partyName: 'external-alice',
  synchronizerId: 'global-synchronizer::...',
});
```

## More resources

- [External signing](External-signing)
- [Integration tests](https://github.com/fairmint/canton-node-sdk/tree/main/test/integration) — more complex scenarios
