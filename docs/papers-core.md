# 核心论文条目（中文说明）

> 原文章节：上游 README「Papers」下的核心技巧类小节。标题、链接、年份保留上游原文；说明文字译为中文。
> 未译的论文小节（应用、文生图、文生音乐/音频、2024 前基础论文）见[上游原文](https://github.com/promptslab/Awesome-Prompt-Engineering#papers)。
> 说明：本仓未逐篇复测论文结论，摘要以原上游条目为准。

## 综述（Major Surveys）

- [The Prompt Report: A Systematic Survey of Prompting Techniques](https://arxiv.org/abs/2406.06608) [2024] — 最全综述：基于 1500+ 篇论文整理出 58 种文本提示技巧和 40 种多模态提示技巧；OpenAI、微软、谷歌、斯坦福合作。
- [A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications](https://arxiv.org/abs/2402.07927) [2024] — 覆盖 44 种技巧，按应用领域归纳，并给出各任务的表现小结。
- [A Survey of Prompt Engineering Methods in LLMs for Different NLP Tasks](https://arxiv.org/abs/2407.12994) [2024] — 29 个 NLP 任务上的 39 种提示方法。
- [A Survey of Automatic Prompt Engineering: An Optimization Perspective](https://arxiv.org/abs/2502.11560) [2025] — 把自动提示工程形式化为离散/连续/混合优化问题。
- [Efficient Prompting Methods for Large Language Models: A Survey](https://arxiv.org/abs/2404.01077) [2024] — 面向效率的提示方法综述（压缩、优化、APE），目标是降低算力和延迟。
- [Navigate through Enigmatic Labyrinth: A Survey of Chain of Thought Reasoning](https://arxiv.org/abs/2309.15402) [2023, ACL 2024] — 思维链（CoT）系统综述。
- [Demystifying Chains, Trees, and Graphs of Thoughts](https://arxiv.org/abs/2401.14295) [2024] — 统一刻画多种多路径推理拓扑的框架。
- [Towards Goal-oriented Prompt Engineering for Large Language Models: A Survey](https://arxiv.org/abs/2401.14043) [2024] — 围绕明确任务目标设计提示词的综述。
- [Towards Reasoning Era: A Survey of Long Chain-of-Thought for Reasoning LLMs](https://arxiv.org/abs/2503.09567) [2025] — 区分 o1/R1 时代模型的长 CoT 与短 CoT。

## 提示词优化与自动提示（Prompt Optimization and Automatic Prompting）

- [OPRO: Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409) [2023, NeurIPS 2024] — 用元提示让 LLM 当优化器；优化出的提示在 BBH 上比人工设计最高好 50%。
- [DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714) [2023, ICLR 2024] — 用「编程」而非「写提示」的方式调用 LLM，自动优化提示。
- [MIPRO: Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695) [2024, EMNLP 2024] — 对多阶段 LM 程序做贝叶斯优化，准确率最高提升 13%。
- [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496) [2024] — 把复合 AI 系统当作计算图，用文本反馈当「梯度」；发表于 Nature。
- [EvoPrompt](https://arxiv.org/abs/2309.08532) [2023, ACL 2024] — 用进化算法自动优化离散提示词。
- [Meta Prompting for AI Systems](https://arxiv.org/abs/2311.11482) [2023, ICLR 2024 Workshop] — 用范畴论形式化与具体示例无关的结构化模板。
- [Prompt Engineering a Prompt Engineer (PE²)](https://arxiv.org/abs/2311.05661) [2024, ACL Findings] — 让 LLM 自我元提示，用分步模板迭代优化提示，显著提升推理表现。
- [Large Language Models Are Human-Level Prompt Engineers](https://arxiv.org/abs/2211.01910) [2022] — 通过 APE 自动生成提示词。
- [Hard Prompts Made Easy: Gradient-Based Discrete Optimization for Prompt Tuning](https://arxiv.org/abs/2302.03668) [2023] — 基于梯度的离散提示调优。
- [SPO: Self-Supervised Prompt Optimization](https://arxiv.org/abs/2502.06855) [2025] — 以先前方法 1%–6% 的成本达到有竞争力的表现。

## 提示词压缩（Prompt Compression）

- [LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression](https://arxiv.org/abs/2403.12968) [2024, ACL 2024] — 用 GPT-4 做数据蒸馏，比 LLMLingua 快 3–6 倍。
- [LongLLMLingua](https://arxiv.org/abs/2310.06839) [2023, ACL 2024] — 面向长上下文的问题感知压缩；token 减少 4 倍，性能反升 21.4%。
- [Prompt Compression for Large Language Models: A Survey](https://arxiv.org/abs/2410.12388) [2024] — 硬提示与软提示压缩方法综述。

## 推理进展（Reasoning Advances）

- [Scaling LLM Test-Time Compute Optimally](https://arxiv.org/abs/2408.03314) [2024] — 证明测试时算力分配得当，可超过大 14 倍的模型。
- [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948) [2025] — 纯 RL 训练、对标 o1 的推理模型；开源并提供蒸馏版本。
- [s1: Simple Test-Time Scaling](https://arxiv.org/abs/2501.19393) [2025] — 仅用 1000 条样本做 SFT，靠「预算强制」得到有竞争力的推理模型。
- [Reasoning Language Models: A Blueprint](https://arxiv.org/abs/2501.11223) [2025] — 组织推理 LM 方法的系统性框架。
- [Demystifying Long Chain-of-Thought Reasoning in LLMs](https://arxiv.org/abs/2502.03373) [2025] — 分析现代推理模型的长 CoT 行为。
- [Graph of Thoughts: Solving Elaborate Problems with LLMs](https://arxiv.org/abs/2308.09687) [2023, AAAI 2024] — 把思路建模为任意图；排序任务上比 ToT 质量提升 62%。
- [Tree of Thoughts: Deliberate Problem Solving with LLMs](https://arxiv.org/abs/2305.10601) [2023, NeurIPS 2023] — 在推理路径上做树搜索。
- [Everything of Thoughts](https://arxiv.org/abs/2311.04254) [2023] — 用 MCTS 整合 CoT、ToT 和外部求解器。
- [Skeleton-of-Thought](https://arxiv.org/abs/2307.15337) [2023] — 先生成答案骨架再并行解码，最高提速 2.69 倍。
- [Chain of Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) [2022] — CoT 奠基论文。
- [Self-Consistency Improves Chain of Thought Reasoning](https://arxiv.org/abs/2203.11171) [2022] — 聚合多条 CoT 输出以提升可靠性。
- [Large Language Models are Zero-Shot Reasoners](https://arxiv.org/abs/2205.11916) [2022] — 「Let's think step by step」作为零样本推理触发语。
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) [2022] — 推理与工具调用交替进行。

## 上下文学习（In-Context Learning）

- [Many-Shot In-Context Learning](https://arxiv.org/abs/2404.11018) [2024, NeurIPS 2024 Spotlight] — 把 ICL 扩到成百上千个示例有显著收益；提出强化与无监督 ICL。
- [Many-Shot In-Context Learning in Multimodal Foundation Models](https://arxiv.org/abs/2405.09798) [2024] — 多模态 ICL 扩到约 2000 个示例、14 个数据集。
- [Rethinking the Role of Demonstrations: What Makes In-Context Learning Work?](https://arxiv.org/abs/2202.12837) [2022] — 分析示范示例究竟靠什么起作用。
- [Fantastically Ordered Prompts and Where to Find Them](https://arxiv.org/abs/2104.08786) [2021] — 克服少样本提示对示例顺序的敏感。
- [Calibrate Before Use: Improving Few-Shot Performance of Language Models](https://arxiv.org/abs/2102.09690) [2021] — 少样本表现的校准方法。

## 智能体提示与多智能体系统（Agentic Prompting and Multi-Agent Systems）

- [Agentic Large Language Models: A Survey](https://arxiv.org/abs/2503.23037) [2025] — 按推理、行动、交互能力梳理智能体 LLM 的综述。
- [Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://arxiv.org/abs/2402.01680) [2024] — 覆盖角色设定、通信与成长机制。
- [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) [2025] — 综述 LLM 多智能体的辩论与协作策略。
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) [2023] — 微软多智能体对话框架奠基论文。
- [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-World APIs](https://arxiv.org/abs/2307.16789) [2023, ICLR 2024] — 训练 LLM 使用大规模真实 API 集合。
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) [2023, ICLR 2024] — 推动智能体编码进展的基准。
- [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688) [2023, ICLR 2024] — 跨 8 个环境的智能体评测基准。
- [PAL: Program-aided Language Models](https://arxiv.org/abs/2211.10435) [2023] — 把计算卸载给代码解释器。

## 多模态提示（Multimodal Prompting）

- [Visual Prompting in Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2409.15310) [2024] — MLLM 视觉提示方法首篇综述。
- [Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V](https://arxiv.org/abs/2310.11441) [2023] — 视觉标记显著提升视觉定位能力。
- [A Comprehensive Survey and Guide to Multimodal Large Language Models in Vision-Language Tasks](https://arxiv.org/abs/2411.06284) [2024] — 覆盖文本、图像、视频、音频 MLLM。
- [Multimodal Chain-of-Thought Reasoning in Language Models](https://arxiv.org/abs/2302.00923) [2023] — 多模态思维链推理。
- [From Prompt Engineering to Prompt Craft](https://arxiv.org/abs/2411.13422) [2024] — 从设计研究视角看扩散模型的提示「工艺」。

## 结构化输出与格式控制（Structured Output and Format Control）

- [Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of LLMs](https://arxiv.org/abs/2408.02442) [2024] — 考察把输出约束为结构化格式对推理表现的影响。
- [Batch Prompting: Efficient Inference with LLM APIs](https://arxiv.org/abs/2301.08721) [2023] — 批量提示提升 API 推理效率。
- [Structured Prompting: Scaling In-Context Learning to 1,000 Examples](https://arxiv.org/abs/2212.06713) [2022] — 结构化提示把 ICL 扩到 1000 个示例。

## 提示词注入与安全（Prompt Injection and Security）

- [Formalizing and Benchmarking Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2310.12815) [2023, USENIX Security 2024] — 形式化框架，在 10 个 LLM 上系统评估 5 种攻击、10 种防御。
- [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) [2024] — OpenAI 的优先级层级训练，用于注入防御。
- [AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses](https://arxiv.org/abs/2406.13352) [2024] — 贴近真实智能体场景的注入攻防基准。
- [InjecAgent: Benchmarking Indirect Prompt Injections in Tool-Integrated LLM Agents](https://arxiv.org/abs/2403.02691) [2024] — 工具集成型智能体的间接注入基准。
- [SecAlign: Defending Against Prompt Injection with Preference Optimization](https://arxiv.org/abs/2410.05451) [2024] — 基于 DPO 的注入防御。
- [WASP: Benchmarking Web Agent Security Against Prompt Injection](https://arxiv.org/abs/2504.18575) [2025] — Web / 电脑操作智能体的安全基准。
- [Many-Shot Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking) [2024] — 在长上下文里堆有害示例可实现越狱（Anthropic 技术报告）。
- [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) [2022] — 基于 AI 反馈的无害性训练。
- [Ignore Previous Prompt: Attack Techniques For Language Models](https://arxiv.org/abs/2211.09527) [2022] — 提示词攻击手法研究。
- [Artificial Intelligence and Cybersecurity: Documented Risks, Enterprise Guardrails, and Emerging Threats in 2024–2025](https://www.ijfmr.com/research-paper.php?id=62200) [2025] — 真实注入事件综述，附可落地的治理提示模式。
