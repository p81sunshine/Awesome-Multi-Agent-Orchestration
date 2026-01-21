# Awesome Multi-Agent Orchestration

> A curated list of papers on **Automated Orchestration for LLM-based Multi-Agent Systems**

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

---

## Contents

- [Offline Workflow Generation](#offline-workflow-generation)
- [Online Workflow Generation](#online-workflow-generation)
- [Dynamic Runtime Orchestration](#dynamic-runtime-orchestration)

---

## Offline Workflow Generation

Offline workflow generation refers to methods that design and optimize a multi-agent workflow **before deployment**, using a subset of targeted benchmarks or task families as the optimization data. After optimization, the resulting workflow is reused for the corresponding task type at inference time, rather than being regenerated for each individual input.

**Current Research Approaches:**

- **LLM-based Optimizer**: Uses an LLM-based optimizer that synthesizes an initial candidate workflow as code (specifying agent topology and execution logic), then iteratively refines it through evaluation feedback
- **Direct Code Editing**: Methods that directly edit and optimize workflow code (e.g., **[ADAS](https://arxiv.org/abs/2408.08435)**)
- **Search-Based Optimization**: Advanced optimization algorithms over the workflow space using evolutionary methods (e.g., **[AFlow](https://arxiv.org/abs/2410.10762)**, **[EvoFlow](https://arxiv.org/abs/2502.07373)**)
- **Trained Meta-Agents**: Optimizers explicitly trained to adapt to multi-turn optimization dynamics (e.g., **[Weak-for-Strong](https://arxiv.org/abs/2504.04785)**)

**Papers:**

- **[AFlow](https://arxiv.org/abs/2410.10762)** (2024) - AFlow: Automating Agentic Workflow Generation
  - MCTS-based workflow optimization with named node structure

- **[ADAS](https://arxiv.org/abs/2408.08435)** (2024) - Automated Design of Agentic Systems
  - Code-based workflow optimization with linear list structure

- **[AutoFlow](https://arxiv.org/abs/2407.12821)** (2024) - AutoFlow: Automated Workflow Generation for Large Language Model Agents
  - Search-based automated workflow generation

- **[EvoFlow](https://arxiv.org/abs/2502.07373)** (2025) - EvoFlow: Evolving Diverse Agentic Workflows On The Fly
  - Evolution-based workflow generation with diversity mechanisms

- **[GPTSwarm](https://arxiv.org/abs/2402.16823)** (2024) - Language Agents as Optimizable Graphs
  - Graph-based agent optimization framework

- **[Weak-for-Strong](https://arxiv.org/abs/2504.04785)** (2025) - Training Weak Meta-Agent to Harness Strong Executors
  - Meta-agent training for workflow orchestration

- **[AgentSwift](https://arxiv.org/abs/2506.06017)** (2025) - Efficient LLM Agent Design via Value-Guided Hierarchical Search
  - Value function for reducing workflow evaluation cost

---

## Online Workflow Generation

Online workflow generation constructs a **query-specific** MAS workflow at inference time. Unlike offline methods that optimize a single workflow for a task family, online approaches aim to adapt the workflow structure and resource allocation to each input query, often under explicit quality and cost constraints.

**Current Research Approaches:**

- **Orchestrator Architectures**:
  - Lightweight controllers (e.g., MLP-style modules) that make discrete decisions within a predefined workflow space
  - LLM-based orchestrators that generate structured workflow specifications and adjust plans based on intermediate feedback

- **Training Methods**:
  - **Distillation**: Trajectories obtained by distilling from strong closed-source orchestrators
  - **Search/Exploration**: Trajectories constructed via search or heuristic exploration over the predefined space
  - **Supervised Learning**: Enforcing output format and imitating high-performing workflows
  - **Preference-Based Objectives**: Contrasting better and worse workflow candidates
  - **Reinforcement Learning**: Multi-objective rewards combining task performance with efficiency signals

- **Iterative Refinement**: Feedback loop between workflow execution and regeneration, where the orchestrator proposes an initial subgraph, executes it, then generates an updated subgraph conditioned on the execution trace

**Papers:**

- **[DyFlow](https://arxiv.org/abs/2509.26062)** (2025) - Dynamic Workflow Framework for Agentic Reasoning
  - Multi-turn workflow generation with feedback

- **[FlowReasoner](https://arxiv.org/abs/2504.15257)** (2025) - Reinforcing Query-Level Meta-Agents
  - RL-based multi-objective orchestration

- **[TopoWeaver-R1](https://openreview.net/forum?id=i6PCa45gBh)** (2025) - Difficulty-Aware Topology Evolution in Multi-Agent Competition
  - Iterative workflow expansion with distillation

- **[HiVA](https://arxiv.org/abs/2509.00189)** (2025) - Self-Organized Hierarchical Variable Agent
  - Goal-driven semantic-topological evolution

- **[ScoreFlow](https://arxiv.org/abs/2502.04306)** (2025) - Mastering LLM Agent Workflows via Score-Based Preference Optimization
  - Score-based preference optimization

- **[MAS-Architecture-Search](https://arxiv.org/abs/2502.04180)** (2025) - Multi-Agent Architecture Search via Agentic Supernet
  - Search-based architecture discovery

- **[Difficulty-Aware](https://arxiv.org/abs/2509.11079)** (2025) - Difficulty-Aware Agentic Orchestration for Query-Specific Multi-Agent Workflows
  - Lightweight controller with budget constraints

- **[MASRouter](https://arxiv.org/abs/2502.11133)** (2025) - Learning to Route LLMs for Multi-Agent Systems
  - Learning-based heterogeneous model routing

- **[RobustFlow](https://arxiv.org/abs/2509.21834)** (2025) - Towards Robust Agentic Workflow Generation
  - Semantic invariance for robustness

---

## Dynamic Runtime Orchestration

In dynamic runtime orchestration, there is **no predefined fixed workflow** to execute. Instead, the multi-agent system works via a central agent that creates other agents when needed and delegates to subagents, or a router model that dynamically creates or selects agents according to the previous multi-turn interaction.

### Step-Level Agent Routing

Step-level routing dynamically selects appropriate agents at each execution step based on the evolving context, including agent roles, LLM backbones, and tool usage. The routing policy can be implemented by an LLM-based orchestrator or a lightweight routing network. Unlike predefined workflows, step-level routing does not fix the execution structure in advance; routing decisions are made online according to the current interaction state.

**Papers:**

- **[Evolving Orchestration](https://arxiv.org/abs/2505.19591)** (2025) - Multi-Agent Collaboration via Evolving Orchestration
  - LLM-based orchestrator for dynamic routing

- **[Confidence-Aware Routing](https://arxiv.org/abs/2601.04861)** (2026) - Orchestrating Intelligence: Confidence-Aware Routing for Efficient Multi-Agent Collaboration
  - Lightweight routing network with confidence estimation

- **[EvoRoute](https://arxiv.org/abs/2601.02695)** (2026) - Experience-Driven Self-Routing LLM Agent Systems
  - Historical experience for routing decisions

- **[RTL Design](https://arxiv.org/abs/2509.20182)** (2025) - Automated Multi-Agent Workflows for RTL Design
  - Rule-based termination with predefined structure

### Hierarchical Orchestration

Hierarchical orchestration adopts a centralized structure in which a **main agent** dynamically decomposes a high-level objective into multiple subtasks and delegates them to subagents. Unlike step-level routing, the main agent actively participates in the problem-solving process rather than acting solely as a router—interacting with the environment using tools, receiving intermediate results from subagents, and coordinating them throughout execution. Subagents operate independently with clean contexts, returning results only to the main agent.

**Papers:**

- **[Owl](https://arxiv.org/abs/2505.23885)** (2025) - Optimized Workforce Learning for General Multi-Agent Assistance
  - Cost-aware hierarchical orchestration

- **[ToolOrchestra](https://arxiv.org/abs/2511.21689)** (2025) - Elevating Intelligence via Efficient Model and Tool Orchestration
  - Intelligent tools as subagents

- **[smolagents](https://github.com/huggingface/smolagents)** (2025) - A Lightweight Library to Build Agentic Systems
  - General-purpose hierarchical framework

- **[Anthropic Research System](https://www.anthropic.com/engineering/multi-agent-research-system)** (2024) - How We Built Our Multi-Agent Research System
  - Industrial deployment case study

---

## Citation

```bibtex
@misc{awesome-multi-agent-orchestration,
  title = {Awesome Multi-Agent Orchestration},
  year = {2025},
  howpublished = {\url{https://github.com/your-org/awesome-multi-agent-orchestration}}
}
```

---

## License

CC BY 4.0
