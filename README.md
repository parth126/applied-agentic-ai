# Applied Agentic AI

**IT595 · Technical Elective · DAU · Winter Semester (AY 2026-27)**
Credit structure 3-0-2-4 (3 lecture hours and 2 practical hours a week)

**Instructors**
- [Parth Mehta](https://www.linkedin.com/in/parthmehta126/) (Brandlive)
- [Nitin Ramrakhiyani](https://www.linkedin.com/in/nitin-ramrakhiyani-7b77b1369/) (TCS Research)

**Course website:** https://parth126.github.io/applied-agentic-ai/ has lecture notes, slides and surveys.

## About the course

The course trains students to design, build, evaluate and operate agentic systems as they are used in industry. LLMs are treated as a component rather than as the subject: students learn how agents use memory, search, planning and reasoning, how they handle uncertainty, and how harnesses, tools, guardrails and evaluation make them dependable. It then extends to multi-agent architectures and to the cost, latency and production concerns of running these systems, and includes a module on agentic software development. Software development and research are the two verticals that examples are drawn from throughout.

**Prerequisites:** Python programming, basic machine learning, working with APIs and JSON, Git, and command-line tools.

## Contents

| # | Module | Lectures | Topics |
|---|---|---|---|
| 1 | Foundations | 3 | LLMs at a high level; classic agents (vacuum-cleaner world); what an agent needs; the two verticals; when an agent is not needed |
| 2 | LLM as an Agent | 2 | Zero-shot, few-shot and Chain-of-Thought prompting; structured outputs; prompt versioning and regression testing |
| 3 | Agent Capabilities | 10 | Memory (2), search / RAG (3), planning (2), reasoning: CoT to ReAct, reflection (2), uncertainty handling (1) |
| 4 | Agentic Frameworks and Design Patterns | 7 | Harnesses and loops; tool calling and MCP; workflow patterns; single-agent patterns; failure modes; evaluation frameworks (2) |
| 5 | Agentic Software Development | 4 | Agentic IDEs and context files; test-driven development with agents; verifying agent-written code; case study |
| 6 | Multi-Agent Systems | 4 | When multiple agents are justified; topologies (star, tree, bus, mesh, blackboard); communication and coordination; case study |
| 7 | Cost, Latency, SLMs and Quantization | 4 | Cost / latency / data-residency triangle; KV, prompt and semantic caching; quantization; small language models |
| 8 | Production Systems | 3 | Retries, fallbacks and cost budgets; tracing and state at scale; governance and safety |
| | **Total** | **~37** | |

### Projects

Practical hours go to three projects instead of separate labs:

1. **Research agent with memory and search** (alongside Modules 1-3): a focused agent answering questions over a document set, compared with a non-agent baseline.
2. **Software development agent** (alongside Modules 4-5): at least two tools, guardrails and an evaluation suite, built using test-driven development.
3. **Multi-agent production system** (alongside Modules 6-8): extend a vertical to multiple agents, justify it against the single-agent version, and report cost, latency and quantization results.

Each project submits its evaluation, error analysis, cost and latency results, safety controls and reproducible code.

## Evaluation

| Component | Marks |
|---|---|
| Projects and vivas, including weekly progress (GitHub commits), artifacts and prompt history | 40 |
| Pop quizzes (3-4) | 20 |
| Mid-semester exam | 20 |
| End-semester exam | 20 |

Students are encouraged to use AI coding tools. Each project is evaluated through a viva and the prompt history submitted for it.

## Textbooks

- *Agentic Design Patterns: A Hands-on Guide to Building Intelligent Systems* by Antonio Gulli
- *AI Engineering: Building Applications with Foundation Models* by Chip Huyen
- *Artificial Intelligence: A Modern Approach* by Stuart Russell and Peter Norvig (intelligent agents)

Primary material is framework documentation and instructor notes. Papers are encouraged where useful for a project.

## Repository layout

| Path | Purpose |
|---|---|
| `docs/` | The course website, served by GitHub Pages |
| `docs/notes/` | Lecture notes, one Markdown file per lecture |
| `docs/slides/` | Presentation files (PDF) |
| `submissions/` | Project submissions; the pipeline is not set up yet |
