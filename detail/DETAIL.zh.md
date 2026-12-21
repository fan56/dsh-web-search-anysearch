### 觉得有用？[去 GitHub 点个 Star](https://github.com/fan56/dsh-web-search-anysearch/stargazers) · 关注作者[小红书主页](https://xhslink.cn/o/Qf1iWPJZiM)

![AnySearch 网页搜索预览](preview.zh.svg)

给 dsh 接上 AnySearch 网页搜索——装完重启，`web_search` 就跑在 AnySearch 上，起步不需要 API Key。

## 亮点

- **零配置**：插件自己挂载并认领 `web_search` 默认引擎——匿名访问就是合法的 AnySearch 用法，没有 Key、不做任何设置，模型的 `web_search` 就已经跑在 AnySearch 上。
- **模型无感知**：provider 注册进宿主的 `ctx.web` 接缝：同一个 `web_search` 工具，引用格式与条数上限都不变——变的只是背后的引擎。
- **结果可引用**：面向 agent 的结构化 Markdown 被解析成 `title` / `url` / 摘要来源，重复 URL 自动去重。就算返回格式漂移，也会把整段内容原样交给模型——解析器失效不会让搜索失败。
- **Key 由宿主托管**：可选的 API Key 存在 dsh 的凭据服务里，不进任何配置文件。插件自己那一行上的只写字段负责保存或清除；下一次搜索即生效，无需重启。
- **无状态**：不缓存、不写配置、不留任何磁盘状态。卸载后宿主把 `web_search` 还原为默认引擎，就像插件从没装过。
- **你的补丁层说了算**：想保留别的默认引擎，在自己的补丁层写一行即可。
- **可钉死垂直域**：一个 `domain` 配置项就能把搜索路由到 17 个垂直域之一（`finance`、`academic`、`code`…）。

## 安装

```bash
dsh plugin --profile <name> add @aiwayds/dsh-web-search-anysearch
```

重启 dsh。安装到此为止：零配置，模型的 `web_search` 就跑在 AnySearch 上。

要求 dsh >= 0.3.0-rc.1（dsh RC/stable 线）。`@deepseek-ai/*` 系列刻意设计为 peer 依赖：它们解析到 profile 里唯一的共享 dsh 闭包，不会装进插件自己。

## 开启

- **刚装完**——什么都不用做；`web_search` 已经跑在 AnySearch 的匿名限额上。
- **需要更高限额**——到 [anysearch.com/console/api-keys](https://anysearch.com/console/api-keys) 领免费 Key，打开 **设置 → 插件 → `dsh-web-search-anysearch` bundle → `web-search-anysearch` 行 → Configure** 粘贴。字段只写不读；留空保存即保持当前密钥；**清除密钥**（点两次确认）删除它。所有变更在下一次搜索生效——无需重启。
- **想用别的引擎**——在自己的补丁层给 `id: web` 加一行 `searchProvider: <id>`；它永远压过插件的认领。
- **钉死垂直域**——在插件配置里设 `domain`；`maxResults`、`timeoutMs` 也可选（默认 8 和 30000 毫秒）。
- **核对**——运行 `dsh --profile <name> --dump-config`，看 `web` 行的 `searchProvider`。

完整参考——全部配置键、凭据解析、传输与错误契约、卸载与排障——在 [docs/configuration.zh.md](https://github.com/fan56/dsh-web-search-anysearch/blob/main/docs/configuration.zh.md)（[English](https://github.com/fan56/dsh-web-search-anysearch/blob/main/docs/configuration.md)）。
