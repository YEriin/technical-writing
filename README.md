# technical-writing

供 Agent 编写、改写和审查技术文档的 Skill。重点改善作者语气、信息取舍、章节推进和整体阅读体验，使文档适合直接分享。

适用于技术预研、架构说明、实验复盘、工程实践和技术通知。独立审查会检查交作业感、知识框架堆叠、重复与阅读负担，并用原文证据提出具体修改动作。

## 使用

下载或克隆本仓库，保留 `SKILL.md`、`agents/` 和 `references/` 的相对位置，按目标 Agent 的 Skill 安装方式导入整个目录。

```sh
git clone https://github.com/YEriin/technical-writing.git
```

在支持 `$skill-name` 调用方式的环境中，可以这样使用：

```text
使用 $technical-writing，基于这些材料写一份供技术评审使用的方案说明。

使用 $technical-writing，审查这份报告的交作业感、信息取舍和整体阅读问题，先给评语。

使用 $technical-writing，按审查意见修改这份文档，并复核受影响的章节。
```

任务中提供目标读者、用途、来源材料和所需格式。只要求审查时，Skill 输出评语；要求编写或修改时，输出相应正文。事实核查范围按任务确定，表达审查不等同于外部事实已经验证。

## 内容

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill 入口、工作方式与基本约束 |
| [agents/openai.yaml](agents/openai.yaml) | 界面名称与简述 |
| [编写指南](references/technical-document-writing-guide.md) | 按读者问题组织内容、解释取舍和编辑正文 |
| [对抗式审查指南](references/technical-document-review-guide.md) | 连续阅读全文，定位整体问题，给出证据与修改方法 |
| [典型错误与修改示例](references/typical-writing-errors.md) | 六组反例与改写，包含跨章节对照和不应误判的正常写法 |

Skill 按任务读取相关参考文件，不要求额外安装运行依赖。包内业务情境为明确标注的教学示例，不包含真实项目资料或执行脚本。

修改指南后，应同步检查 Skill 入口、相关示例及相互引用。自然度需要通过具体成稿和读者反馈持续检验，不以固定句式、禁词数量或“真人感百分比”作为质量证明。
