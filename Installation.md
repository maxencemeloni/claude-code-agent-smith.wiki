# Installation

Agent Smith is a Claude Code plugin. Install it with one command.

## Prerequisites

- [Claude Code](https://github.com/anthropics/claude-code) v1.0.33 or later

## Install

```bash
# 1. Add the marketplace (one-time)
claude plugin marketplace add maxencemeloni/claude-code-agent-smith

# 2. Install the plugin
claude plugin install agent-smith
```

Works on Mac, Linux, and Windows.

## Verifying Installation

After installation, open Claude Code in any project:

```bash
cd any-project
claude
```

Then type `/` and you should see the Agent Smith commands in the autocomplete:
- `/analyze-agent`
- `/create-agent`

## Updating

```bash
claude plugin update agent-smith
```

## Uninstalling

```bash
claude plugin uninstall agent-smith
```

## Scoped Installation

By default, Agent Smith installs at user scope (available in all projects). You can also install at project or local scope:

```bash
# Project scope (shared via VCS)
claude plugin install agent-smith --scope project

# Local scope (gitignored, just for you)
claude plugin install agent-smith --scope local
```

## Legacy Installation

<details>
<summary>Manual install via install.sh (not recommended)</summary>

### Mac/Linux

```bash
git clone https://github.com/maxencemeloni/claude-code-agent-smith.git
cd claude-code-agent-smith
./install.sh
```

### Windows

```powershell
git clone https://github.com/maxencemeloni/claude-code-agent-smith.git
cd claude-code-agent-smith
.\install.ps1
```

### Updating (Legacy)

```bash
cd claude-code-agent-smith
git pull
./install.sh
```

### Uninstalling (Legacy)

```bash
./uninstall.sh      # Mac/Linux
.\uninstall.ps1     # Windows
```

</details>

## Troubleshooting

### Commands not appearing

1. Ensure Claude Code v1.0.33+ is installed
2. Run `claude plugin list` to verify Agent Smith is installed and enabled
3. Restart Claude Code

### Plugin install fails

Check your Claude Code version:
```bash
claude --version
```

The plugin system requires v1.0.33 or later. Update Claude Code if needed.
