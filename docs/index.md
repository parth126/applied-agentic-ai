---
title: Home
---
# Applied Agentic AI

**IT595 · Technical Elective · DAU · Winter Semester (AY 2026-27)**

**Instructors:** Parth Mehta (Brandlive) and Nitin Ramrakhiyani (TCS Research)

The course trains students to design, build, evaluate and operate agentic systems as they are used in industry: memory, search, planning, reasoning, tools, guardrails, evaluation, multi-agent architectures, and the cost and production concerns of running them. Software development and research are the two verticals that examples are drawn from throughout.

## Course introduction

<video controls playsinline preload="metadata" width="100%" src="{{ '/videos/intro.mp4' | relative_url }}"></video>

- [Lectures](lectures/) has notes and slides for each lecture.
- [Surveys](surveys/) has the current surveys.

## Modules

About 37 lectures in all. Select a module to see its topics; the number in brackets is lectures per topic.

<div class="modules">
<details><summary><span class="num">1</span> Foundations <span class="count">3 lectures</span></summary>
<ul><li>LLMs at a high level: context window, sampling, and the intuition for KV caching used later</li><li>Classic agents: agent, environment, percepts, actions, rationality (vacuum-cleaner world)</li><li>What an agent needs, at a high level: memory, search, planning, reasoning</li><li>The two course verticals, software development and research; when an agent is not needed</li></ul>
</details>
<details><summary><span class="num">2</span> LLM as an Agent <span class="count">2 lectures</span></summary>
<ul><li>Prompting techniques: zero-shot, few-shot, Chain-of-Thought</li><li>Structured outputs and schema validation; prompt versioning and regression testing</li></ul>
</details>
<details><summary><span class="num">3</span> Agent Capabilities <span class="count">10 lectures</span></summary>
<ul><li>Memory (2): working, episodic, and semantic memory; memory management; context engineering and compression</li><li>Search / RAG (3): document ingestion; vector and hybrid search, reranking; query reformulation, multi-hop retrieval; faithfulness and answer relevance</li><li>Planning (2): task decomposition, plan-and-execute, replanning</li><li>Reasoning (2): from Chain-of-Thought to ReAct, interleaving reasoning with actions, when a reasoning trace cannot be trusted; reflection and self-correction (Reflexion), verifying before acting, the cost of more reasoning</li><li>Uncertainty handling (1): confidence, abstaining, asking a human</li></ul>
</details>
<details><summary><span class="num">4</span> Agentic Frameworks and Design Patterns <span class="count">7 lectures</span></summary>
<ul><li>Harnesses and agent loops (1)</li><li>Tool calling, tool selection, Model Context Protocol (1)</li><li>Agentic design patterns I, workflow patterns: prompt chaining, routing, parallelization (sectioning and voting), evaluator-optimizer (1)</li><li>Agentic design patterns II, single-agent patterns: ReAct loop, plan-and-execute, reflection, human-in-the-loop, guardrails and escalation (1)</li><li>Failure modes and their mitigation: loop failures, tool-argument hallucination, context blowup, prompt and tool-output injection; human approval before important actions (1)</li><li>Evaluation frameworks: trajectory evaluation, LLM-as-judge and its limits, human evaluation design, non-agent baselines (2)</li></ul>
<p class="note">Each pattern is taught through a common template: intent, structure, when to use and when not to, cost and latency, characteristic failure, and evaluation, with an example from each vertical.</p>
</details>
<details><summary><span class="num">5</span> Agentic Software Development <span class="count">4 lectures</span></summary>
<ul><li>Agentic IDEs and project context files (1)</li><li>Test-driven development with agents (1)</li><li>Verifying and reviewing agent-written code (1)</li><li>Case study: hand-built versus agent-assisted build; development speed, code quality, where human judgment remained essential (1)</li></ul>
</details>
<details><summary><span class="num">6</span> Multi-Agent Systems <span class="count">4 lectures</span></summary>
<ul><li>Limits of a single agent; when multiple agents are justified (1)</li><li>Multi-agent topologies, compared with network topologies: supervisor or orchestrator-workers (star), hierarchical (tree), pipeline (bus), peer network with handoffs (mesh), blackboard (shared memory); debate and market-based allocation (Contract Net) in brief (1)</li><li>Agent communication, shared state, coordination (1)</li><li>Case study: a multi-agent research assistant, including its failures and evaluation (1)</li></ul>
</details>
<details><summary><span class="num">7</span> Cost, Latency, SLMs, and Quantization <span class="count">4 lectures</span></summary>
<ul><li>The cost / latency / data-residency triangle (1)</li><li>KV caching, prompt caching, semantic caching (1)</li><li>Quantization: performance versus efficiency, tested on agent tasks from the verticals (1)</li><li>Small language models for routing and task-specific classification; when to go small (1)</li></ul>
</details>
<details><summary><span class="num">8</span> Production Systems <span class="count">3 lectures</span></summary>
<ul><li>Scale and reliability: retries, fallbacks, rate limiting, cost budgeting (1)</li><li>Tracing and observability; state management at scale (1)</li><li>Governance and safety: PII handling, leakage risk, red-teaming basics (1)</li></ul>
</details>
</div>

## Projects

Practical hours are spent on three projects instead of separate labs. Each project covers the concepts of 2-3 labs.

<div class="modules">
<details><summary>Project 1: Research agent with memory and search <span class="count">Alongside Modules 1-3</span></summary><p>A small, focused agent answering questions over a document set, compared with a non-agent baseline.</p></details>
<details><summary>Project 2: Software development agent <span class="count">Alongside Modules 4-5</span></summary><p>An agent with at least two tools, guardrails, and an evaluation suite, built using test-driven development.</p></details>
<details><summary>Project 3: Multi-agent production system <span class="count">Alongside Modules 6-8</span></summary><p>Extend a vertical to multiple agents, justify this against the single-agent version, and report cost, latency, and quantization results.</p></details>
</div>

Each project submits its evaluation, error analysis, cost and latency results, safety controls, and reproducible code, scaled to its scope.

## Evaluation

Projects and vivas 40 · Pop quizzes 20 · Mid-semester exam 20 · End-semester exam 20
