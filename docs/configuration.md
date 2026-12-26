# Configuration and reference

Technical reference for dsh-web-search-anysearch: every config key, how the credential is resolved, the transport and error contract, the GUI key row, uninstall, troubleshooting and development. Facts match the remote `main` branch (verified 2026-12-22).

## Configuration (all optional)

Configured through a patch layer, read at startup. There are exactly six keys, validated against the schema in `src/index.ts`:

| Key | Default | Notes |
|---|---|---|
| `apiKeyEnv` | `ANYSEARCH_API_KEY` | Credential **reference** name, re-resolved on every search. Volatile: a settings write applies without a restart. A blank or whitespace-only value falls back to the default (both the provider and the GUI row do) |
| `apiKey` | — (unset) | Literal key; wins over the reference. Not volatile on purpose: read once when the plugin activates. The reference is the route a settings edit is meant to move |
| `endpoint` | `https://api.anysearch.com/mcp` | JSON-RPC endpoint. Resolution order: config value → env `ANYSEARCH_ENDPOINT` → this default |
| `timeoutMs` | `30000` | Per-request budget in ms; integer, minimum 1000 |
| `domain` | — (general) | Pin a vertical: `general`, `resource`, `social_media`, `finance`, `academic`, `legal`, `health`, `business`, `security`, `ip`, `code`, `energy`, `environment`, `agriculture`, `travel`, `film`, `gaming` (17 total). `general` or unset sends no `domain` argument |
| `maxResults` | `8` | Default result count when the tool call carries no bound; clamped to [1, 10] — the API caps `max_results` at 10 |

## Credential resolution

For each search, in order:

1. A non-empty literal `apiKey` in config — used as-is.
2. Otherwise the `apiKeyEnv` reference (default `ANYSEARCH_API_KEY`) is resolved through dsh's credentials service (`~/.dsh/.credentials.yaml`); without a credentials seam, the launching environment's variables are read instead.
3. If the reference resolves to nothing (or resolution fails), the search degrades to **anonymous** access instead of failing.

Anonymous access is valid AnySearch usage at lower rate limits. When an anonymous search hits the quota, the error message names the reference to store (e.g. `anonymous access is rate-limited; store "ANYSEARCH_API_KEY" through the credentials service for higher limits`).

The GUI (Settings → Plugins → the `dsh-web-search-anysearch` bundle → its `web-search-anysearch` row → Configure) writes the **same** reference the provider reads — the row's own `apiKeyEnv`, falling back to the default — so the page and the provider can never disagree:

- The field is **write-only**: the page is told only whether a key is configured, never the key itself.
- A **blank save writes nothing**; removing a key is the separate **Clear key** control (two clicks — it is destructive and immediate).
- A key supplied by the launching environment or a `.env` fallback is reported as **read-only**.
- A staged (half-typed) key is dropped if `apiKeyEnv` is re-pointed underneath it.
- Every change applies to the **next search**; no restart.

## Transport

- One `POST https://api.anysearch.com/mcp` per search: JSON-RPC 2.0 `tools/call`, **stateless** — no `initialize`, no session, one fresh connection per request, mirroring AnySearch's own reference CLI.
- `Authorization: Bearer <key>` is sent only when a key resolved; omitted otherwise.
- Raw `node:https` per request (not `fetch`/undici) — the official CLI does the same, avoiding a known undici connection-pool hang on this endpoint. `http:` is supported so tests can run against a local server.
- The socket timeout is `timeoutMs` (default 30000 ms). Error excerpts are truncated to ~300 characters.
- Only the general `search` tool is exposed to the model. Richer MCP-layer features (vertical routing via `get_sub_domains`, `batch_search`, `extract`) belong to an MCP client pointed at AnySearch.

## Error contract

| Condition | Result |
|---|---|
| Cancellation (abort signal) | `WEB_ABORTED` |
| Transport failure, non-2xx status, JSON-RPC error, or an `isError` tool result | `WEB_PROVIDER_ERROR` with the provider's message surfaced |
| Anonymous rate limit (message matches rate-limit/quota patterns) | `WEB_PROVIDER_ERROR` with a pointer to the credential reference appended |
| `available()` | Local check only — the endpoint must be a parseable URL; never touches the network |

## Markdown parsing

AnySearch answers in structured markdown (`### 1. Title` blocks with `- **URL**: …` lines). The parser:

- Maps each block to a source: `title`, `url`, joined snippet lines.
- Dedupes by URL, first occurrence wins; blocks without a parseable URL are dropped.
- Keeps relative `date:` / `sitelinks:` annotations inside the snippet text — they are not ISO-8601 timestamps, so `publishedAt` is never set.
- Falls back to handing the **whole payload** through as `content` when nothing parses — the search still returns results to the model.

## Engine selection

The bundle patch does two things: it mounts the plugin, and it claims the host `web` row with `searchProvider: anysearch` so the selection is out-of-the-box. Layering: bundle patches apply after the base bundle and **before** any user patch, so your own layer always wins:

```yaml
# profile cordis.patch.yml or ~/.dsh/cordis.patch.yml
- id: web
  config:
    searchProvider: tavily   # or deepseek-official, exa, ...
```

Verify which engine owns `web_search`:

```sh
dsh --profile <name> --dump-config | grep -A3 'id: web$'
```

## Uninstall

```sh
dsh plugin --profile <name> remove @aiwayds/dsh-web-search-anysearch
```

The host auto-cleans the whole install: the bundle entry is spliced out, the dependency is removed, and the patch layer drops with the package — including the `searchProvider: anysearch` claim, so `web_search` reverts to the host default. Verified by the boot smoke test: after removal, the composed config must no longer contain the plugin entry nor the claim.

There is no on-disk state to clean up: the plugin is stateless (no cache, no config writes). The optional API key lives in the host-owned credentials document — remove it there if unwanted.

One caveat: if you hand-copied the selection into your **own** patch layer (`searchProvider: anysearch` in the profile or home `cordis.patch.yml`), that line outlives the plugin — searches then fail with `WEB_PROVIDER_UNAVAILABLE` (no provider with that id is registered) until you delete the line.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Error ends with `anonymous access is rate-limited; store "ANYSEARCH_API_KEY" …` | Anonymous quota reached — store a key under that reference (GUI row or credentials file) |
| `AnySearch request timed out after …ms` | The endpoint did not answer within `timeoutMs`; raise it (minimum 1000) or check network/proxy |
| `AnySearch API error (HTTP …)` | The endpoint returned a non-2xx status; check `endpoint`, key validity, and service status |
| `AnySearch returned an unprocessable response body` | The endpoint answered non-JSON — usually a proxy or a wrong `endpoint` value |
| Searches still run on the old engine | Your own patch layer claims `searchProvider` too — it outranks the plugin by design; check `--dump-config` |
| `WEB_PROVIDER_UNAVAILABLE` after uninstall | A hand-copied `searchProvider: anysearch` line remains in your patch layer — delete it |

## Development

```sh
npm install
npm run check   # tsc --noEmit
npm test        # build + node --test (transport runs against a local HTTP server;
                #  markdown fixtures come from real API payloads)
```

After editing `src/`, run `npm run build` and restart dsh. The browser half (`src/client.ts` → `lib/client.js`) is a classic script the web page evaluates directly, so the build also runs `scripts/build-client.mjs`, which strips the module marker tsc adds and fails the build if the artifact ever carries module syntax. The test suite covers the Client half too: artifact shape, the row page it claims, and the credential writes it performs.

---

Licensed under the [Apache 2.0-NC License](../LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
