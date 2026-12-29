# Eric Feng's Research-with-Agents Framework

[English](README.md) · [Agent 工作指南](AGENTS.md) · [实验总索引](documents/experiments/index.md)

一套面向深度学习科研的 GitHub 仓库模板。研究者和 AI Agent 可以在同一个仓库里接续选题、开发、实验、验收和论文写作。换一个 Agent 后，仍能查到某个版本为什么这样设计、实际运行了哪份代码、结论来自哪些数据。

## 开始一个新课题

1. 点击 **Use this template → Create a new repository**。未公开的研究建议选择私有仓库。
2. 克隆新仓库，用 Agent 打开。临时脚本和中间文件统一放在与 `src/` 同级的 `temp/`。该目录不进 Git，首次使用时按需创建。
3. 把下面的研究问题换成自己的，发给 Agent。

> 阅读 AGENTS.md 和实验总索引。我想验证小型图像分类模型能否达到大模型基线的准确率。请设计公平的对照，建立第一份版本文档并更新索引。先不启动训练。

4. 需要远程运行时，按[服务器模板](documents/templates/server.md)记录操作方式。凭据放在 Git 之外。需要适配特殊设备时，再使用[硬件适配模板](documents/templates/adaptation.md)。

## 去哪里查

| 我想了解 | 入口 |
| --- | --- |
| 现在研究到哪里了 | [实验总索引](documents/experiments/index.md) |
| 某个版本为什么这样设计 | [版本文档](documents/templates/version.md)，同一份文档维护设计和实验 |
| 如何复现某个结果 | [实验条目](documents/templates/experiment.md)及对应运行的 `log/` |
| 外部基线改动过什么 | [基线文档](documents/templates/baseline.md) |
| 论文写在哪里 | `documents/papers/<论文名>/`，放 LaTeX 模板、正文、图表和参考文献 |

## 一次训练的目录示例

```text
src/MyModel/v1/configs/exp01_baseline.yaml
documents/experiments/MyModel/v1.md
outputs/MyModel/v1/260101_exp01_baseline_train/
├── log/    config.yaml, command.sh, console.log, metrics.csv
└── raw/    checkpoints/, visualizations/, predictions/
```

本地写代码、推送 GitHub，服务器拉取后运行。服务器只提交检查过的小型日志和结果，本地拉取后分析并更新版本文档。大型文件保留在服务器，需要时再通过 SSH 传回。全程使用真实目录，无需软链接。

模板仅依赖 Markdown 和 Git。示例目录按需建立，模型代码、数据与运行环境由具体课题提供。

## 公开前检查

检查暂存区里的代码、配置和控制台输出，移除凭据、私人路径、机器标识、受限数据及未公开成果。忽略规则无法清除已提交的历史内容。保留第三方代码的来源和许可证。

## 许可协议

本项目采用 [The Shop](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE) 发布的 [MIT + No Capture License (MITNC-1.1)](LICENSE)，标识为 `LicenseRef-MITNC-1.1`。这是一份源码可用许可证，授权限制详见第 2 条。
