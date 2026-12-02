# Awesome-AI-Software-Synthesis-Reverse-Engineering

# Awesome AI Software Synthesis & Reverse Engineering [![Awesome](https://awesome.re)](https://awesome.re)

Top AI Software Synthesis Reverse Engineering (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source AI software synthesis & reverse engineering tools, autonomous software engineering agents, AI full-stack app & UI generators (Bolt.new / Lovable / v0 alternatives), AI-native IDEs & code editors, AI-assisted decompilers & binary analysis frameworks, codebase-to-spec synthesis tools, and commercial SaaS platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Autonomous AI Software Engineering & Synthesis Agents](#autonomous-ai-software-engineering--synthesis-agents)
  - [Full-Stack App Builders, UI Synthesis & Prompt-to-Code Studios (Bolt.new / Lovable / v0 Alternatives)](#full-stack-app-builders-ui-synthesis--prompt-to-code-studios-boltnew--lovable--v0-alternatives)
  - [AI-Native Code Editors & IDE Extensions (Cursor / Windsurf Alternatives)](#ai-native-code-editors--ide-extensions-cursor--windsurf-alternatives)
  - [AI-Assisted Reverse Engineering, Decompilers & Binary Analysis](#ai-assisted-reverse-engineering-decompilers--binary-analysis)
  - [Codebase Understanding, AST Synthesis & Architecture Reconstruction](#codebase-understanding-ast-synthesis--architecture-reconstruction)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Autonomous AI Software Engineering & Synthesis Agents

* [OpenHands (formerly OpenDevin)](https://all-hands.dev) - Leading open-source platform for autonomous AI software engineering agents equipped with a bash shell, code editor, and web browser to synthesize and debug full projects. ([Source Code](https://github.com))
* [SWE-agent](https://swe-agent.com) - Open-source agentic system from Princeton NLP that turns LLMs into autonomous software engineers capable of resolving real GitHub issues and synthesizing patches. ([Source Code](https://github.com))
* [Aider](https://aider.chat) - Terminal-based open-source AI pair programmer that maps entire Git repositories, synthesizes multi-file features, runs tests, and auto-commits changes. ([Source Code](https://github.com))
* [GPT Engineer](https://github.com) - Open-source code synthesis tool that asks clarifying questions and generates entire multi-file software repositories from a single natural-language prompt.
* [MetaGPT](https://deepwisdom.ai) - Multi-agent software synthesis framework assigning distinct roles (Product Manager, Architect, Project Manager, Engineer) to generate PRDs, system designs, and codebases. ([Source Code](https://github.com))
* [ChatDev](https://github.com) - Communicative multi-agent software development framework simulating a virtual software company for end-to-end design, coding, testing, and documentation.
* [Plandex](https://plandex.ai) - Open-source terminal-based AI coding engine built for large, multi-file software synthesis tasks with cumulative diff review sandboxes. ([Source Code](https://github.com))
* [craft-anything (storytold)](https://github.com) - Open-source generative software synthesis project for crafting interactive applications and tools directly from prompts.

### Full-Stack App Builders, UI Synthesis & Prompt-to-Code Studios (Bolt.new / Lovable / v0 Alternatives)

* [bolt.diy (formerly oTToDev)](https://bolt.diy) - Official open-source community version of Bolt.new allowing you to prompt, run, edit, and deploy full-stack web apps in the browser using any local or cloud LLM. ([Source Code](https://github.com))
* [Dyad](https://dyad.sh) - Free, local, open-source AI app builder (Lovable / v0 / Bolt alternative) running directly on your desktop with local Ollama or cloud models. ([Source Code](https://github.com))
* [Open Lovable](https://github.com) - Open-source AI app builder capable of cloning, reverse-engineering, and synthesizing modern React web applications from URLs or prompts.
* [Screenshot-to-Code](https://screenshottocode.com) - Open-source visual reverse-engineering tool that converts screenshots, UI mockups, and Figma designs into clean HTML/Tailwind, React, or Vue code. ([Source Code](https://github.com))
* [OpenUI](https://github.com) - Open-source generative UI builder by Weights & Biases that lets you describe UI components in plain English and see them rendered live with React/HTML export.
* [LlamaCoder (Together AI)](https://together.ai) - Open-source prompt-to-app synthesizer powered by Llama models for generating interactive React components and sandboxes. ([Source Code](https://github.com))

### AI-Native Code Editors & IDE Extensions (Cursor / Windsurf Alternatives)

* [Cline](https://cline.bot) - Autonomous open-source AI coding agent for VS Code capable of synthesizing files, executing terminal commands, inspecting browsers, and connecting to MCP servers. ([Source Code](https://github.com))
* [Roo Code (formerly Roo Cline)](https://roocode.com) - Open-source autonomous coding agent inside VS Code with specialized Architect, Code, Debug, and Orchestrator modes. ([Source Code](https://github.com))
* [Void](https://voideditor.com) - Open-source Cursor alternative built as a fork of VS Code with native AI autocomplete, inline diffs, and local model support. ([Source Code](https://github.com))
* [Continue](https://continue.dev) - Leading open-source AI code assistant for VS Code and JetBrains featuring codebase indexing, autocomplete, and inline code generation. ([Source Code](https://github.com))
* [Zed](https://zed.dev) - High-performance open-source code editor written in Rust with integrated AI agentic editing and fast inline transformations. ([Source Code](https://github.com))

### AI-Assisted Reverse Engineering, Decompilers & Binary Analysis

* [Ghidra (NSA) + GhidrAssist / G-3PO](https://ghidra-sre.org) - Industry-standard open-source software reverse engineering (SRE) suite and decompiler widely extended with open-source LLM plugins (`GhidrAssist`, `ghidra-gpt`) for variable renaming, function summarization, and pseudocode cleanup. ([Source Code](https://github.com))
* [Radare2 & R2AI](https://rada.re) - Free, open-source UNIX-like reverse engineering framework featuring `r2ai`, an integrated AI assistant for disassembly explanation, decompilation, and vulnerability analysis. ([Source Code](https://github.com))
* [Cutter](https://cutter.re) - Free and open-source reverse engineering platform powered by Rizin with decompiler integration and AI-assisted binary inspection workflows. ([Source Code](https://github.com))
* [angr](https://angr.io) - Open-source Python binary analysis platform combining static and dynamic symbolic execution (concolic analysis) for automated vulnerability discovery and program synthesis. ([Source Code](https://github.com))
* [LLM4Decompile](https://github.com) - Open-weights large language models trained specifically to decompile x86 assembly binaries directly back into readable, recompilable C source code.
* [BinAbsInspector / ReVa (Reverse Engineering Assistant)](https://github.com) - Open-source MCP-enabled reverse engineering assistant integrating LLMs directly with Ghidra for interactive binary analysis.

### Codebase Understanding, AST Synthesis & Architecture Reconstruction

* [Repomix (formerly Repopack)](https://repomix.com) - Open-source CLI tool that packs an entire repository into a single AI-friendly structured file for reverse-engineering architecture and synthesizing features. ([Source Code](https://github.com))
* [Tree-sitter](https://github.io) - Incremental parsing system and AST generator powering code indexing, repository maps, and structural code synthesis across AI IDEs. ([Source Code](https://github.com))
* [Code2Prompt](https://github.com) - Open-source Rust CLI tool that traverses codebases and generates structured LLM prompts with directory trees and token counts.
* [DeepWiki-Open](https://github.com) - Open-source tool that automatically reverse-engineers GitHub/GitLab repositories into interactive architecture diagrams and comprehensive wikis.

---

## SaaS / Hosted Platforms

* [Devin (Cognition AI)](https://devin.ai) - Autonomous cloud AI software engineer equipped with its own shell, code editor, and browser capable of planning, coding, debugging, and deploying full projects.
* [Cursor](https://cursor.com) - AI-first code editor built on VS Code featuring Composer multi-file agents, Tab predictive edits, deep codebase indexing, and MCP support.
* [Windsurf (Codeium)](https://windsurf.com) - Agentic IDE featuring Cascade deep codebase awareness, multi-file synthesis, terminal execution, and live preview workflows.
* [Bolt.new (StackBlitz)](https://bolt.new) - Browser-based AI full-stack web development agent powered by WebContainers to prompt, run, edit, and deploy Node.js and React apps instantly.
* [Lovable (formerly GPT Engineer App)](https://lovable.dev) - AI full-stack software synthesis platform turning natural-language prompts and designs into production React/Supabase web applications with GitHub sync.
