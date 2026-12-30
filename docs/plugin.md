# 在 DSH Web 中使用木牛

适合已经使用 DeepSeek Harness 的研究者。此包是本地 DSH 扩展，打开原生工作台后，在侧栏选择「木牛 · 科研现场」。不需要另装木牛 App。已测试 macOS Apple Silicon 上的 DSH Web 0.4.1-alpha.1、Node.js 24.22.3、pnpm 10 和 Python 3.11。暂不承诺其他版本、桌面壳或操作系统的兼容性。

## 安装

1. 从[本版发布页](https://github.com/TeamZaobi/muniu/releases/tag/v0.2.0-preview.2)下载以 .tgz 结尾的插件包和 SHA256SUMS。请保留本地包，以便 DSH 在需要时重新解析。
2. 确认 DSH Web 已关闭，并使用 `dsh --version` 核实当前版本。请用已经安装指定 DSH 的终端。已安装独立 App 的用户无需此步骤。
3. 在下载目录执行以下命令。安装仅使用本地压缩包，不执行包的安装脚本。

```sh
dsh plugin --profile web add --offline --ignore-scripts "$PWD/teamzaobi-muniu-0.2.0-preview.2.tgz"
```

如果文件存放在其他目录，请用实际绝对路径。接着在准备使用的工作目录中启动。

```sh
dsh --profile web --host 127.0.0.1
```

4. 在「木牛 · 科研现场」中先看虚构的双人阅片样例。展开画布后可以核查资料、接管节点及导出。在线委托沿用 DSH 的模型和凭据设置。先核对预览里的材料和目标节点，再决定是否发送。

## 数据与移除

本扩展提供研究画布、木牛科研预设及 12 个 Lind 入口。请使用信任的本机环境和插件。不要对外开放服务端口。项目存在 DSH 用户目录的 `muniu/canvas` 中。它与独立 App 的资料库分开。需要互通时先导出完整工作副本 JSON，再在另一端导入。模型账户、支付权限和原生会话不会随副本转移。

移除前先导出工作副本并关闭 Web 服务，然后运行 `dsh plugin --profile web remove @teamzaobi/muniu`。不要删除 DSH 个人目录。若显示旧页面，请彻底退出并重新启动 DSH Web。

这是独立的第三方扩展。DeepSeek Harness 由 DeepSeek 提供。木牛的发行和支持由本项目负责。

![DSH Web 侧栏中的木牛科研现场，内容均为仿真](../images/dsh-web.png)

## 许可

Copyright (c) 2026 Team Zaobi。公开预览 2 中有权授权的自有部分采用 [MITNC-1.0（No Claude）](https://github.com/TeamZaobi/muniu/blob/v0.2.0-preview.2/LICENSE)，第三方组件保留原许可。分发副本或实质性部分时，请随附完整许可并遵守第 2 节的排除及传递条款。
