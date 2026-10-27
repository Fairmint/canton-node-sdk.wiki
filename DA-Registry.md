# DA Registry

The `da-registry` module holds the reusable pieces of a
[Digital Asset Registry](https://docs.digitalasset.com/utility/) integration: typed Ledger API
command builders for the registry's Daml models, a client for DA's off-ledger Registry API, and the
ledger helpers those flows read and submit through.

It is Daml-model tooling, not an orchestration. Declaring a desired token state and converging the
ledger to it (allowlists, seed supply, deliveries, runbooks) belongs to the application.

## DA package and version support

The module targets DA's utility DAR bundle **0.14.4**, pinned explicitly:

- `DA_REGISTRY_BUNDLE_VERSION` — the bundle version the models were checked against.
- `DA_REGISTRY_PACKAGES` — every bundle package with its name, version, and content-hash id.
- `DA_REGISTRY_PACKAGE_IDS` — the ids alone, for `packageIdSelectionPreference` on submissions.

Template ids use the package-name form (`#utility-registry-app-v0:…`), so reads match contracts
created under any version of the package; each participant resolves the version both confirming
nodes vet. Confirm the pins are vetted before writing — see the ledger helpers below.

There are no instrument- or token-specific assumptions: instrument ids, claims, parties, and
allowlists are always caller-supplied.

## Command builders

`DA_REGISTRY_TEMPLATES` names every registry template; `isDaRegistryTemplate` matches a contract
read back in package-id form against any bundle version. Builders return `LedgerCommand`s for:

- **Provider and registrar onboarding** — service requests, provider configuration, registrar
  acceptance, transfer rule and allocation factory creation.
- **Instrument configuration** — create, archive-and-recreate, archive; requirements are
  `PartyCredentialRequirement`s built with `credentialRequirement`.
- **Credentials** — `issuerHeldCredential` (registrar holds, the allowlisted party is only the
  claims' subject, DA's operator observes), `createCredential`, `archiveDaRegistryContract`.
- **Transfer preapprovals** — `createTransferPreapproval` per receiver and instrument.
- **Minting** — `offerMint`, `acceptMintOffer`, `cancelMintOffer` on the allocation factory.
- **Transfers** — `transferViaFactory`, the Token Standard V1 `TransferFactory_Transfer` choice,
  built by the SDK's `token-standard` transfer builder with the registry's factory and context.

`mintChoiceContext` and `daRegistryExtraArgs` assemble the Splice `ExtraArgs` a registrar-side mint
or a transfer needs; readers (`readClaimTuple`, `readRequirements`, `sameRequirements`,
`readOptionalBool`, `partySet`, `partySetMembers`) normalize what the ledger and DA's API return.

## DA off-ledger API client

`createDaRegistryApi(baseUrl)` covers DA's public Registry API: the operator party, registrar and
instrument metadata, mint-offer factories, and the transfer-factory lookup that returns the factory
contract plus its choice context and disclosed contracts. 404s map to `null` where DA uses them for
"not indexed yet"; malformed payloads raise `ValidationError`, transport failures `ApiError`.

## Ledger helpers

`createDaRegistryLedger(client, { synchronizerId, packageIdSelectionPreference })` bundles the reads
and writes a registry flow needs behind a narrow port, so flows can be tested against an in-memory
fake. The same operations are exported individually from `utils/ledger`:

- `getActiveContractsByTemplate` — active contracts by parties and templates, scoped to one
  synchronizer, `JsEmpty` pages skipped.
- `submitLedgerCommands` — prefixed unique command ids, disclosed contracts, package-id preference;
  returns the update id and created contracts.
- `checkUserActAs` — which parties the authenticated user may act as, and whether it is a
  participant admin.
- `listUploadedPackageIds`, `getPreferredPackages`, `uploadAndVetDar`,
  `getConnectedSynchronizerIds`.

## Example

```typescript
import {
  createDaRegistryApi,
  createDaRegistryLedger,
  createInstrumentConfiguration,
  credentialRequirement,
  DA_REGISTRY_PACKAGE_IDS,
} from '@fairmint/canton-node-sdk';

const ledger = createDaRegistryLedger(client, {
  synchronizerId,
  packageIdSelectionPreference: [...DA_REGISTRY_PACKAGE_IDS],
});
const da = createDaRegistryApi('https://api.utilities.digitalasset-dev.com');

await ledger.submit({
  commandIdPrefix: 'my-instrument-config',
  actAs: [registrarParty],
  commands: [
    createInstrumentConfiguration(registrarServiceCid, {
      instrumentId: 'MYTOKEN',
      additionalIdentifiers: [],
      issuerRequirements: [credentialRequirement(registrarParty, { property: 'canRedeem', value: 'MYTOKEN' })],
      holderRequirements: [credentialRequirement(registrarParty, { property: 'canTransfer', value: 'MYTOKEN' })],
      useBlockList: false,
    }),
  ],
});
```

See [`src/da-registry`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/da-registry) and
[`src/utils/ledger`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/utils/ledger) for the
source, and `test/unit/da-registry` for the behavior evidence.
