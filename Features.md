# Features & benefits

## Developer experience

- **Full TypeScript** — request / response shapes for Ledger, Validator, and Scan operations.
- **Unified or modular** — use **`Canton`** for one config surface, or construct **`CantonRuntime`** + a single client.
- **Env-first config** — **`EnvLoader`** maps conventional env vars to **`CantonConfig`**.

## Security & operations

- **OAuth2** — `AuthenticationManager` handles token fetch and refresh for client-credentials flows.
- **Structured errors** — **`CantonError`** hierarchy (`Configuration`, `Authentication`, `Api`, `Validation`, `Network`) plus **`ErrorCode`** where available.
- **Logging** — inject a logger and enable **`debug`** for verbose traces.

## Coverage

- **Ledger JSON API v2** — commands, ACS, packages/DAR, updates, users/rights, identity providers, interactive submission, streams — see **[Reference](Reference)** (LedgerJsonApiClient group).
- **Validator API** — wallet, transfers, scan-proxy reads, topology — **[Reference](Reference)** (Validator group).
- **Scan API** — generated reads and endpoint helpers — **[Reference](Reference)** (Scan group).
- **Utilities** — parties, Amulet, traffic, external signing, mining, parsers — filter the **[Reference](Reference)** table.

## Next

- **[Quickstart](Getting-started)** · **[Reference](Reference)** · **[Examples](Examples)**
