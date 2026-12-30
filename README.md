# 木牛 Muniu

**从一条临床观察、一张汇总表或一段已有文稿开始研究。**

木牛帮助你核对材料、拆解研究任务，保留每一步的判断和版本。可以独立使用，也可以把科研方法带到已有的 AI 助手中。

[下载公开预览 2](https://github.com/TeamZaobi/muniu/releases/tag/v0.2.0-preview.2)　·　[三分钟仿真练习](examples/README.md)　·　[反馈问题](https://github.com/TeamZaobi/muniu/issues/new/choose)

![木牛科研现场。左侧是可逐层缩放的研究路线，右侧对照周报和工作稿的疑点。全部数据均为虚构。](images/research.png)

## 选一个适合你的入口

三个包各自可用。桌面 App 已经包含 DSH 和 Lind，不必再装其他两个包。

| 我想做什么 | 下载 | 使用说明 |
| --- | --- | --- |
| 直接打开木牛，使用科研现场和研究画布 | [独立 App · Apple Silicon](https://github.com/TeamZaobi/muniu/releases/download/v0.2.0-preview.2/Muniu-0.2.0-preview.2-macOS-arm64.dmg) | [macOS 14+，临时签名，尚未公证](docs/app.md) |
| 在已有的 DeepSeek Harness 工作台里使用木牛 | [DSH 插件 · TGZ](https://github.com/TeamZaobi/muniu/releases/download/v0.2.0-preview.2/teamzaobi-muniu-0.2.0-preview.2.tgz) | [适配 DSH Web 0.4.1-alpha.1](docs/plugin.md) |
| 在已有的 Agent 中调用单项科研方法 | [Lind Skills · ZIP](https://github.com/TeamZaobi/muniu/releases/download/v0.2.0-preview.2/muniu-lind-skills-0.2.1-preview.2.zip) | [会诊入口及 11 个专项](docs/skills.md) |

**这是早期预览版。** Mac 可能拦截尚未公证的 App，请遵循设备安全策略。已在 Apple Silicon Mac 做本机验证，其他操作系统的独立应用暂未提供。可用 [SHA256SUMS](https://github.com/TeamZaobi/muniu/releases/download/v0.2.0-preview.2/SHA256SUMS) 核对下载文件。

## 打开后先试什么？

1. **找出一句容易写错的话。** 在 App 或插件的空白档案里打开双人阅片仿真样例。周报说「6 月补入 4 例」，工作稿写成「6 月 4 日」。点「核对依据」，查看修订前后。修改一句话和确认整篇报告分开操作。
2. **把研究留在原位。** 鼠标指向节点，滚动放大，拖动平移。可以把复杂任务逐层拆开，审阅后接入路线。接管手稿后，切回科研现场，找回上次进度。
3. **按需请助手参与。** 选中节点，打开「研究工具」。先预览目标和材料，再决定是否发送。助手的回复可以带回原节点，作为笔记或候选。
4. **保留自己的成果。** 导出 Markdown 阅读，导出 JSON 工作副本供以后在木牛中接续。请独立核对引用、统计口径和结论。

## 使用边界

- 首次练习请使用[纯仿真材料](examples/README.md)。不要上传原始病历、身份标识、密钥或未经授权的研究数据。导出副本可能含有原始材料和会话，请妥善保管。
- App 的样例和基础本机核对无需 API Key。在线委托使用你选择的模型服务，相关内容会发送给提供商，可能产生费用。使用 Skills 时也要留意宿主的工具权限与数据设置。
- 仅供科研方法练习和流程评估。模型输出与自动检查需要人工复核，不用于临床决策，不代表伦理审批、同行评议或发表许可。
- 反馈请附软件版本、操作步骤和虚构样例。请先阅读[安全反馈说明](SECURITY.md)。

## 许可

**Copyright (c) 2026 Team Zaobi**　·　[MITNC-1.0（No Claude）](LICENSE)

从公开预览 2 起，本版独立 App、DSH 插件、Lind Skills、文档及仿真样例中由 Team Zaobi 有权授权的自有内容采用 MITNC-1.0。未被排除的主体在遵守许可条件的前提下，可以免费使用、修改、分发、再许可和销售。请保留版权声明、完整许可及排除条款。第 2 节列明 Anthropic 及其他适用的排除对象和独立用户规则。具体范围以[许可原文](LICENSE)为准。

这个自定义许可带有排除条款。第三方组件继续采用[各自的许可](docs/third-party.md)。[公开预览 1](https://github.com/TeamZaobi/muniu/releases/tag/v0.2.0-preview.1) 保留[该版试用许可](https://github.com/TeamZaobi/muniu/blob/v0.2.0-preview.1/LICENSE)。GitHub 自动生成的 Source code 归档只包含公开仓库文件，安装请用上方对应的包。

Muniu is an independent clinical research workspace. Preview 2 includes a macOS app, a DSH Web plugin and 12 Lind skills. Team Zaobi's own materials in this release are licensed under [MITNC-1.0](LICENSE), subject to its exclusions. Third-party licenses remain in effect.
