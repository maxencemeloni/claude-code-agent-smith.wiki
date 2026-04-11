<p align="center">
  <img src="https://raw.githubusercontent.com/maxencemeloni/claude-code-agent-smith/main/assets/banner.png" alt="Claude Code Agent Smith Banner" width="100%"/>
</p>

# Claude Code Agent Smith

**Version 1.2.0** — A toolkit for analyzing, validating, and fixing Claude Code configurations.

Agent Smith is a suite of 8 slash commands that help you build better Claude Code setups by detecting issues, measuring context efficiency, and ensuring best practices.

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

- **Full Analysis** — Rate configurations across 7 evaluation areas
- **Context Efficiency** — Measure and optimize user-configurable content
- **Validation** — Check syntax and structure
- **Auto-Fix** — Automatically fix common issues
- **Scaffolding** — Generate configurations with best practices
- **Update Notifications** — Know when new versions are available

## Wiki Contents

- [[Commands]] — All 8 slash commands explained
- [[Evaluation Pillars]] — The 7 dimensions configurations are rated on
- [[Analysis Scope]] — What gets analyzed (and what doesn't)
- [[Installation]] — Setup instructions for all platforms
- [[Best Practices]] — Tips for building great configurations
- [[Roadmap]] — Planned features and version history

## Why Agent Smith?

When configuring Claude Code, common problems include:

- Missing `.claudeignore` patterns (node_modules, .git, etc.)
- Missing security deny rules for sensitive files
- Duplicated content across instruction files
- Embedded file contents instead of references
- Dangerous commands in hooks

Agent Smith detects and helps fix all of these issues.

## Honest About Scope

We measure what you can configure:
- Your instruction files, commands, and agents
- Your .claudeignore coverage
- Your settings.json permissions

We **cannot** measure Claude Code's internal system prompt or tool schemas.

## More Claude Code Plugins

Tools built by the same developer to enhance your Claude Code experience.

| Plugin | Description | Command |
|--------|-------------|---------|
| **[Prompt Smith](https://github.com/maxencemeloni/claude-code-prompt-smith)** | Optimizes rough prompts into cleaner, more executable versions. Four modes: default, agentic, compact, and strict. | `/prompt` |

> Check out [Prompt Smith](https://prompt-smith.mmapi.fr/) for more details

## License

MIT License — Open source and community-driven.

---

<p align="center">
  <a href="https://github.com/maxencemeloni/claude-code-agent-smith">GitHub</a> ·
  <a href="https://github.com/maxencemeloni/claude-code-agent-smith/wiki">Wiki</a> ·
  <a href="https://agent-smith.mmapi.fr/">Website</a>
</p>
