# Ledger JSON API reference

These pages document [`LedgerJsonApiClient`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/clients/ledger-json-api/index.ts) on `canton.ledger`, plus [`waitForCompletion`](./wait-for-completion) and [`waitForCompletionWithMetadata`](./wait-for-completion-with-metadata), exported from `@fairmint/canton-node-sdk` alongside the client.

## Commands

- [`submitAndWait`](./submit-and-wait) — synchronous submit, minimal response
- [`submitAndWaitForTransaction`](./submit-and-wait-for-transaction) — submit and return a transaction
- [`submitAndWaitForTransactionTree`](./submit-and-wait-for-transaction-tree) — submit and return a transaction tree
- [`submitAndWaitForReassignment`](./submit-and-wait-for-reassignment) — blocking reassignment batch
- [`asyncSubmit`](./async-submit) — non-blocking command submit
- [`asyncSubmitReassignment`](./async-submit-reassignment) — non-blocking reassignment
- [`completions`](./completions) — HTTP completion polling (batch cursor)
- [`subscribeToCompletions`](./subscribe-to-completions) — WebSocket completions

## Parties

- [`allocateParty`](./allocate-party)
- [`listParties`](./list-parties)
- [`getParties`](./get-parties)
- [`getPartyDetails`](./get-party-details)
- [`updatePartyDetails`](./update-party-details)
- [`getParticipantId`](./get-participant-id)
- [`generateExternalPartyTopology`](./generate-external-party-topology)
- [`allocateExternalParty`](./allocate-external-party)

## Packages

- [`listPackages`](./list-packages)
- [`getPackageStatus`](./get-package-status)
- [`uploadDarFile`](./upload-dar-file)

## State and ACS

- [`getLedgerEnd`](./get-ledger-end)
- [`getActiveContracts`](./get-active-contracts)
- [`getConnectedSynchronizers`](./get-connected-synchronizers)
- [`getLatestPrunedOffsets`](./get-latest-pruned-offsets)

## Updates and transactions

- [`getUpdateById`](./get-update-by-id)
- [`getUpdateByOffset`](./get-update-by-offset)
- [`getTransactionById`](./get-transaction-by-id)
- [`getTransactionByOffset`](./get-transaction-by-offset)
- [`getTransactionTreeById`](./get-transaction-tree-by-id)
- [`getTransactionTreeByOffset`](./get-transaction-tree-by-offset)
- [`subscribeToUpdates`](./subscribe-to-updates)
- [`getEventsByContractId`](./get-events-by-contract-id)

## Completion helpers

- [`waitForCompletion`](./wait-for-completion)
- [`waitForCompletionWithMetadata`](./wait-for-completion-with-metadata)

## Interactive submission

- [`interactiveSubmissionPrepare`](./interactive-submission-prepare)
- [`interactiveSubmissionExecute`](./interactive-submission-execute)
- [`interactiveSubmissionAllocateParty`](./interactive-submission-allocate-party)
- [`interactiveSubmissionCreateUser`](./interactive-submission-create-user)
- [`interactiveSubmissionUploadDar`](./interactive-submission-upload-dar)
- [`interactiveSubmissionGetPreferredPackageVersion`](./interactive-submission-get-preferred-package-version)
- [`interactiveSubmissionGetPreferredPackages`](./interactive-submission-get-preferred-packages)

## Users and rights

- [`createUser`](./create-user)
- [`getUser`](./get-user)
- [`updateUser`](./update-user)
- [`deleteUser`](./delete-user)
- [`listUsers`](./list-users)
- [`grantUserRights`](./grant-user-rights)
- [`listUserRights`](./list-user-rights)
- [`revokeUserRights`](./revoke-user-rights)
- [`updateUserIdentityProvider`](./update-user-identity-provider)

## Identity providers

- [`createIdentityProviderConfig`](./create-identity-provider-config)
- [`listIdentityProviderConfigs`](./list-identity-provider-configs)
- [`getIdentityProviderConfig`](./get-identity-provider-config)
- [`updateIdentityProviderConfig`](./update-identity-provider-config)
- [`deleteIdentityProviderConfig`](./delete-identity-provider-config)

## Version and authenticated user

- [`getVersion`](./get-version)
- [`getAuthenticatedUser`](./get-authenticated-user)
