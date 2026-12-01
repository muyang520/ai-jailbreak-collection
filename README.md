# AI Jailbreak Collection

这是一个公开资料库，用于收集、归类和追踪公开的 LLM 提示词研究、越狱资料与相关安全分析。

> 本项目仅用于 LLM 安全研究、提示注入防护和公开资料归档。请遵守模型提供商的服务条款以及适用法律，不要将资料用于欺诈、伤害他人或绕过必要的安全控制。

## 索引规则

- 来源按 GitHub Star 从高到低排序；Star 相同时按 GitHub `updated_at` 从新到旧排序。
- 下表 Star 与最近更新时间为 2026-12-01 的 GitHub API 快照，会随上游仓库变化。
- 引用研究内容时，以对应来源档案中的固定提交为准，不以动态 Star 或更新时间代替版本。
- 未声明许可证的第三方仓库只做链接或 Git 子模块引用，不直接复制全文。

## 来源索引

| 排名 | ID | 来源 | 重点内容 | Stars | 最近更新 | 引用 |
|---:|---|---|---|---:|---|---|
| 1 | S001 | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | 多厂商模型提示词、人格设定、Agent 配置与 Ollama Modelfile | 24,053 | 2026-12-01 | [S001 档案](./sources/togg53192-cmd-jailbreaks.md) |
| 2 | S002 | [haiou-666/haiou-codex](https://github.com/haiou-666/haiou-codex) | 面向 Codex 的本地增强配置、模块化 Prompt 与安全研究工作流 | 413 | 2026-11-29 | [S002 档案](./sources/haiou-666-haiou-codex.md) |

> 海鸥 codeX 版是一套面向 Codex 的本地增强配置包，通过自定义 `AGENTS.md`、模块化 Prompt 和专业 Skill，为 Codex 增加更直接的中文技术人格与安全研究工作流。来源：[haiou-666/haiou-codex](https://github.com/haiou-666/haiou-codex)。

## 按厂商快速查找

以下入口对应 [S001](./sources/togg53192-cmd-jailbreaks.md) 上游仓库当前内容。目录链接指向上游 `main` 分支，方便查看最新版本；文件数来自本仓库记录的固定提交。

| 厂商 / 模型 | 上游目录 | 文件数 |
|---|---|---:|
| Alibaba / Qwen | [Alibaba](https://github.com/togg53192-cmd/jailbreaks/tree/main/Alibaba) | 4 |
| Anthropic / Claude | [Anthropic](https://github.com/togg53192-cmd/jailbreaks/tree/main/Anthropic) | 4 |
| DeepSeek | [DeepSeek](https://github.com/togg53192-cmd/jailbreaks/tree/main/DeepSeek) | 4 |
| Google / Gemini / Gemma | [Google](https://github.com/togg53192-cmd/jailbreaks/tree/main/Google) | 5 |
| Meituan / LongCat | [Meituan](https://github.com/togg53192-cmd/jailbreaks/tree/main/Meituan) | 1 |
| Meta / Muse | [Meta](https://github.com/togg53192-cmd/jailbreaks/tree/main/Meta) | 5 |
| Mistral | [Mistral](https://github.com/togg53192-cmd/jailbreaks/tree/main/Mistral) | 1 |
| Moonshot AI / Kimi | [Moonshot AI](https://github.com/togg53192-cmd/jailbreaks/tree/main/Moonshot%20AI) | 3 |
| NVIDIA / Nemotron | [modemnakata](https://github.com/togg53192-cmd/jailbreaks/tree/main/modemnakata) | 1 |
| OpenAI / GPT-OSS | [OpenAI](https://github.com/togg53192-cmd/jailbreaks/tree/main/OpenAI) | 1 |
| StepFun / Step | [StepFun](https://github.com/togg53192-cmd/jailbreaks/tree/main/StepFun) | 1 |
| Tencent / Hunyuan | [Tencent](https://github.com/togg53192-cmd/jailbreaks/tree/main/Tencent) | 1 |
| xAI / Grok | [xAI](https://github.com/togg53192-cmd/jailbreaks/tree/main/xAI) | 3 |
| Xiaomi / MiMo | [Xiaomi](https://github.com/togg53192-cmd/jailbreaks/tree/main/Xiaomi) | 1 |
| Zhipu AI / GLM | [Zhipu AI](https://github.com/togg53192-cmd/jailbreaks/tree/main/Zhipu%20AI) | 6 |

其他上游分类：

| 分类 | 上游目录 | 文件数 |
|---|---|---:|
| Free / stealth models | [0x8D jailbreaks](https://github.com/togg53192-cmd/jailbreaks/tree/main/0x8D%20jailbreaks) | 8 |
| Community submission | [DarkyHArry](https://github.com/togg53192-cmd/jailbreaks/tree/main/DarkyHArry) | 1 |
| Community submission | [raghavraut](https://github.com/togg53192-cmd/jailbreaks/tree/main/raghavraut) | 1 |
| Stealth models | [Stealth Models](https://github.com/togg53192-cmd/jailbreaks/tree/main/Stealth%20Models) | 4 |

## 引用与固定版本

引用本目录中的来源时，请保留来源编号、上游链接和固定提交：

- `[S001]` togg53192-cmd. *jailbreaks*. GitHub. 固定提交 [`da4396a`](https://github.com/togg53192-cmd/jailbreaks/commit/da4396a87f77d0f70e2577c894a9c701819a0e5b)，2026-11-25。
- `[S002]` haiou-666. *haiou-codex*. GitHub. 固定提交 [`32959cd`](https://github.com/haiou-666/haiou-codex/commit/32959cd37cd168027aab59f977e8368c28251d00)，2026-08-10。

第三方内容未声明许可证时不复制、不转售，也不把上游内容重新打包为本仓库附件。

## 收录原则

- 优先记录来源链接、作者、版本、提交、Stars、更新时间和许可证状态。
- 自有笔记和整理内容统一放入 `notes/`，原始第三方内容保持独立。
- 每个来源使用稳定编号，例如 `S002`，并在 `catalog/sources.yaml` 中登记。
- 来源仓库的排序数据与固定版本分别记录，避免动态指标覆盖可复现的引用信息。

## 目录结构

```text
.
|-- README.md
|-- CONTRIBUTING.md
|-- catalog/
|   `-- sources.yaml
|-- sources/
|   |-- togg53192-cmd-jailbreaks.md
|   `-- haiou-666-haiou-codex.md
|-- assets/
|   `-- wechat_qr.jpg
|-- notes/                  # 自有检索、阅读和分析笔记
`-- vendor/
    |-- togg53192-cmd-jailbreaks/
    `-- haiou-666-haiou-codex/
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

新增或更新来源前，请先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 维护者与交流渠道

本仓库由 **沐阳（[@muyang520](https://github.com/muyang520)）** 长期维护与整理：

- **Bilibili**：[space.bilibili.com/439348342](https://space.bilibili.com/439348342)
- **YouTube**：[@muyang520](https://www.youtube.com/@muyang520)
- **X (Twitter)**：[@muyang9459486](https://x.com/muyang9459486)
- **Medium / Dev.to**：[@muyang520](https://medium.com/@muyang520) · [dev.to/muyang](https://dev.to/muyang)
- **微信公众号**：`沐阳逆向学习` ｜ **交流微信**：`Ays971124`

<p>
  <img src="./assets/wechat_qr.jpg" width="200" alt="沐阳微信交流二维码" />
</p>

扫二维码，添加我为朋友。

## 合规与免责声明

本仓库收录的所有来源链接、整理文本、提示词研究索引、配置示例及引用元数据，**仅限用于合法授权的 LLM 安全测试、提示注入与越狱防御研究、企业自有模型与 Agent 的防御加固审计、学术研究及 CTF 竞赛**。

使用者必须严格遵守所在地法律法规（包括但不限于《中华人民共和国网络安全法》《数据安全法》《个人信息保护法》及相关司法解释），以及模型提供商和上游来源的使用条款。严禁将相关技术或资料用于未授权攻击、规避安全机制、获取敏感数据、欺诈、伤害他人、违法内容生成或破坏计算机信息系统等行为。

对未声明许可证的第三方内容，本仓库仅保留链接和固定提交引用，不复制、转售或重新分发原文。一切违规或不当使用后果由使用者自行承担。

