# Canton Node SDK (`@fairmint/canton-node-sdk`)

> Low-level TypeScript SDK for interacting with Canton blockchain nodes.

Example commands and snippets: [[Examples]]. Consumer docs (quickstart, API reference, guides) live on this wiki — start at [[Getting-started]] or the [[Reference]] hub.

## AI Agents: Read This First

Before working in this repo, clone or update the local wiki copy and read `Home.md`:

```bash
if [ -d wiki/.git ]; then git -C wiki pull; else git clone https://github.com/fairmint/canton-node-sdk.wiki.git wiki; fi
```

## Quick Commands

```bash
npm run lint && npm run build && npm test # After any change
npm run build:core # Generate + compile only
npm run test:watch # Dev mode
npm run fix # REQUIRED before commit
```

## Architecture

### Client Hierarchy

```
BaseClient (OAuth2 auth)          SimpleBaseClient (no auth)
       │                                     │
       ├── LedgerJsonApiClient      └── LighthouseClient
       ├── ValidatorApiClient
       └── ScanApiClient
```

### Operation Pattern

Use factory functions for most operations:

```typescript
// REST operations - use createApiOperation
export const GetVersion = createApiOperation<void, GetVersionResponse>({
  paramsSchema: z.void(),
  method: 'GET',
  buildUrl: (_params, apiUrl) => `${apiUrl}/v2/version`,
});

// WebSocket operations - use createWebSocketOperation
export const SubscribeToCompletions = createWebSocketOperation<Params, Request, Message>({
  paramsSchema: CompletionStreamRequestSchema,
  buildPath: (_params, _apiUrl) => '/v2/commands/completions',
  buildRequestMessage: (params, client) => ({
    /* ... */
  }),
});
```

Use classes for complex operations needing async pre-processing or state management:

```typescript
// Class pattern for operations with async defaults
export class GetMemberTrafficStatus extends ApiOperation<Params, Response> {
  async execute(params: Params): Promise<Response> {
    const domainId = params.domainId ?? (await getCurrentMiningRoundDomainId(this.client));
    // ...
  }
}
```

See [[Contributing]] for detailed pattern guidelines.

### Configuration

Environment variables follow: `CANTON_{NETWORK}_{PROVIDER}_{SETTING}`

```
CANTON_DEVNET_5N_LEDGER_JSON_API_URI=https://...
CANTON_DEVNET_5N_LEDGER_JSON_API_CLIENT_ID=...
CANTON_DEVNET_5N_LEDGER_JSON_API_CLIENT_SECRET=...
```

Use `EnvLoader.getConfig()` to load programmatically.

## File Structure

```
src/
├── clients/
│   ├── register.ts         # All client exports
│   ├── ledger-json-api/    # Ledger JSON API client
│   │   ├── LedgerJsonApiClient.ts
│   │   ├── operations/     # One class per endpoint
│   │   └── schemas/        # Zod schemas, generated types
│   ├── validator-api/      # Validator API client
│   └── scan-api/           # Scan API client
├── utils/                  # Utility functions (createParty, etc.)
├── auth/                   # AuthenticationManager (OAuth2)
└── errors/                 # Custom error classes
```

## Adding a New API Client

1. Add OpenAPI spec to `specs/`
2. Run `npm run generate:openapi`
3. Create client class extending `BaseClient` or `SimpleBaseClient`
4. Implement operations in `operations/`
5. Export from `src/clients/register.ts`

## Adding a New Operation

1. Create class in `src/clients/{api}/operations/`
2. Extend `ApiOperation` or `SimpleApiOperation`
3. Define `path`, `method`, request/response schemas
4. Add to client class and export

## Error Hierarchy

```typescript
CantonError            // Base
├── ConfigurationError // Missing/invalid config
├── AuthenticationError // OAuth2 failures
├── ApiError           // HTTP errors
├── ValidationError    // Schema validation
└── NetworkError       // Connection issues
```

## TypeScript Strictness

- `noImplicitAny`, `noImplicitReturns`, `exactOptionalPropertyTypes`
- Always provide explicit return types
- Never use `any`

## Testing

- Unit tests in `test/unit/`
- Integration tests require LocalNet (see below)
- Run specific test: `npm test path/to/test.spec.ts`

## LocalNet (cn-quickstart)

Git submodule for local Canton Network development and testing.

```bash
# One-time setup
npm run localnet:quickstart

# Quick start
npm run localnet:start

# Check status
npm run localnet:status

# Run smoke checks
npm run localnet:smoke

# Run integration tests
npm run test:integration

# Stop localnet
npm run localnet:stop

# One-shot: setup + start + smoke + test
npm run localnet:verify
```

`localnet:start` uses a fast startup path when quickstart build artifacts already exist. To force a full rebuild:

```bash
CANTON_LOCALNET_FORCE_FULL_START=true npm run localnet:start
```

### Use LocalNet from Other Repos

Install this package as a dev dependency and wire the bundled scripts:

```json
{
  "scripts": {
    "localnet:start": "bash ./node_modules/@fairmint/canton-node-sdk/scripts/localnet/start-localnet.sh",
    "localnet:stop": "bash ./node_modules/@fairmint/canton-node-sdk/scripts/localnet/stop-localnet.sh",
    "localnet:smoke": "bash ./node_modules/@fairmint/canton-node-sdk/scripts/localnet/localnet-cloud.sh smoke"
  }
}
```

## External Signing

For user-controlled private keys (wallets):

1. Generate keypair (`@stellar/stellar-base`)
2. `createExternalParty()` - Onboard party
3. `prepareExternalTransaction()` - Get hash to sign
4. Sign with private key
5. `executeExternalTransaction()` - Submit

See [[External-signing]] for the full walkthrough.

## NPM Publishing

The package `@fairmint/canton-node-sdk` is automatically published to NPM when changes are merged to `main`.

On every merge to `main`, CI automatically:
- Builds the package and runs tests
- Increments the patch version in `package.json`
- Generates a changelog from commits since last release
- Publishes to NPM
- Creates and pushes a git tag (e.g., `v0.0.128`)

Public documentation for the SDK lives in **this wiki** (quickstart, reference pages, guides, external signing). The npm package README remains the short entry point for the repo.

**Version bumping:**
- Patch bumps (0.0.127 → 0.0.128): Automatic on every merge to main
- Minor/Major bumps: Manually update `package.json` version before merging

## Shared Conventions

See [canton/AGENTS.md](https://github.com/fairmint/canton/blob/main/AGENTS.md#shared-conventions-all-fairmint-repos) for PR workflow, git workflow, dependencies, non-negotiables, and Linear integration.

## Git Hooks

Before committing or pushing, run these checks:

| Step  | Command         | Purpose                |
| ----- | --------------- | ---------------------- |
| Lint  | `npm run fix`   | Fix linting/formatting |
| Test  | `npm test`      | Ensure tests pass      |
| Build | `npm run build` | Verify compilation     |

Husky hooks should enforce this automatically.

## Docs

- **[[Getting-started]]** — install, env vars, first calls
- **[[Reference]]** — hub linking to every hand-written method / utility page under `reference/`
- **[[Guides]]** — task-focused recipes + links to deeper pages
- **[[Examples]]** — runnable `examples/` scripts
- **[[External-signing]]**, **[[LocalNet-testing]]**, **[[Features]]**, **[[Utils]]**
- **Module intros:** [[Ledger-JSON-API]], [[Validator-API]], [[Party-utilities]] (short prose; pair with `reference/` pages)
- **[[Contributing]]** — SDK contributor patterns

## Related Repos

| Repo                          | Purpose                                      | Docs                                                                     |
| ----------------------------- | -------------------------------------------- | ------------------------------------------------------------------------ |
| `canton`                      | Trading infrastructure, ADRs                 | `AGENTS.md`                                                              |
| `canton-explorer`             | Next.js explorer UI                          | `AGENTS.md`, [cantonops.fairmint.com](https://cantonops.fairmint.com/)   |
| `canton-fairmint-sdk`         | Shared TypeScript utilities                  | `AGENTS.md`                                                              |
| `ocp-canton-sdk`              | High-level OCP TypeScript SDK                | `AGENTS.md`, [ocp-canton-sdk.fairmint.com](https://ocp-canton-sdk.fairmint.com/) |
| `ocp-equity-certificate`      | Soulbound equity certificate smart contracts | `AGENTS.md`                                                              |
| `open-captable-protocol-daml` | DAML contracts (OCF impl)                    | `AGENTS.md`                                                              |
