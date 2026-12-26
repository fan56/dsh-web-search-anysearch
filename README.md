<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-web-search-anysearch icon">

  # dsh-web-search-anysearch

  **Web search for [dsh](https://github.com/deepseek-ai/deepseek-harness) via [AnySearch](https://anysearch.com) — install, restart, and `web_search` runs on AnySearch. No key needed to start.**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-web-search-anysearch.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-web-search-anysearch)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | [简体中文](README.zh.md)
</div>

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-web-search-anysearch/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

## Highlights

- **Zero configuration.** The plugin mounts itself and claims the `web_search` default at the bundle layer — anonymous access is valid AnySearch usage, so with no key and no setup the model's `web_search` tool runs on AnySearch.
- **The model notices nothing.** It registers into the host's `ctx.web` seam, so the model keeps calling the same `web_search` tool with the same citation formatting and bounds — only the engine behind it changes.
- **Citeable sources.** AnySearch's structured agent markdown is parsed into `title` / `url` / snippet sources with duplicate URLs deduped. If the format ever drifts, the whole payload passes through as content — a search never fails just because the parser did.
- **Your key stays managed.** The optional API key lives in dsh's credentials service, never in a config file. A write-only field on the plugin's own row in **Settings → Plugins** saves or clears it — it applies to the next search, no restart.
- **Stateless.** No cache, no config writes, no on-disk state. Uninstall and the host reverts `web_search` to its default as if the plugin was never installed.
- **Your patch layer wins.** Keep another engine as the default with one line in your own patch layer — the plugin's claim never outranks it.
- **Pin a vertical.** Route searches through one of 17 verticals (`finance`, `academic`, `code`, …) with a single `domain` config key.

## Install

One command:

```sh
dsh plugin --profile <name> add @aiwayds/dsh-web-search-anysearch
```

`dsh plugin` installs the package into the profile and registers the bundle entry automatically. **Restart dsh** — that is the whole install: the model's `web_search` tool runs on AnySearch with zero configuration (anonymous access needs no key).

Requires **dsh >= 0.3.0-rc.1** — this plugin targets the dsh RC/stable line only. The `@deepseek-ai/*` packages are peer dependencies by design: they resolve to the profile's single shared dsh closure, never into the plugin.

Local development: `dsh plugin --profile <name> add link:/path/to/dsh-web-search-anysearch`.

## Turn it on

| Scenario | What to do |
|---|---|
| Just installed | Nothing — `web_search` already runs on AnySearch at anonymous rate limits |
| Need higher rate limits | Grab a free key at [anysearch.com/console/api-keys](https://anysearch.com/console/api-keys), then **Settings → Plugins → the `dsh-web-search-anysearch` bundle → its `web-search-anysearch` row → Configure** and paste it (or edit the credentials file directly) |
| Keep another engine as default | Add `searchProvider: <id>` to your **own** patch layer — it always outranks the plugin's claim |
| Pin a vertical | Set `domain` in the plugin config (17 verticals available) |
| Verify which engine owns `web_search` | `dsh --profile <name> --dump-config \| grep -A3 'id: web$'` |

## More details

- **Configuration keys, credential resolution, transport and error contract, GUI key row behavior, uninstall, troubleshooting, development** — [English](docs/configuration.md) · [简体中文](docs/configuration.zh.md)
- The API-key row lives on the plugin's page in the Plugins section: one write-only field, a configured badge, and **Clear key**. Nothing is written into a configuration file, and a saved or cleared key applies to the next search without a restart.

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-web-search-anysearch/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

---

Licensed under the [Apache 2.0-NC License](./LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
