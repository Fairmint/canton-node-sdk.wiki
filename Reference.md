# Reference

This wiki does not copy generated method catalogs. Start at the curated public entrypoint and drill
into the subsystem that owns the behavior:

| Area | Source |
| --- | --- |
| Public exports | [`src/index.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/index.ts) |
| Unified client | [`src/Canton.ts`](https://github.com/Fairmint/canton-node-sdk/blob/main/src/Canton.ts) |
| Ledger, Validator, and Scan clients | [`src/clients`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/clients) |
| Configuration, auth, HTTP, errors, and logging | [`src/core`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/core) |
| Composed flows | [`src/utils`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/utils) |
| DA Registry tooling | [`src/da-registry`](https://github.com/Fairmint/canton-node-sdk/tree/main/src/da-registry) |
| Executable examples | [`examples`](https://github.com/Fairmint/canton-node-sdk/tree/main/examples) |
| Unit and integration evidence | [`test`](https://github.com/Fairmint/canton-node-sdk/tree/main/test) |

The declarations shipped with the installed version and adjacent TSDoc are the API reference.
