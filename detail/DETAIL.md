### Found it useful? [Give it a Star on GitHub](https://github.com/fan56/dsh-web-search-anysearch/stargazers) · Follow the author on [Xiaohongshu](https://xhslink.cn/o/Qf1iWPJZiM)

![AnySearch web search preview](preview.svg)

Web search for dsh via AnySearch — install, restart, and `web_search` runs on AnySearch. No key needed to start.

## Highlights

- **Zero configuration.** The plugin mounts itself and claims the `web_search` default — anonymous access is valid AnySearch usage, so with no key and no setup the model's `web_search` tool runs on AnySearch.
- **The model notices nothing.** It registers into the host's `ctx.web` seam: same `web_search` tool, same citation formatting and bounds — only the engine behind it changes.
- **Citeable sources.** Structured agent markdown is parsed into `title` / `url` / snippet sources with duplicate URLs deduped. If the format ever drifts, the whole payload passes through as content — a search never fails just because the parser did.
- **Your key stays managed.** The optional API key lives in dsh's credentials service, never in a config file. A write-only field on the plugin's own row saves or clears it; it applies to the next search, no restart.
- **Stateless.** No cache, no config writes, no on-disk state. Uninstall and the host reverts `web_search` to its default as if the plugin was never installed.
- **Your patch layer wins.** Keep another engine as the default with one line in your own patch layer.
- **Pin a vertical.** One `domain` config key routes searches through one of 17 verticals (`finance`, `academic`, `code`, …).

## Install

```bash
dsh plugin --profile <name> add @aiwayds/dsh-web-search-anysearch
```

Restart dsh. That is the whole install: the model's `web_search` tool runs on AnySearch with zero configuration.

Requires dsh >= 0.3.0-rc.1 (the dsh RC/stable line). The `@deepseek-ai/*` packages are peer dependencies by design: they resolve to the profile's single shared dsh closure, never into the plugin.

## Turn it on

- **Just installed** — nothing to do; `web_search` already runs on AnySearch at anonymous rate limits.
- **Need higher limits** — grab a free key at [anysearch.com/console/api-keys](https://anysearch.com/console/api-keys), open **Settings → Plugins → the `dsh-web-search-anysearch` bundle → its `web-search-anysearch` row → Configure**, and paste it. The field is write-only; a blank save keeps the current key; **Clear key** (two clicks) removes it. Every change applies to the next search — no restart.
- **Keep another engine** — add `searchProvider: <id>` under `id: web` in your own patch layer; it always outranks the plugin's claim.
- **Pin a vertical** — set `domain` in the plugin config; `maxResults` and `timeoutMs` are optional too (defaults 8 and 30000 ms).
- **Verify** — run `dsh --profile <name> --dump-config` and check the `web` row's `searchProvider`.

Full reference — every config key, credential resolution, the transport and error contract, uninstall and troubleshooting — lives in [docs/configuration.md](https://github.com/fan56/dsh-web-search-anysearch/blob/main/docs/configuration.md) ([简体中文](https://github.com/fan56/dsh-web-search-anysearch/blob/main/docs/configuration.zh.md)).
