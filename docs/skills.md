# 用 Lind 核对一张表

适合已有支持 SKILL.md 的 Agent 的用户。下载[本版发布页](https://github.com/TeamZaobi/muniu/releases/tag/v0.2.0-preview.2)中的 Skills ZIP 并解压。可单装一项，也可以把 12 个目录一起装入宿主的 Skills 目录。保留各项名称和同级关系，无需安装木牛 App。

以支持项目 Skills 的 Codex 为例，在一个新的练习项目中建立 `.agents/skills/`，把 `lind`、`lind-numbers` 等目录放到该目录内。确认路径形如 `.agents/skills/lind-numbers/SKILL.md`，避免多套一层。若已存在同名技能，请先在独立练习目录试用。重开该项目，确认宿主识别成功。

**第一条练习**

> $lind-numbers 请核对一张虚构随访表。甲组纳入 50 条记录，完成 20 条，表上写 35%。乙组纳入 50 条，完成 25 条，表上写 50%。请标出需要修订的单元格，并列出还不能下的结论。

甲组应为 40%。向 Agent 追问“如果两组失访规则不同，还能直接比较吗？” 需要多个专项共同复核时，可改用 `$lind`。

**本机脚本核算**

可选的核算脚本需要 Python 3.11 或更新版本。解压后进入包含各个 Skill 文件夹的目录，用以下命令试算。

```sh
python3 lind-numbers/scripts/compare_counts.py ratio 20 50 35
cd lind
python3 scripts/consult.py --markdown < examples/case.json
```

总入口会诊、问题界定、选题证据、研究设计、数据核查、分析计划、数字复核、证据综合、文稿核对、引用核对、伦理边界和模拟审阅，共 12 项。方法正文及本机示例可独立阅读。使用 Agent 时，内容处理和费用遵照宿主配置。请勿向外部模型发送病历、身份信息、密钥或未经授权的材料。

## 许可

Copyright (c) 2026 Team Zaobi。公开预览 2 中有权授权的自有部分采用 [MITNC-1.0（No Claude）](https://github.com/TeamZaobi/muniu/blob/v0.2.0-preview.2/LICENSE)，第三方组件保留原许可。分发副本或实质性部分时，请随附完整许可并遵守第 2 节的排除及传递条款。

本次随附 Lind 0.2.1 的预览 2 分发包。单独安装或转交某一项 Skill 时，请保留该目录中的 LICENSE 文件。
