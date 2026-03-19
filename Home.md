<p align="center">
  <img src="https://raw.githubusercontent.com/maxencemeloni/claude-code-agent-smith/main/assets/banner.png" alt="Claude Code Agent Smith Banner" width="100%"/>
</p>

# Claude Code Agent Smith

**A meta-agent toolkit for analyzing, optimizing, and fixing Claude Code agent configurations.**

Agent Smith is a suite of 9 slash commands that help you build better Claude Code agents by detecting issues, optimizing token usage, and ensuring best practices.

## Quick Start

```bash
# Install (Mac/Linux)
git clone https://github.com/maxencemeloni/claude-code-agent-smith.git
cd claude-code-agent-smith
./install.sh

# Use in any project
cd your-project
claude
/analyze-agent
```

## Features

- **Full Analysis** — Rate agents across 8 quality pillars
- **Token Optimization** — Identify and reduce token waste
- **Model Routing** — Optimize cost with proper model selection
- **Prompt Engineering** — Improve clarity and structure
- **Tool Optimization** — Better tool schemas and descriptions
- **Validation** — Check syntax and configuration errors
- **Auto-Fix** — Automatically fix common issues
- **Scaffolding** — Generate optimized agent templates

## Wiki Contents

- [[Commands]] — All 9 slash commands explained
- [[Evaluation Pillars]] — The 8 dimensions agents are rated on
- [[Analysis Scope]] — What gets analyzed (and what doesn't)
- [[Installation]] — Setup instructions for all platforms
- [[Best Practices]] — Tips for building great agents
- [[Roadmap]] — Planned features and improvements

## Why Agent Smith?

When building Claude Code agents, common problems include:

- Contradictions across configuration files
- Duplicated content that wastes tokens
- Inefficient model routing (using Opus when Haiku suffices)
- Missing security rules for sensitive files
- Vague tool schemas that confuse the model

Agent Smith detects and helps fix all of these issues.

## License

MIT License — Open source and community-driven.
