# Akshat Gaikar

Final-year B.E. Computer Engineering student building generative AI and agentic systems: retrieval, evaluation, and agents that are safe to run unattended.

## Start here

**[relapse](https://github.com/Gaikarak/relapse)**: an on-call agent that finds why a live app broke, asks before it fixes anything, and remembers. Break the app the same way again and it needs 1.9 checks instead of 8.8, measured on 12 real failures with a scripted runbook. LangGraph, a Cognee knowledge graph and a live 3D view.

[![Relapse recognising a failure it has seen before](https://raw.githubusercontent.com/Gaikarak/relapse/main/docs/images/remembers.jpg)](https://github.com/Gaikarak/relapse)

**[concord-agent-platform](https://github.com/Gaikarak/concord-agent-platform)** ([live demo](https://concord-agent-platform.onrender.com)): a durable agent platform where a non-compliant finding is written only after a named person approves, every step is stamped with the component that did it, and CI replays recorded runs to block path regressions. It is built from the repositories below.

**[regdoc-rag](https://github.com/Gaikarak/regdoc-rag)** ([live demo](https://regdoc-rag.onrender.com)): citation-grounded Q&A over FDA regulations. Hybrid retrieval plus a cross-reference graph, calibrated abstention, and a CI quality gate with a measured ablation.

## Agents that act on screens

| Project | What it is |
|---|---|
| [WebVoyager-Web-Automation-Engine](https://github.com/Gaikarak/WebVoyager-Web-Automation-Engine) | Desktop app that drives a real browser from a plain-language goal and logs every step with a screenshot (final-year project) |
| [AutoUI-GPT](https://github.com/Gaikarak/AutoUI-GPT) | Desktop automation agent: natural-language steps to UI actions, with OmniParser element detection |
| [AstroVision-Andromator](https://github.com/Gaikarak/AstroVision-Andromator) | Vision-based Android test automation with Moondream and UIAutomator2 |
| [Drone-Security-Analyst-Agent](https://github.com/Gaikarak/Drone-Security-Analyst-Agent) | Drone-feed analyst where a rule engine decides alerts and an offline agent answers with frame citations |

## Components of concord

Each was built, tested and published on its own: [lazarus-durable-agents](https://github.com/Gaikarak/lazarus-durable-agents) (durable workflows), [pgmcp-raw](https://github.com/Gaikarak/pgmcp-raw) (raw MCP server), [mnemosyne-agent-memory](https://github.com/Gaikarak/mnemosyne-agent-memory) (tiered memory), [covenant-typed-swarm](https://github.com/Gaikarak/covenant-typed-swarm) (typed multi-agent handoffs), [tollgate-approval-gate](https://github.com/Gaikarak/tollgate-approval-gate) (human approval), [quarantine-code-sandbox](https://github.com/Gaikarak/quarantine-code-sandbox) (code execution), [blackbox-trajectory-gate](https://github.com/Gaikarak/blackbox-trajectory-gate) (trajectory evals), [thrift-llm-gateway](https://github.com/Gaikarak/thrift-llm-gateway) (cost-aware LLM routing). The write-ups, with diagrams and what broke, are in [agent-systems-teardowns](https://github.com/Gaikarak/agent-systems-teardowns).

## What I work with

Python, LangGraph, Cognee, FastAPI, Pydantic, Model Context Protocol, retrieval and reranking, LLM evaluation, OpenTelemetry, Docker, GitHub Actions, Playwright, Electron, React and three.js.

<img src="https://raw.githubusercontent.com/Gaikarak/relapse/main/docs/images/signature.svg" alt="Designed and developed by Ak" width="220">
