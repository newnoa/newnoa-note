<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/noanote-dark.svg">
    <img src="images/noanote-light.svg" width="310" alt="NoaNote">
  </picture>
</p>

<h1 align="center">诺雅笔记 · NoaNote</h1>
<p align="center">从第一组观测数据到论文草稿，保留每一步推导与修改。</p>
<p align="center"><a href="LICENSE">MIT License</a> · <a href="#界面预览">界面预览</a> · <a href="https://github.com/newnoa/newnoa-note/releases">Releases</a> · <a href="https://github.com/newnoa/newnoa-note/issues">反馈</a></p>

## 项目介绍

诺雅笔记（NoaNote）是一款面向科研与日常写作的开源电子实验记录本。项目希望把原始读数、结构式、公式、代码和结论保存在同一份可追溯的记录里，让研究组共享的笔记也能成为大模型的外部知识库。

**即将推出。** 项目处于设计与交互验证阶段。本仓库目前提供产品介绍、界面预览和 MIT 许可。正式客户端与自托管服务的发布进度见 [Releases](https://github.com/newnoa/newnoa-note/releases)。

## 界面预览

![物理实验本中的单摆观测记录、周期曲线和版本历史](images/workbench.png)

以单摆实验为例，第一版写下研究问题，第二版补充测量方法，第三版加入四组观测值。如果想找回第二版的内容，恢复时会生成第四版，第三版的观测值仍可查阅。

## 适合哪些场景

| 方向 | 可以怎样组织一份记录 |
| --- | --- |
| 物理 | 把测量条件、原始读数、单位、曲线和误差说明放在一起。 |
| 化学 | 在实验记录中编辑结构式，标注取代位置，对照分子式与原始资料。 |
| 生物 | 保存 DNA、RNA 和蛋白质序列文本，记录来源和修订说明。 |
| 数学 | 用 LaTeX 排版积分、求和与矩阵，保留推导过程。 |
| 日常与写作 | 整理 TXT、Markdown、代码笔记与论文草稿。 |

## 笔记也是大模型的外部知识库

研究组里，一人分享单摆观测表，另一人分享计时说明。两份笔记可以一起建立 **LLM Wiki**，让模型查到“0.55 米对应 1.49 秒”，并指出数据和测量说明分别来自谁的哪个版本。

![个人实验本与组员分享汇入 LLM Wiki，外部应用和 Agent 通过 API 和 MCP 调用](images/wiki-flow.svg)

- **自己的模型查资料**。外部应用通过 API 取回获准的原文片段和出处，交给自己的大模型使用。
- **直接调用问答服务**。选择 MaaS 或自己部署的模型，包括微调模型，由知识服务返回带来源的答案。其他 Agent 也可以通过 MCP 调用。
- **组员相互分享**。每份获准共享的记录都能成为知识来源。作者撤回后，后续检索和问答排除相应资料。

## 产品规划

1. **MIT 开源**。完整的 NoaNote 产品代码和自托管能力采用 MIT 协议。
2. **私有化部署**。存储位置可选自己的硬盘、工作站、NAS 或服务器，规划支持 Docker、直连、代理、Tailscale 和 FRP。
3. **MaaS 模型辅助**。复用 NEWNOA 账户，根据笔记内容选择模型，整理、补充与检查记录。支持本人部署的私人模型。
4. **科研 Agent**。把查找资料、读取记录、检查和提议串成可审阅的多步任务，让采纳的修改进入版本历史。
5. **面向外部 Agent 的 MCP 与 Skill**。按笔记授权访问，外部 Agent 可以检索、读取版本和提交建议。
6. **免费扩展商店**。集中发现与管理 Skill、MCP 扩展，安装前查看所需权限，随时停用。
7. **每份笔记可追溯、可回滚**。每次保存有差异的内容都会产生快照。恢复旧版也会生成新版本。
8. **LLM Wiki**。笔记可组成大模型的外部知识库并发布成服务，支持应用检索和带引用的问答。
9. **群组共享**。组员可以相互分享笔记，把获准使用的资料纳入同一个研究知识库。

## 模型和费用

研究组可以选择接入 [NEWNOA MaaS](https://github.com/newnoa/newnoa-maas) 或自部署模型。Skill 和 MCP 扩展商店免费，调用 MaaS 模型时按平台规则计费。界面预览使用模拟数据。

## 参与项目

欢迎在 [Issues](https://github.com/newnoa/newnoa-note/issues) 分享希望支持的学科记录格式、导入导出需求或使用体验。提交示例时请使用可公开的模拟数据。

## 许可证

由新诺雅科技（上海）有限责任公司维护。项目采用 [MIT License](LICENSE)。
