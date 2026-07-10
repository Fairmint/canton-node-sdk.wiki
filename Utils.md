# Utility functions

Utilities are **named exports** alongside `Canton` / `clients` — they encode common flows (party creation, Amulet transfers, external signing, mining rounds, fee parsing) so you do not hand-build every command.

## Quick samples

### Party

[`createParty`](Examples) — uses **`LedgerJsonApiClient`** + **`ValidatorApiClient`**.

### Amulet

[`createTransferOffer`](Examples), [`acceptTransferOffer`](Examples), and related helpers for locked coins and pre-approval.

### Fees

[`parseFeesFromEventTree`](Reference), [`formatFeeAmount`](Reference).

### Health

[`waitForReady`](Health-checks) — polls `Canton.checkHealth()` until selected services are healthy.

## Complete list

See **[Reference](Reference)** and search for Traffic, External signing, or Transaction batches for adjacent helpers.

Source tree: [`src/utils`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/utils).
