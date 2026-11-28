# 核心工具条目（中文说明）

> 原文章节：上游 README「Tools and Code」下的核心工具小节。工具名、链接保留上游原文；说明文字译为中文，星数为上游条目标注。
> 未译的工具小节（Vibe Coding 编程助手、其他仓库）见[上游原文](https://github.com/promptslab/Awesome-Prompt-Engineering#tools-and-code)。
> 说明：本仓未逐个安装或实测这些工具；功能、星数与可达性以上游条目和官方页面为准。

## 提示词管理与测试（Prompt Management and Testing）

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **Promptfoo** | 开源 CLI，用于测试、评估和红队测试 LLM 提示；YAML 配置、可接 CI/CD、支持对抗测试。约 9K+ ⭐ | [GitHub](https://github.com/promptfoo/promptfoo) |
| **Promptify** | 面向 GPT、PaLM 等生成式模型，便捷生成各类 NLP 任务提示词。 | [GitHub](https://github.com/promptslab/Promptify) |
| **Agenta** | 开源 LLM 开发平台，覆盖提示管理、评估、人工反馈与部署。 | [GitHub](https://github.com/Agenta-AI/agenta) |
| **PromptLayer** | 对每条提示和智能体做版本管理、测试与监控，支持评估、追踪和回归集。 | [Website](https://promptlayer.com/) |
| **Helicone** | 生产环境提示监控与优化平台。 | [Website](https://helicone.ai/) |
| **LangGPT** | 结构化与元提示设计框架。10K+ ⭐ | [GitHub](https://github.com/langgpt/LangGPT) |
| **ChainForge** | 可视化工具，免代码构建、测试、对比 LLM 提示回复。 | [GitHub](https://github.com/ianarawjo/ChainForge) |
| **LMQL** | 面向 LLM 的查询语言，把复杂提示逻辑写成可编程代码。 | [GitHub](https://github.com/eth-sri/lmql) |
| **Promptotype** | 结构化 LLM 提示的开发、测试与管理平台。 | [Website](https://www.promptotype.io) |
| **PromptPanda** | AI 驱动的提示管理系统，理顺提示工作流。 | [Website](https://promptpanda.io) |
| **Promptimize AI** | 浏览器扩展，为任意 AI 模型自动优化用户提示。 | [Website](https://promptimize.ai) |
| **PROMPTMETHEUS** | 网页版「提示工程 IDE」，可迭代创建并运行提示。 | [Website](https://promptmetheus.com) |
| **Better Prompt** | 提示上线生产前的测试套件。 | [GitHub](https://github.com/krrishdholakia/betterprompt) |
| **OpenPrompt** | 面向提示学习研究的开源框架。 | [GitHub](https://github.com/thunlp/OpenPrompt) |
| **Prompt Source** | 自然语言提示的创建、共享与使用工具集。 | [GitHub](https://github.com/bigscience-workshop/promptsource) |
| **Prompt Engine** | 微软出品的 NPM 工具库，用于创建和维护 LLM 提示。 | [GitHub](https://github.com/microsoft/prompt-engine) |
| **PromptInject** | 定量分析 LLM 对对抗提示攻击鲁棒性的框架。 | [GitHub](https://github.com/agencyenterprise/PromptInject) |
| **LynxPrompt** | 可自托管的 AI IDE 配置管理平台（.cursorrules、CLAUDE.md、copilot-instructions.md）；带 Web UI、REST API、CLI 和 30+ 编程助手的蓝图市场。 | [GitHub](https://github.com/GeiserX/LynxPrompt) |
| **flompt** | 可视化提示构建器，把提示拆成角色、上下文、约束、示例等 12 个语义块并编译为优化后的 XML；提供 ChatGPT/Claude/Gemini 浏览器扩展和 Claude Code 的 MCP server；免费开源。 | [Website](https://flompt.dev) |

## LLM 评估工具（LLM Evaluation Tools）

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **DeepEval** | 开源评估框架，覆盖 RAG、智能体、对话，可接 CI/CD。约 7K+ ⭐ | [GitHub](https://github.com/confident-ai/deepeval) |
| **Ragas** | RAG 评估，带知识图谱式测试集生成和 30+ 指标。约 8K+ ⭐ | [GitHub](https://github.com/explodinggradients/ragas) |
| **LangSmith** | LangChain 官方平台，用于调试、测试、评估和监控 LLM 应用。 | [Website](https://smith.langchain.com/) |
| **Langfuse** | 开源 LLM 可观测平台，带追踪、提示管理和人工标注。约 7K+ ⭐ | [GitHub](https://github.com/langfuse/langfuse) |
| **Braintrust** | 端到端 AI 评估平台，SOC2 Type II 认证。 | [Website](https://www.braintrust.dev/) |
| **Arize AI / Phoenix** | 实时 LLM 监控，带漂移检测和追踪。 | [GitHub](https://github.com/Arize-ai/phoenix) |
| **TruLens** | 评估和解释 LLM 应用，追踪幻觉、相关性、 groundedness。 | [GitHub](https://github.com/truera/trulens) |
| **InspectAI** | 面向智能体基准评测的专用工具（英国 AISI）。 | [GitHub](https://github.com/UKGovernmentBEIS/inspect_ai) |
| **Opik** | 覆盖开发到生产全生命周期的 LLM 评估、测试与发布平台。 | [GitHub](https://github.com/comet-ml/opik) |
| **EvalView** | CLI 工具，用 YAML 测试用例测试多步 AI 智能体，支持回归检测和生产监控。 | [GitHub](https://github.com/hidai25/eval-view) |

## 智能体框架（Agent Frameworks）

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **LangChain / LangGraph** | 使用最广的 LLM 应用框架；LangGraph 增加基于图的多步智能体工作流。约 100K+ / 10K+ ⭐ | [GitHub](https://github.com/langchain-ai/langchain) · [LangGraph](https://github.com/langchain-ai/langgraph) |
| **CrewAI** | 角色扮演式 AI 智能体编排，700+ 集成。约 44K+ ⭐ | [GitHub](https://github.com/crewAIInc/crewAI) |
| **AutoGen (AG2)** | 微软多智能体对话框架。约 40K+ ⭐ | [GitHub](https://github.com/microsoft/autogen) |
| **DSPy** | 斯坦福框架，用编程方式做 LLM 开发，自动优化提示/权重。约 22K+ ⭐ | [GitHub](https://github.com/stanfordnlp/dspy) |
| **OpenAI Agents SDK** | 官方智能体框架，带函数调用、护栏和交接。约 10K+ ⭐ | [GitHub](https://github.com/openai/openai-agents-python) |
| **Semantic Kernel** | 微软 AI 框架，驱动 M365 Copilot；支持 C#、Python、Java。约 24K+ ⭐ | [GitHub](https://github.com/microsoft/semantic-kernel) |
| **LlamaIndex** | 面向 RAG 与智能体能力的数据框架。约 40K+ ⭐ | [GitHub](https://github.com/run-llama/llama_index) |
| **Haystack** | 开源 NLP 框架，管道式架构，用于 RAG 和智能体。约 20K+ ⭐ | [GitHub](https://github.com/deepset-ai/haystack) |
| **Agno (formerly Phidata)** | Python 智能体框架，实例化达微秒级。约 20K+ ⭐ | [GitHub](https://github.com/agno-agi/agno) |
| **Smolagents** | Hugging Face 极简、以代码为中心的智能体框架（约 1000 行代码）。约 15K+ ⭐ | [GitHub](https://github.com/huggingface/smolagents) |
| **Pydantic AI** | 类型安全的智能体框架，用 Pydantic 做结构化校验。约 8K+ ⭐ | [GitHub](https://github.com/pydantic/pydantic-ai) |
| **Mastra** | TypeScript AI 智能体框架，带助手、RAG 和可观测性。约 20K+ ⭐ | [GitHub](https://github.com/mastra-ai/mastra) |
| **Google ADK** | 与 Gemini、谷歌云深度集成的智能体开发套件。 | [GitHub](https://github.com/google/adk-python) |
| **Strands Agents (AWS)** | 模型无关框架，深度对接 AWS。 | [GitHub](https://github.com/strands-agents/sdk-python) |
| **Langflow** | 节点式可视化智能体构建器，支持拖拽。约 50K+ ⭐ | [GitHub](https://github.com/langflow-ai/langflow) |
| **n8n** | 带 AI 智能体能力的工作流自动化，400+ 集成。约 60K+ ⭐ | [GitHub](https://github.com/n8n-io/n8n) |
| **Dify** | 一体化智能体工作流后端，带工具调用智能体和 RAG。 | [GitHub](https://github.com/langgenius/dify) |
| **PraisonAI** | 多智能体框架，支持 100+ LLM、MCP 集成和内置记忆。 | [GitHub](https://github.com/MervinPraison/PraisonAI) |
| **Neurolink** | 多提供商 AI 智能体框架，统一 12+ 提供商并做工作流编排。 | [GitHub](https://github.com/juspay/neurolink) |
| **Composio** | 零配置给 AI 智能体接入 100+ 工具。 | [GitHub](https://github.com/composiohq/composio) |

## 提示词优化工具（Prompt Optimization Tools）

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **DSPy** | 多种优化器（MIPROv2、BootstrapFewShot、COPRO）做自动提示调优。约 22K+ ⭐ | [GitHub](https://github.com/stanfordnlp/dspy) |
| **TextGrad** | 用文本做自动「微分」（斯坦福）。约 2K+ ⭐ | [GitHub](https://github.com/zou-group/textgrad) |
| **OPRO** | 谷歌 DeepMind 的提示驱动优化方法。 | [GitHub](https://github.com/google-deepmind/opro) |

## 红队与提示安全（Red Teaming and Prompt Security）

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **Garak (NVIDIA)** | LLM 漏洞扫描器，查幻觉、注入和越狱，被称为「LLM 界的 nmap」。约 3K+ ⭐ | [GitHub](https://github.com/NVIDIA/garak) |
| **PyRIT (Microsoft)** | Python 风险识别工具，用于自动化红队。约 3K+ ⭐ | [GitHub](https://github.com/Azure/PyRIT) |
| **DeepTeam** | 40+ 漏洞、10+ 攻击方法，支持 OWASP Top 10。 | [GitHub](https://github.com/confident-ai/deepteam) |
| **LLM Guard** | LLM 输入输出校验安全工具包。约 2K+ ⭐ | [GitHub](https://github.com/protectai/llm-guard) |
| **NeMo Guardrails (NVIDIA)** | 面向对话系统的可编程护栏。约 5K+ ⭐ | [GitHub](https://github.com/NVIDIA/NeMo-Guardrails) |
| **Guardrails AI** | 用严格输出格式（JSON schema）保障系统可靠性。 | [Website](https://www.guardrailsai.com) |
| **Lakera** | 实时提示注入检测的 AI 安全平台。 | [Website](https://lakera.ai/) |
| **Purple Llama (Meta)** | 开源 LLM 安全评测，含 CyberSecEval。 | [GitHub](https://github.com/meta-llama/PurpleLlama) |
| **GPTFuzz** | 自动生成越狱模板，成功率 >90%。 | [GitHub](https://github.com/sherdencooper/GPTFuzz) |
| **Rebuff** | 开源提示注入检测与防护工具。 | [GitHub](https://github.com/protectai/rebuff) |
| **AgentSeal** | 开源扫描器，跑 150 个攻击探针检测智能体的注入和信息抽取漏洞。 | [GitHub](https://github.com/agentseal/agentseal) |

## MCP（模型上下文协议）

MCP 是 Anthropic 提出的开放标准（2024 年 11 月发布，2025 年 12 月捐赠给 Linux 基金会），用标准化接口把 AI 助手接到外部数据源和工具。SDK 月下载量 9700 万+，已被 GitHub、谷歌及多数主流 AI 厂商采用。

| 工具 | 中文说明 | 链接 |
|:-----|:-----------|:----:|
| **MCP Specification** | 核心协议规范与 SDK。约 15K+ ⭐ | [GitHub](https://github.com/modelcontextprotocol/modelcontextprotocol) |
| **MCP Reference Servers** | 官方参考实现：fetch、文件系统、GitHub、Slack、Postgres。 | [GitHub](https://github.com/modelcontextprotocol/servers) |
| **FastMCP (Python)** | 高层 Python 风格 MCP 服务构建框架。约 5K+ ⭐ | [GitHub](https://github.com/jlowin/fastmcp) |
| **GitHub MCP Server** | GitHub 官方 MCP server，对接仓库、issue、PR 和 Actions。约 15K+ ⭐ | [GitHub](https://github.com/github/github-mcp-server) |
| **Awesome MCP Servers** | 社区整理的 10000+ MCP 服务器清单。约 30K+ ⭐ | [GitHub](https://github.com/punkpeye/awesome-mcp-servers) |
| **Context7** | 提供版本对应文档的 MCP server，减少代码幻觉。 | [GitHub](https://github.com/upstash/context7) |
| **GitMCP** | 改个域名就能为任意 GitHub 仓库生成远程 MCP 服务。 | [Website](https://gitmcp.io/) |
| **MCP Inspector** | MCP 服务开发的可视化测试工具。 | [GitHub](https://github.com/modelcontextprotocol/inspector) |
