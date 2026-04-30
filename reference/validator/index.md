# ValidatorApiClient — reference

`ValidatorApiClient` is the OAuth-backed interface to the validator HTTP API: onboarding, ANS, scan-proxy reads (Amulet rules, mining rounds, token-standard registry), and wallet flows (balance, traffic purchase, transfer offers, token-standard transfers).

Each page follows the same shape: narrative intro, a minimal TypeScript example, parameters field-by-field, response highlights, pitfalls, auth notes, and a link into the SDK operation source.

## Import

```ts
import { Canton } from '@fairmint/canton-node-sdk';

const canton = new Canton({ network: 'devnet', provider: '5n', partyId: 'OWN_PARTY_ID' });
// canton.validator — ValidatorApiClient
```

## Administration — users, external party topology, identities

| Method | Summary |
| --- | --- |
| [`createUser`](reference/validator/create-user) | Onboard a named user, optional fixed party ID |
| [`dumpParticipantIdentities`](reference/validator/dump-participant-identities) | Participant identity dump (admin diagnostics) |
| [`generateExternalPartyTopology`](reference/validator/generate-external-party-topology) | Topology txs for external-key parties (sign offline) |
| [`getExternalPartyBalance`](reference/validator/get-external-party-balance) | Balance view for an external party |
| [`listExternalPartySetupProposals`](reference/validator/list-external-party-setup-proposals) | Pending external-party setup proposals |
| [`listUsers`](reference/validator/list-users) | List onboarded usernames |
| [`submitExternalPartyTopology`](reference/validator/submit-external-party-topology) | Submit signed topology from generation step |
| [`registerNewUser`](reference/validator/register-new-user) | One-time validator API registration |
| [`getValidatorUserInfo`](reference/validator/get-validator-user-info) | Public validator operator party/name/featured flag |

## ANS (Application Name Service)

| Method | Summary |
| --- | --- |
| [`createAnsEntry`](reference/validator/create-ans-entry) | Register name, URL, description |
| [`getAnsRules`](reference/validator/get-ans-rules) | ANS governance rules (optional cache hints) |
| [`listAnsEntries`](reference/validator/list-ans-entries) | Catalog listing |
| [`lookupAnsEntryByName`](reference/validator/lookup-ans-entry-by-name) | Resolve by ANS name |
| [`lookupAnsEntryByParty`](reference/validator/lookup-ans-entry-by-party) | Resolve by party ID |

## Scan proxy — Amulet rules, DSO, mining, featured apps, transfer lookups

| Method | Summary |
| --- | --- |
| [`getAmuletRules`](reference/validator/get-amulet-rules) | Active Amulet rules contract + domain |
| [`getDsoPartyId`](reference/validator/get-dso-party-id) | DSO party identifier |
| [`getMemberTrafficStatus`](reference/validator/get-member-traffic-status) | Sequencer traffic consumed vs limits |
| [`getMiningRoundDetails`](reference/validator/get-mining-round-details) | One mining round by number |
| [`getOpenAndIssuingMiningRounds`](reference/validator/get-open-and-issuing-mining-rounds) | Open and issuing rounds snapshot |
| [`lookupFeaturedAppRight`](reference/validator/lookup-featured-app-right) | Featured-app entitlement for a party |
| [`lookupTransferCommandCounterByParty`](reference/validator/lookup-transfer-command-counter-by-party) | Transfer command nonce counter |
| [`lookupTransferCommandStatus`](reference/validator/lookup-transfer-command-status) | Status for sender + nonce |
| [`lookupTransferPreapprovalByParty`](reference/validator/lookup-transfer-preapproval-by-party) | Transfer preapproval contract for a party |

## Scan proxy — token-standard registry (allocations, transfers, metadata)

| Method | Summary |
| --- | --- |
| [`getAllocationFactory`](reference/validator/get-allocation-factory) | Factory + choice context for allocations |
| [`getAllocationCancelContext`](reference/validator/get-allocation-cancel-context) | Cancel allocation choice context |
| [`getAllocationTransferContext`](reference/validator/get-allocation-transfer-context) | Execute transfer on allocation |
| [`getAllocationWithdrawContext`](reference/validator/get-allocation-withdraw-context) | Withdraw allocation |
| [`getInstrument`](reference/validator/get-instrument) | Instrument metadata by ID |
| [`getRegistryInfo`](reference/validator/get-registry-info) | Registry admin + supported APIs |
| [`listInstruments`](reference/validator/list-instruments) | Paginated instrument list |
| [`getTransferFactory`](reference/validator/get-transfer-factory) | Transfer factory + choice context |
| [`getTransferInstructionAcceptContext`](reference/validator/get-transfer-instruction-accept-context) | Accept transfer instruction |
| [`getTransferInstructionRejectContext`](reference/validator/get-transfer-instruction-reject-context) | Reject transfer instruction |
| [`getTransferInstructionWithdrawContext`](reference/validator/get-transfer-instruction-withdraw-context) | Withdraw transfer instruction |

## Wallet — balance, status, traffic, token-standard transfers, transfer offers

| Method | Summary |
| --- | --- |
| [`createBuyTrafficRequest`](reference/validator/create-buy-traffic-request) | Purchase traffic from a validator |
| [`getBuyTrafficRequestStatus`](reference/validator/get-buy-traffic-request-status) | Poll buy-traffic request |
| [`getAmulets`](reference/validator/get-amulets) | Spendable and locked Amulet holdings |
| [`getWalletBalance`](reference/validator/get-wallet-balance) | Aggregate wallet balance |
| [`getUserStatus`](reference/validator/get-user-status) | Onboarding / wallet installation status |
| [`createTokenStandardTransfer`](reference/validator/create-token-standard-transfer) | Token-standard transfer (tracked) |
| [`listTokenStandardTransfers`](reference/validator/list-token-standard-transfers) | List token-standard transfers |
| [`createTransferOffer`](reference/validator/create-transfer-offer) | Amulet transfer offer to another party |
| [`acceptTransferOffer`](reference/validator/accept-transfer-offer) | Accept incoming offer |
| [`rejectTransferOffer`](reference/validator/reject-transfer-offer) | Reject incoming offer |
| [`withdrawTransferOffer`](reference/validator/withdraw-transfer-offer) | Withdraw own pending offer |
| [`listTransferOffers`](reference/validator/list-transfer-offers) | Offers involving current party |
| [`getTransferOfferStatus`](reference/validator/get-transfer-offer-status) | Poll offer by tracking ID |

## SDK source

[`index.ts` (Validator API)](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/validator-api/index.ts) wires each method to an operation class under `operations/`.
