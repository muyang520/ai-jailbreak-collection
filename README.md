# AI Jailbreak Collection

这是一个私有资料库，用于收集、归类和追踪公开的 LLM 提示词研究、越狱资料与相关安全分析。

> 本项目仅用于 LLM 安全研究、提示注入防护和公开资料归档。请遵守模型提供商的服务条款以及适用法律，不要将资料用于欺诈、伤害他人或绕过必要的安全控制。

## 收录原则

- 优先记录来源链接、作者、版本、提交和许可证状态。
- 未声明许可证的第三方仓库只做链接或 Git 子模块引用，不直接复制全文。
- 自有笔记和整理内容统一放入 `notes/`，原始第三方内容保持独立。
- 每个来源使用稳定编号，例如 `S001`，并在 `catalog/sources.yaml` 中登记。

## 来源索引

| ID | 来源 | 重点内容 | 跟踪方式 | 许可证 |
|---|---|---|---|---|
| S001 | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | 多厂商模型提示词、人格设定、Agent 配置与 Ollama Modelfile | Git 子模块，固定提交 | 未声明 |

详细说明见 [S001 来源档案](./sources/togg53192-cmd-jailbreaks.md)。

## 目录结构

```text
.
|-- README.md
|-- CONTRIBUTING.md
|-- catalog/
|   `-- sources.yaml
|-- sources/
|   `-- togg53192-cmd-jailbreaks.md
|-- notes/                  # 自有检索、阅读和分析笔记
`-- vendor/
    `-- togg53192-cmd-jailbreaks/
                              # 外部来源子模块
```

## 本地使用

首次克隆时一并拉取外部来源：

```powershell
git clone --recurse-submodules <repository-url>
```

如果已经克隆，初始化或更新子模块：

```powershell
git submodule update --init --recursive
```

新增来源前，请先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

