# Awesome Claude Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, frameworks, libraries, and resources for building with [Claude](https://www.anthropic.com/claude) (Anthropic).

Maintained by [Claudexia](https://claudexia.tech) — a Claude API gateway with pay-per-token billing, SBP/USDT/card payments, and OpenAI-compatible endpoints.

[![License: CC0-1.0](https://licensebuttons.net/l/zero/1.0/80x15.png)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Twitter Follow](https://img.shields.io/twitter/follow/claudexiatech?style=social)](https://x.com/claudexiatech)

## Contents

- [Editors and IDEs](#editors-and-ides)
- [CLI Tools](#cli-tools)
- [Agent Frameworks](#agent-frameworks)
- [MCP (Model Context Protocol)](#mcp-model-context-protocol)
- [Gateways and Hosting](#gateways-and-hosting)
- [Evaluation](#evaluation)
- [Observability](#observability)
- [Boilerplates and Templates](#boilerplates-and-templates)
- [Tutorials and Guides](#tutorials-and-guides)
- [Community](#community)
- [Contributing](#contributing)

---

## Editors and IDEs

AI-native code editors and editor extensions that work with Claude.

- [Cursor](https://cursor.com/) — VS Code fork built around AI pair programming. First-class Claude support including agent mode and tab autocomplete.
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's official terminal-first agentic coding CLI.
- [OpenCode](https://opencode.ai/) — Open-source AI coding agent in the terminal, multi-provider including Claude.
- [Cline](https://cline.bot/) — Open-source autonomous coding agent for VS Code with deep tool use.
- [Roo Code](https://roocode.com/) — VS Code extension fork of Cline with extended modes and orchestration.
- [Kilo Code](https://kilocode.ai/) — Open-source AI coding agent (fork of Roo) with rich workflow features.
- [Continue](https://continue.dev/) — Open-source AI code assistant for VS Code and JetBrains.
- [Zed](https://zed.dev/) — High-performance multiplayer editor with built-in Claude assistant.
- [Windsurf](https://windsurf.com/) — Codeium's AI-native IDE with Cascade agent.

## CLI Tools

Command-line tools for talking to Claude or running Claude-powered automations.

- [Aider](https://aider.chat/) — AI pair programming in your terminal, top-rated on SWE-bench.
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's official agentic CLI.
- [llm](https://llm.datasette.io/) — Simon Willison's CLI to interact with LLMs including Claude, with plugins and SQLite logging.
- [Plandex](https://plandex.ai/) — Terminal-based AI coding agent for large, real-world tasks.
- [shell-gpt](https://github.com/TheR1D/shell_gpt) — Shell command generation and helper, supports Claude through OpenAI-compatible endpoints.

## Agent Frameworks

Frameworks for building agents on top of Claude.

- [LangChain](https://python.langchain.com/) — Python framework for building LLM-powered apps and agents. First-class Claude support.
- [LangGraph](https://langchain-ai.github.io/langgraph/) — Stateful, graph-based orchestration of agents on top of LangChain.
- [LangChain.js](https://js.langchain.com/) — JavaScript / TypeScript port of LangChain.
- [LlamaIndex](https://docs.llamaindex.ai/) — Data framework for LLM apps, strong RAG primitives, Claude integrated.
- [CrewAI](https://www.crewai.com/) — Multi-agent orchestration framework.
- [Mastra](https://mastra.ai/) — TypeScript agent framework built around tool use, memory, and workflows.
- [Vercel AI SDK](https://sdk.vercel.ai/) — TypeScript toolkit for building AI products on the edge, Anthropic provider built in.
- [Pydantic AI](https://ai.pydantic.dev/) — Type-safe agent framework from the Pydantic team.

## MCP (Model Context Protocol)

Anthropic's open protocol for connecting Claude to your tools and data.

- [Model Context Protocol](https://modelcontextprotocol.io/) — Spec, SDKs, and reference servers.
- [MCP servers (official)](https://github.com/modelcontextprotocol/servers) — Reference servers for filesystem, GitHub, Slack, Postgres, and more.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — Community-curated list of MCP servers.
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) — Build MCP servers and clients in TS.
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — Build MCP servers and clients in Python.

## Gateways and Hosting

Routers, proxies, and managed gateways that serve Claude.

- **[Claudexia](https://claudexia.tech)** — Claude API gateway with pay-per-token billing, SBP/USDT/card payments, OpenAI and Anthropic compatible endpoints. _(Maintainer of this list.)_
- [OpenRouter](https://openrouter.ai/) — Multi-model router with unified API across hundreds of LLMs.
- [LiteLLM](https://www.litellm.ai/) — Open-source LLM proxy / SDK with unified OpenAI-compatible API across providers.
- [Helicone](https://www.helicone.ai/) — LLM observability and gateway.
- [Portkey](https://portkey.ai/) — AI gateway with caching, fallbacks, observability.
- [Requesty](https://requesty.ai/) — Multi-model router with smart fallback across 150+ models.
- [AI Panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed self-hosted AI API gateway in Go (Kratos) and React with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing.
- [Anthropic Direct](https://www.anthropic.com/api) — Official Anthropic API (US/EU only, regional restrictions apply).
- [AWS Bedrock](https://aws.amazon.com/bedrock/) — Claude on AWS with IAM, VPC, enterprise contracts.
- [Google Vertex AI](https://cloud.google.com/vertex-ai) — Claude on GCP with IAM, VPC, Gemini coexistence.

## Evaluation

Tools for evaluating Claude-powered apps and agents.

- [Promptfoo](https://www.promptfoo.dev/) — Open-source LLM eval framework with regression tracking.
- [DeepEval](https://github.com/confident-ai/deepeval) — Pytest-style evals for LLM apps.
- [Ragas](https://github.com/explodinggradients/ragas) — Eval framework for RAG pipelines.
- [Inspect AI](https://inspect.ai-safety-institute.org.uk/) — UK AI Safety Institute's eval framework.
- [LangSmith](https://www.langchain.com/langsmith) — Evals + tracing for LangChain apps (and others).

## Observability

Tracing, logging, and analytics for Claude API usage.

- [Langfuse](https://langfuse.com/) — Open-source LLM observability and evals.
- [Helicone](https://www.helicone.ai/) — LLM observability with caching and gateway.
- [Phoenix (Arize)](https://phoenix.arize.com/) — Open-source LLM observability and evals.
- [LangSmith](https://www.langchain.com/langsmith) — Tracing, evals, and prompt management.
- [Weights & Biases Weave](https://wandb.ai/site/weave/) — LLM observability from W&B.

## Boilerplates and Templates

Starter projects to bootstrap Claude-powered apps.

- [Vercel AI Chatbot](https://github.com/vercel/ai-chatbot) — Full-featured Next.js chatbot template with Anthropic provider.
- [Vercel AI SDK examples](https://github.com/vercel/ai/tree/main/examples) — Many runnable templates.
- [LangChain templates](https://templates.langchain.com/) — Ready-to-deploy app templates.
- [Anthropic cookbook](https://github.com/anthropics/anthropic-cookbook) — Official recipes and patterns from Anthropic.

## Tutorials and Guides

Long-form learning resources.

- [Anthropic docs](https://docs.anthropic.com/) — Official documentation.
- [Anthropic Courses](https://github.com/anthropics/courses) — Free courses from Anthropic on prompt engineering, tool use, and more.
- [Claudexia blog](https://claudexia.tech/blog) — 40+ engineering deep-dives on Claude API, pricing, integrations, agents, RAG, MCP.
- [Claude vs GPT for coding agents](https://claudexia.tech/blog/claude-vs-gpt4o-coding-agents) — Production benchmark.
- [Claude prompt caching guide](https://claudexia.tech/blog/claude-prompt-caching-savings) — Cut costs up to 90%.
- [Anthropic on building effective agents](https://www.anthropic.com/research/building-effective-agents) — Foundational read.
- [Building agents with the Anthropic API](https://docs.anthropic.com/en/docs/agents) — Official agent guide.

## Community

Where Claude developers hang out.

- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) — The main Claude subreddit.
- [r/cursor](https://www.reddit.com/r/cursor/) — Cursor IDE community.
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) — Broader LLM community, lots of Claude discussion.
- [r/ChatGPTCoding](https://www.reddit.com/r/ChatGPTCoding/) — AI-assisted coding subreddit.
- [Anthropic Discord](https://www.anthropic.com/discord) — Official Anthropic community Discord.
- [Cursor Discord](https://discord.gg/cursor) — Cursor community Discord.

---

## Contributing

Contributions welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md).

Each entry must:
- Be relevant to building or running things with Claude
- Be currently maintained (last release / commit within the past 12 months)
- Have a clear short description (max 1 sentence after the dash)
- Be ordered alphabetically within its category (where natural)

---

<div align="center">

Maintained with ❤️ by [Claudexia](https://claudexia.tech).
Found something missing? [Open a PR](https://github.com/claudexia-api/awesome-claude-tools/pulls).

</div>
