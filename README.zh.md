<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-web-search-anysearch 图标">

  # dsh-web-search-anysearch

  **给 [dsh](https://github.com/deepseek-ai/deepseek-harness) 接上 [AnySearch](https://anysearch.com) 网页搜索——装完重启，`web_search` 就跑在 AnySearch 上，起步不需要 API Key。**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-web-search-anysearch.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-web-search-anysearch)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | [简体中文](README.zh.md)
</div>

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-web-search-anysearch/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

## 亮点

- **零配置**：插件自己挂载，并在 bundle 层认领 `web_search` 默认引擎——匿名访问就是合法的 AnySearch 用法，没有 Key、不做任何设置，模型的 `web_search` 工具就已经跑在 AnySearch 上。
- **模型无感知**：provider 注册进宿主的 `ctx.web` 接缝，模型继续调用同一个 `web_search` 工具，引用格式与条数上限都不变——变的只是背后的引擎。
- **结果可引用**：AnySearch 面向 agent 的结构化 Markdown 被解析成 `title` / `url` / 摘要来源，重复 URL 自动去重。就算返回格式漂移到解析不出来，也会把整段内容原样交给模型——解析器失效不会让搜索失败。
- **Key 由宿主托管**：可选的 API Key 存在 dsh 的凭据服务里，不进任何配置文件。在 **设置 → 插件** 里插件自己的那一行上有只写字段，保存或清除都在那里点——下一次搜索即生效，不用重启。
- **无状态**：不缓存、不写配置、不留任何磁盘状态。卸载后宿主把 `web_search` 还原为默认引擎，就像插件从没装过。
- **你的补丁层说了算**：想保留别的默认引擎，在自己的补丁层写一行即可——插件的认领永远压不过你的补丁。
- **可钉死垂直域**：一个 `domain` 配置项就能把搜索路由到 17 个垂直域之一（`finance`、`academic`、`code`…）。

## 安装

一条命令：

```sh
dsh plugin --profile <name> add @aiwayds/dsh-web-search-anysearch
```

`dsh plugin` 会把包装进 profile 并自动注册 bundle 条目。**装完重启 dsh**——安装到此为止：零配置，模型的 `web_search` 就跑在 AnySearch 上（匿名访问不需要 Key）。

要求 **dsh >= 0.3.0-rc.1**——本插件只支持 dsh RC/stable 线。`@deepseek-ai/*` 系列刻意设计为 peer 依赖：它们解析到 profile 里唯一的共享 dsh 闭包，不会装进插件自己。

本地开发：`dsh plugin --profile <name> add link:/path/to/dsh-web-search-anysearch`。

## 开启

| 场景 | 做什么 |
|---|---|
| 刚装完 | 什么都不用做——`web_search` 已经跑在 AnySearch 的匿名限额上 |
| 需要更高限额 | 到 [anysearch.com/console/api-keys](https://anysearch.com/console/api-keys) 领免费 Key，然后在 **设置 → 插件 → `dsh-web-search-anysearch` bundle → `web-search-anysearch` 行 → Configure** 粘贴（或直接编辑凭据文件） |
| 想用别的默认引擎 | 在**自己的**补丁层加一行 `searchProvider: <id>`——它永远优先于插件的认领 |
| 钉死垂直域 | 在插件配置里设 `domain`（共 17 个垂直域） |
| 查当前 `web_search` 归谁 | `dsh --profile <name> --dump-config \| grep -A3 'id: web$'` |

## 更多细节

- **配置键、凭据解析顺序、传输与错误契约、GUI 密钥行行为、卸载、排障、开发**——[简体中文](docs/configuration.zh.md) · [English](docs/configuration.md)
- API Key 行在插件区的插件页上：一个只写字段、一张「是否已配置」徽标，外加**清除密钥**按钮。不写任何配置文件，保存或清除都在下一次搜索生效，无需重启。

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-web-search-anysearch/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

---

本项目基于 [Apache 2.0-NC 许可证](./LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
