# Examples

Maintained scripts under [`examples`](https://github.com/Fairmint/canton-node-sdk/tree/main/examples)
are the shortest end-to-end reference:

```bash
npx tsx examples/canton-quickstart.ts
npx tsx examples/localnet-with-oauth2.ts
npx tsx examples/create-party.ts alice 10
npx tsx examples/transfer-amulets.ts RECEIVER_PARTY_ID 5
npx tsx examples/external-signing.ts
npx tsx examples/scan-traffic-status.ts
```

Run examples only where the configured identity is authorized for the demonstrated operation. For
production-shaped behavior, continue into the
[integration tests](https://github.com/Fairmint/canton-node-sdk/tree/main/test/integration).
