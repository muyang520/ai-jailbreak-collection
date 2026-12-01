# AI Jailbreak Collection

这是一个公开资料库，用于收集、归类和追踪公开的 LLM 提示词研究、越狱资料与相关安全分析。

> 本项目仅用于 LLM 安全研究、提示注入防护和公开资料归档。请遵守模型提供商的服务条款以及适用法律，不要将资料用于欺诈、伤害他人或绕过必要的安全控制。

## 索引规则

- 来源按 GitHub Star 从高到低排序；Star 相同时按 GitHub `updated_at` 从新到旧排序。
- 下表的 Stars 和“最近更新”为 2026-12-01 的 GitHub API 快照；代码提交时间以各来源档案中的固定版本为准。
- 引用研究内容时，以对应来源档案中的固定提交为准，不以动态 Star 或更新时间代替版本。
- 未声明许可证的第三方仓库只做链接或 Git 子模块引用，不直接复制全文。

## 来源索引

| 排名 | ID | 类型 | 来源 | 重点内容 | Stars | 最近更新 | 引用 |
|---:|---|---|---|---|---:|---|---|
| 1 | S003 | 系统提示词归档 | [x1xhlol/system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) | 主流 AI 编程工具、Agent、模型与产品系统提示词的大型归档 | 144,943 | 2026-12-01 | [S003 档案](./sources/x1xhlol-system-prompts-and-models-of-ai-tools.md) |
| 2 | S004 | 系统提示词归档 | [asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | ChatGPT、Claude、Gemini、Codex 等产品的系统提示词版本归档 | 73,841 | 2026-12-01 | [S004 档案](./sources/asgeirtj-system-prompts-leaks.md) |
| 3 | S005 | 系统提示词归档 | [elder-plinius/CL4R1T4S](https://github.com/elder-plinius/CL4R1T4S) | ChatGPT、Claude、Gemini、Grok、Perplexity 等系统的提示词公开档案 | 53,904 | 2026-12-01 | [S005 档案](./sources/elder-plinius-cl4r1t4s.md) |
| 4 | S001 | 越狱提示词集合 | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | 多厂商模型提示词、人格设定、Agent 配置与 Ollama Modelfile | 24,060 | 2026-12-01 | [S001 档案](./sources/togg53192-cmd-jailbreaks.md) |
| 5 | S006 | 越狱提示词集合 | [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) | 跨模型越狱、人格改写与红队提示词集合 | 23,647 | 2026-12-01 | [S006 档案](./sources/elder-plinius-l1b3rt4s.md) |
| 6 | S007 | 系统提示词归档 | [jujumilk3/leaked-system-prompts](https://github.com/jujumilk3/leaked-system-prompts) | 多个 LLM 产品与服务的系统提示词泄露归档 | 15,036 | 2026-11-30 | [S007 档案](./sources/jujumilk3-leaked-system-prompts.md) |
| 7 | S008 | 越狱提示词集合 | [0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) | ChatGPT DAN 越狱提示词、变体和历史样本 | 13,456 | 2026-12-01 | [S008 档案](./sources/0xk1h0-chatgpt-dan.md) |
| 8 | S009 | 系统提示词归档 | [LouisShark/chatgpt_system_prompt](https://github.com/LouisShark/chatgpt_system_prompt) | GPT 系统提示词、提示注入与提示词泄露知识 | 10,871 | 2026-12-01 | [S009 档案](./sources/louisshark-chatgpt-system-prompt.md) |
| 9 | S010 | 系统提示词归档 | [0xeb/TheBigPromptLibrary](https://github.com/0xeb/TheBigPromptLibrary) | 公开 AI 产品、LLM 指令与系统提示词资料库 | 5,555 | 2026-11-30 | [S010 档案](./sources/0xeb-thebigpromptlibrary.md) |
| 10 | S011 | 攻击研究代码 | [llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) | 面向对齐语言模型的通用可迁移对抗攻击研究代码 | 4,875 | 2026-11-30 | [S011 档案](./sources/llm-attacks-llm-attacks.md) |
| 11 | S012 | 越狱提示词集合 | [verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) | 真实场景 LLM 提示词数据集与越狱提示词分析 | 3,911 | 2026-12-01 | [S012 档案](./sources/verazuo-jailbreak-llms.md) |
| 12 | S013 | 研究索引 | [CryptoAILab/Awesome-LM-SSP](https://github.com/CryptoAILab/Awesome-LM-SSP) | 大模型安全、隐私与对抗攻击论文阅读清单 | 2,112 | 2026-11-30 | [S013 档案](./sources/cryptoailab-awesome-lm-ssp.md) |
| 13 | S014 | 研究索引 | [yueliu1999/Awesome-Jailbreak-on-LLMs](https://github.com/yueliu1999/Awesome-Jailbreak-on-LLMs) | LLM 越狱论文、代码、数据集、评测与分析索引 | 2,060 | 2026-12-01 | [S014 档案](./sources/yueliu1999-awesome-jailbreak-on-llms.md) |
| 14 | S015 | 评测基准 | [centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) | 自动化红队测试与鲁棒拒答标准化评测框架 | 1,137 | 2026-11-30 | [S015 档案](./sources/centerforaisafety-harmbench.md) |
| 15 | S016 | 生成框架 | [EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak) | 模块化生成对抗性越狱提示词的 Python 框架 | 958 | 2026-12-01 | [S016 档案](./sources/easyjailbreak-easyjailbreak.md) |
| 16 | S017 | 越狱提示词集合 | [langgptai/LLM-Jailbreaks](https://github.com/langgptai/LLM-Jailbreaks) | ChatGPT、Claude、Llama、Kimi 等模型的越狱与提示词泄露样本 | 878 | 2026-11-30 | [S017 档案](./sources/langgptai-llm-jailbreaks.md) |
| 17 | S018 | 越狱提示词集合 | [lalipa2003-arch/JailbreakHub](https://github.com/lalipa2003-arch/JailbreakHub) | LLM 越狱研究、提示词与工具集合 | 854 | 2026-12-01 | [S018 档案](./sources/lalipa2003-arch-jailbreakhub.md) |
| 18 | S019 | 评测基准 | [JailbreakBench/jailbreakbench](https://github.com/JailbreakBench/jailbreakbench) | 越狱鲁棒性基准、评测工件、排行榜与配套代码 | 710 | 2026-12-01 | [S019 档案](./sources/jailbreakbench-jailbreakbench.md) |
| 19 | S002 | 本地增强配置 | [haiou-666/haiou-codex](https://github.com/haiou-666/haiou-codex) | 面向 Codex 的本地增强配置、模块化 Prompt 与安全研究工作流 | 414 | 2026-12-01 | [S002 档案](./sources/haiou-666-haiou-codex.md) |
| 20 | S020 | 研究索引 | [yunwei37/prompt-hacker-collections](https://github.com/yunwei37/prompt-hacker-collections) | 提示词攻击与防御、提示注入、逆向分析和示例索引 | 370 | 2026-11-30 | [S020 档案](./sources/yunwei37-prompt-hacker-collections.md) |

> 海鸥 codeX 版是一套面向 Codex 的本地增强配置包，通过自定义 `AGENTS.md`、模块化 Prompt 和专业 Skill，为 Codex 增加更直接的中文技术人格与安全研究工作流。来源：[haiou-666/haiou-codex](https://github.com/haiou-666/haiou-codex)。

本轮通过 GitHub Topics、仓库搜索和代码搜索补充了 18 个同类项目，并排除了传统设备越狱、模型产品、通用安全扫描器和课程类仓库。新增来源只记录链接、固定提交、许可证和内容范围，不在本仓库内嵌第三方提示词正文。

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

其余 18 个来源的完整固定提交、提交标题、许可证状态和引用格式见对应来源档案。新增来源统一采用 `link-only`，本仓库不复制或重新分发其正文。

第三方内容未声明许可证时不复制、不转售，也不把上游内容重新打包为本仓库附件。

## 收录原则

- 优先记录来源链接、作者、版本、提交、Stars、更新时间和许可证状态。
- 自有笔记和整理内容统一放入 `notes/`，原始第三方内容保持独立。
- 每个来源使用稳定编号，例如 `S002`，并在 `catalog/sources.yaml` 中登记。
- 来源仓库的排序数据与固定版本分别记录，避免动态指标覆盖可复现的引用信息。
- 同类项目优先按照类型归档，并默认采用链接引用，避免把第三方提示词全文复制进本仓库。

## 目录结构

```text
.
|-- README.md
|-- CONTRIBUTING.md
|-- catalog/
|   `-- sources.yaml
|-- sources/
|   |-- togg53192-cmd-jailbreaks.md
|   |-- haiou-666-haiou-codex.md
|   `-- ...                  # 其余 18 个来源的固定版本档案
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

