# 配置与参考

dsh-web-search-anysearch 技术参考：全部配置键、凭据解析顺序、传输与错误契约、GUI 密钥行行为、卸载、排障与开发。事实与远端 `main` 分支一致（核实日期 2026-12-22）。

## 配置（全部可选）

通过补丁层配置，启动时读取。共六个配置键，按 `src/index.ts` 的 schema 校验：

| 键 | 默认值 | 说明 |
|---|---|---|
| `apiKeyEnv` | `ANYSEARCH_API_KEY` | 凭据**引用名**，每次搜索都重新解析。volatile 字段：设置写入即时生效，无需重启。空白值回退到默认名（provider 与 GUI 两侧一致处理） |
| `apiKey` | —（不设） | 明文 Key；优先于引用名。刻意不做成 volatile：插件激活时读一次。设置编辑本该走的是引用名这条路由 |
| `endpoint` | `https://api.anysearch.com/mcp` | JSON-RPC 端点。解析顺序：配置值 → 环境变量 `ANYSEARCH_ENDPOINT` → 此默认值 |
| `timeoutMs` | `30000` | 单次请求预算（毫秒）；整数，最小 1000 |
| `domain` | —（通用搜索） | 钉死垂直域：`general`、`resource`、`social_media`、`finance`、`academic`、`legal`、`health`、`business`、`security`、`ip`、`code`、`energy`、`environment`、`agriculture`、`travel`、`film`、`gaming`（共 17 个）。`general` 或不设时不发送 `domain` 参数 |
| `maxResults` | `8` | 工具调用没带条数时的默认条数；会收敛到 [1, 10]——API 对 `max_results` 的硬上限是 10 |

## 凭据解析

每次搜索按以下顺序：

1. 配置里非空的明文 `apiKey`——直接使用。
2. 否则解析 `apiKeyEnv` 引用（默认 `ANYSEARCH_API_KEY`）：走 dsh 凭据服务（`~/.dsh/.credentials.yaml`）；没有凭据服务时读启动环境的环境变量。
3. 引用解析不到（或解析失败）时，这次搜索**降级为匿名**访问，不会失败。

匿名访问是合法的 AnySearch 用法，限额更低。匿名搜索触到配额时，报错信息会点名该去存哪个引用（例如 `anonymous access is rate-limited; store "ANYSEARCH_API_KEY" through the credentials service for higher limits`）。

GUI（设置 → 插件 → `dsh-web-search-anysearch` bundle → `web-search-anysearch` 行 → Configure）写入的是 provider 读取的**同一个**引用——即本行自己的 `apiKeyEnv`，未指名时回退默认——页面与 provider 永远不会各说各话：

- 字段**只写不读**：页面只知道「是否已配置」，拿不到密钥本身。
- **留空保存不写任何东西**；删除密钥是单独的**清除密钥**按钮（点两次确认——清除是即时生效的破坏性操作）。
- 来自启动环境或 `.env` 兜底的密钥会被标为**只读**。
- `apiKeyEnv` 在输入过程中被改指时，输入到一半的密钥会被丢弃。
- 所有变更都在**下一次搜索**生效；无需重启。

## 传输

- 每次搜索一个 `POST https://api.anysearch.com/mcp`：JSON-RPC 2.0 `tools/call`，**无状态**——没有 `initialize`、没有会话、每次请求一条新连接，与 AnySearch 官方参考 CLI 一致。
- 仅在解析到密钥时发送 `Authorization: Bearer <key>`，否则省略。
- 每个请求用原生 `node:https`（不用 `fetch`/undici）——官方 CLI 同样如此，避开该端点上已知的 undici 连接池挂起问题。支持 `http:` 以便测试跑本地服务器。
- 套接字超时为 `timeoutMs`（默认 30000 毫秒）。错误摘录截断到约 300 字符。
- 只向模型暴露通用 `search` 工具。更丰富的 MCP 层能力（`get_sub_domains` 垂直路由、`batch_search`、`extract`）请把 MCP 客户端直接指向 AnySearch。

## 错误契约

| 条件 | 结果 |
|---|---|
| 取消（abort 信号） | `WEB_ABORTED` |
| 传输失败、非 2xx 状态、JSON-RPC 错误、`isError` 工具结果 | `WEB_PROVIDER_ERROR`，附 provider 的原始信息 |
| 匿名触到限额（报错匹配限额/配额类模式） | `WEB_PROVIDER_ERROR`，追加指向凭据引用名的提示 |
| `available()` | 纯本地检查——端点必须能被 `URL` 解析；从不访问网络 |

## Markdown 解析

AnySearch 以结构化 Markdown 回答（`### 1. 标题` 块，内含 `- **URL**: …` 行）。解析器：

- 每个块映射为一条来源：`title`、`url`、按序拼接的摘要行。
- 按 URL 去重，先到先得；没有可解析 URL 的块被丢弃。
- 相对格式的 `date:` / `sitelinks:` 标注保留在摘要文本里——它们不是 ISO-8601 时间戳，所以 `publishedAt` 永远不会被设置。
- 全都解析不出来时，把**整段内容**作为 `content` 原样交给模型——搜索仍然给模型返回结果。

## 引擎选择

bundle 补丁做两件事：挂载插件，并在宿主 `web` 行上认领 `searchProvider: anysearch`，让选择开箱即用。层级：bundle 补丁在基础 bundle 之后、**任何用户补丁之前**生效，所以你自己的补丁层永远赢：

```yaml
# profile cordis.patch.yml 或 ~/.dsh/cordis.patch.yml
- id: web
  config:
    searchProvider: tavily   # 或 deepseek-official、exa 等
```

查当前 `web_search` 归谁：

```sh
dsh --profile <name> --dump-config | grep -A3 'id: web$'
```

## 卸载

```sh
dsh plugin --profile <name> remove @aiwayds/dsh-web-search-anysearch
```

宿主自动清理整个安装：bundle 条目被剪掉、依赖被移除、补丁层随包消失——包括 `searchProvider: anysearch` 认领，`web_search` 还原为宿主默认。启动冒烟测试验证了这一点：卸载后的组合配置里必须既没有插件条目也没有该认领。

没有需要清理的磁盘状态：插件无状态（不缓存、不写配置）。可选的 API Key 存在宿主管理的凭据文档里——不想要就去那里删。

一个注意点：如果你曾把选择手动抄进**自己的**补丁层（profile 或 home 的 `cordis.patch.yml` 里写了 `searchProvider: anysearch`），这一行会比插件活得久——搜索会以 `WEB_PROVIDER_UNAVAILABLE`（没有注册该 id 的 provider）失败，删掉这行才恢复。

## 排障

| 症状 | 处理 |
| --- | --- |
| 报错以 `anonymous access is rate-limited; store "ANYSEARCH_API_KEY" …` 结尾 | 匿名配额用尽——往该引用名下存一个 Key（GUI 行或凭据文件） |
| `AnySearch request timed out after …ms` | 端点在 `timeoutMs` 内没有应答；调大它（最小 1000）或检查网络/代理 |
| `AnySearch API error (HTTP …)` | 端点返回非 2xx；检查 `endpoint`、Key 有效性与服务状态 |
| `AnySearch returned an unprocessable response body` | 端点返回了非 JSON——通常是代理问题或 `endpoint` 配错 |
| 搜索仍然走旧引擎 | 你自己的补丁层也认领了 `searchProvider`——设计上它压过插件；用 `--dump-config` 核对 |
| 卸载后报 `WEB_PROVIDER_UNAVAILABLE` | 你自己的补丁层里残留了手抄的 `searchProvider: anysearch` 行——删掉即可 |

## 开发

```sh
npm install
npm run check   # tsc --noEmit
npm test        # build + node --test（传输测试跑本地 HTTP 服务器；
                #  markdown 夹具来自真实 API 载荷）
```

改完 `src/` 后运行 `npm run build` 并重启 dsh。浏览器侧（`src/client.ts` → `lib/client.js`）是网页直接执行的 classic script，所以构建还会跑 `scripts/build-client.mjs`：它剥掉 tsc 添加的 module 标记，并在产物带模块语法时让构建失败。测试套件同样覆盖 Client 半边：产物形态、认领的行页面、执行的凭据写入。

---

本项目基于 [Apache 2.0-NC 许可证](../LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
