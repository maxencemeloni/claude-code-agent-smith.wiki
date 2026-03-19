# Installation

Agent Smith installs as global Claude Code commands, available in any project.

## Prerequisites

- [Claude Code](https://github.com/anthropics/claude-code) installed and configured
- Git (for cloning)
- Bash (Mac/Linux) or PowerShell (Windows)

## Quick Install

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

## What Gets Installed

The installer copies all 9 command files to your global Claude Code commands directory:

```
~/.claude/commands/
├── analyze-agent.md
├── audit-tokens.md
├── create-agent.md
├── fix-agent.md
├── model-routing.md
├── optimize-tools.md
├── quick-rate.md
├── rate-prompts.md
└── validate-agent.md
```

## Verifying Installation

After installation, open Claude Code in any project:

```bash
cd any-project
claude
```

Then type `/` and you should see the Agent Smith commands in the autocomplete:
- `/analyze-agent`
- `/audit-tokens`
- `/quick-rate`
- etc.

## Manual Installation

If you prefer manual installation:

1. Create the commands directory if it doesn't exist:
   ```bash
   mkdir -p ~/.claude/commands
   ```

2. Copy the command files:
   ```bash
   cp .claude/commands/*.md ~/.claude/commands/
   ```

## Updating

To update to the latest version:

```bash
cd claude-code-agent-smith
git pull
./install.sh  # or install.ps1 on Windows
```

## Uninstalling

### Mac/Linux

```bash
cd claude-code-agent-smith
./uninstall.sh
```

### Windows

```powershell
cd claude-code-agent-smith
.\uninstall.ps1
```

### Manual Uninstall

Remove the command files:

```bash
rm ~/.claude/commands/analyze-agent.md
rm ~/.claude/commands/audit-tokens.md
rm ~/.claude/commands/create-agent.md
rm ~/.claude/commands/fix-agent.md
rm ~/.claude/commands/model-routing.md
rm ~/.claude/commands/optimize-tools.md
rm ~/.claude/commands/quick-rate.md
rm ~/.claude/commands/rate-prompts.md
rm ~/.claude/commands/validate-agent.md
```

## Troubleshooting

### Commands not appearing

1. Ensure Claude Code is properly installed
2. Check that `~/.claude/commands/` contains the `.md` files
3. Restart Claude Code

### Permission denied

```bash
chmod +x install.sh
./install.sh
```

### Git clone fails

Ensure you have git installed and network access to GitHub.

## Project-Local Installation

If you want Agent Smith commands available only in a specific project (not globally), copy the commands to the project's local `.claude/commands/` directory instead:

```bash
mkdir -p your-project/.claude/commands
cp claude-code-agent-smith/.claude/commands/*.md your-project/.claude/commands/
```

This makes the commands available only when working in that project.
