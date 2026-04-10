# Roadmap

Planned features and version history for Agent Smith.

## Current Status

**Version:** 2.5.1
**Status:** Stable, actively maintained

---

## Version History

### v2.5.1 — Documentation & Example Consistency (Current)

- **Regenerated example report** — `self-analysis-v2.5.0.md` replaces the stale v2.1.2 example, matching the current report template with all sections (Wiring Status, Cache Efficiency, Progress History)
- **Aligned pillar descriptions** — Context Efficiency one-liner now consistent across README.md, CLAUDE.md, and AGENT_SMITH.md
- **Documented dev/plugin command parity** — CLAUDE.md now explains why `analyze-agent.md` intentionally diverges between dev and plugin directories
- **Fixed stale references** — Updated IMPROVEMENTS.md example filename reference

### v2.5.0 — Cache Efficiency (TEP Integration)

- **TEP-inspired cache efficiency checks** — Volatile content detection, CLAUDE.md token thresholds, cache-friendly ordering, hardcoded date detection, hook cache impact analysis
- **Cache Efficiency report section** — Token budget (always-loaded vs on-demand), volatile content audit, CLAUDE.md size assessment, cross-file duplication analysis
- **`--quick` mode** — Score + Findings + Action Plan without interactive triage
- **Batch accept** — "Yes to all" option in triage Phase 6
- **Progress indicators** — `[Phase X/7]` status at each analysis step
- **Collapsed empty sections** — Optional component sections collapse when all N/A
- **Action Plan moved up** — Now right after Findings for faster access
- **UX polish** — `.gitignore` added, CLAUDE.md trimmed, create-agent deny rules completed

### v2.4.1 — Auto-Memory Conflict Detection

- **Auto-memory discovery & conflict detection** — Discovers Claude Code auto-memory files and cross-checks them against project configuration for contradictions, stale references, and outdated assumptions
- **Memory Status report section** — New section showing memory directory status, file count, and detected conflicts
- **AGENT_SMITH.md scope updated** — Auto-memory added to analysis scope and Instruction Clarity pillar
- **Development task added** — Report format changes now require example report updates

### v2.4.0 — Configuration Wiring Integrity

- **Configuration wiring checks (Phase 1d)** — Five new cross-file integrity checks: cross-reference completeness, stale reference detection, orphan detection, context conflict detection, and bidirectional consistency
- **Wiring Status report section** — Summary table of wiring check results with per-issue details
- **AGENT_SMITH.md updated** — Wiring checks added to Command & Extension Design pillar

### v2.3.0 — Progress Tracking

- **Score history** — Each analysis saves score data to `.claude/agent-smith-history.json`
- **Trend indicators** — Report header shows score direction vs last analysis (↑/↓/—)
- **Regression detection** — Warning when score drops between analyses
- **Progress History section** — New report section with table of past analyses
- **Migration notice** — README upgrade instructions for v1.x → v2.x users

### v2.2.0 — Examples Directory

- **Examples directory** — Sample reports and starter configs (Node.js, Python, generic)
- **Real self-analysis report** — Dogfooding output included as reference
- **Complete deny rules** — All example configs ship with full security patterns

### v2.1.2 — Self-Analysis & Config Cleanup

- **Dogfooded `/analyze-agent`** — Full self-analysis, 11 findings identified and fixed
- **Completed security deny rules** — Added missing `.p12`, `.pfx`, `credentials*`, `*token*`, `*password*` patterns
- **Cleaned settings.local.json** — Removed stale/broad allow rules, hardcoded paths
- **Fixed dev/plugin drift** — Dev create-agent.md synced with plugin version
- **Portable release command** — Hardcoded wiki path replaced with relative path

### v2.1.1 — Documentation Cleanup & Plugin Update Fix

- **Fixed plugin update flow** — Marketplace refresh required before plugin update; docs updated with correct two-step command
- **Cleaned IMPROVEMENTS.md** — Changelog-only; wiki Roadmap is now the single source of truth for planned features
- **Updated release process** — marketplace.json included in version bumps + post-release verification step

### v2.1.0 — Parallel Execution Phases

- **Parallel fix execution** — Phase 7 now analyzes file dependencies and groups independent fixes into parallel phases for faster execution
- **Phased execution plan** — Users see which fixes run in parallel vs. sequentially before confirming
- **Failure propagation** — Failed fixes automatically skip their dependents with clear reporting
- **New safety rules** — Phase isolation and fail-safe propagation added to execution phase

### v2.0.3 — Remove Legacy Install Scripts

- **Deleted legacy scripts** — Removed `install.sh`, `install.ps1`, `uninstall.sh`, `uninstall.ps1` from repo
- **Cleaned up dev commands** — All references now point to plugin install method

### v2.0.2 — Remove Legacy Install References

- **Removed legacy install references** — Plugin system is the only install method
- **Simplified docs** — No more collapsible legacy section in README

### v2.0.1 — Marketplace Discovery

- **Added `marketplace.json`** — Enables remote plugin installation via marketplace system
- **Updated install flow** — Two-step: add marketplace, then install plugin

### v2.0.0 — Plugin Distribution

- **Claude Code plugin format** — Install with `claude plugin install agent-smith` instead of `install.sh`
- **Plugin manifest** — `.claude-plugin/plugin.json` and root-level `commands/` directory
- **Simplified rule loading** — Commands use `${CLAUDE_PLUGIN_ROOT}/AGENT_SMITH.md` directly
- **Automatic updates** — Handled by plugin system (`claude plugin update agent-smith`)
- **Legacy install preserved** — `install.sh` / `install.ps1` still work

### v1.5.0 — Unified Interactive Workflow

- **Consolidated 9 commands into 2** — `/analyze-agent` absorbs validation, context audit, instruction rating, command optimization, and auto-fix. `/create-agent` stays separate.
- **New interactive workflow** — Analyze → Save Report → Triage (pick category) → Decide (Yes/No/Custom per item) → Execute (confirm and apply)
- **Execution Plan** — Consolidated summary of user decisions before applying changes
- **Richer report** — Instruction Quality Detail, Extension Quality Detail, and Content Overview all in one report

### v1.4.2 — Fix AGENT_SMITH.md Loading in User Projects

- **Fixed critical bug: rules not loading outside repo** — Commands referenced `AGENT_SMITH.md` locally, but it only existed in the Agent Smith repo. Users running commands in their own projects got improvised analysis without the real scoring rules. Commands now load `AGENT_SMITH.md` from the repo path saved by `install.sh`.

### v1.4.1 — Version Command & Fixes

- **New `/agent-smith-version` command** — Dedicated command to check installed version, fetch latest from GitHub, show changelog, and offer interactive update
- **Fixed `/analyze-agent` version check** — Explicit tool usage instructions for reliable execution
- **Fixed `/analyze-agent` save prompt** — `AskUserQuestion` now uses exact JSON parameters
- **Fixed uninstall scripts** — Were outdated (pre-v1.0.0 commands only), now include all 9 commands
- **Install script branding** — Post-install output now shows `[Agent Smith]` prefix

### v1.4.0 — Extended Scope & CLI Branding

- **Expanded analysis scope** — Now analyzes agents, skills, modular rules, and contexts alongside existing commands/settings/hooks
- **Pillar rename** — "Command Design" → "Command & Extension Design" — evaluates commands, agents, and skills
- **Deeper security checks** — Hardcoded paths, `--no-verify` bypasses, external URL risks, zero-width Unicode, overly broad agent permissions
- **MCP hygiene** — Warns on >10 active MCPs, flags hardcoded API keys, recommends `disabledMcpServers`
- **Token optimization settings** — `/audit-context` checks for `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, `MAX_THINKING_TOKENS`, `CLAUDE_CODE_SUBAGENT_MODEL`
- **Hook event expansion** — Full event set validation including `SessionStart`, `SessionEnd`, `PreCompact`, `UserPromptSubmit`
- **CLI branding** — All commands show `[Agent Smith]` in the Claude Code command picker
- **`/validate-agent`** — New sections for agents, skills, and rules validation
- **`/optimize-commands`** — Now evaluates agents and skills alongside commands
- **`/rate-instructions`** — Now covers modular rules and context files

### v1.3.2 — Context Management Advice & Developer Clarity

- **`/compact` session management tip** — `/audit-context` recommends running `/compact` early, scaled by config footprint size
- **Suggestion intent clarity** — `CLAUDE.md` now distinguishes "for users" vs "for the tool" suggestions

### v1.3.1 — Interactive Report Save Prompt

- **Interactive save prompt** — `/analyze-agent` now uses `AskUserQuestion` for an arrow-selectable Yes/No prompt when saving the report

### v1.3.0 — Security-First Rebalancing

- **Pillar weight rebalancing** — Security now 20% (was 5%), Instruction Clarity 20% (was 25%), Context Efficiency 15% (was 20%), MCP Integration 5% (was 10%)
- **Reduced redundancy** — Commands now reference `AGENT_SMITH.md` for pillar definitions
- **Fixed overpromising** — `fix-agent.md` clarifies that fixes are manual edits

### v1.2.0 — Update Notifications

- `/analyze-agent` checks for updates before analysis
- Shows changelog between installed and latest version
- VERSION file tracks installed version
- Install scripts save version locally

### v1.1.0 — Action Plan & Attribution

- Interactive Action Plan with Accept/Reject/Defer checkboxes
- Three effort levels: Quick Wins, Recommended, Advanced
- Report footer with attribution links

### v1.0.0 — Honesty Refactor

Complete rewrite focused on accuracy and honesty:

**Commands:** 8 (removed `/model-routing`, `/optimize-tools`)
**Pillars:** 7 (removed Memory & State, Control Flow)

- Only claims what can actually be measured
- Renamed `/audit-tokens` → `/audit-context`
- Renamed `/rate-prompts` → `/rate-instructions`
- Added Hook Safety and MCP Integration pillars
- Honest disclaimers about scope limitations

---

## Planned Features

### Near-Term

#### CI/CD Integration
- GitHub Actions workflow for automated analysis
- Pre-commit hooks for validation
- PR comments with analysis results

### Medium-Term

#### Cost Calculator
- Estimate context costs for configurations
- Suggest optimization strategies

### Long-Term

#### Telemetry (Opt-In)
- Anonymous usage statistics
- Community benchmark comparisons

#### Community Commands
- User-contributed analysis commands
- Shared best practices

---

## Recently Completed

| Feature | Version |
|---------|---------|
| Documentation & example consistency | v2.5.1 |
| Cache efficiency (TEP integration) | v2.5.0 |
| Auto-memory conflict detection | v2.4.1 |
| Configuration wiring integrity | v2.4.0 |
| Progress tracking | v2.3.0 |
| Examples directory | v2.2.0 |
| Self-analysis & config cleanup | v2.1.2 |
| Documentation cleanup & plugin update fix | v2.1.1 |
| Parallel execution phases | v2.1.0 |
| Delete legacy install/uninstall scripts | v2.0.3 |
| Remove legacy install references | v2.0.2 |
| Marketplace discovery | v2.0.1 |
| Plugin distribution | v2.0.0 |
| Unified interactive workflow (9→2 commands) | v1.5.0 |
| Fix AGENT_SMITH.md loading in user projects | v1.4.2 |
| Version command & bug fixes | v1.4.1 |
| Extended scope & CLI branding | v1.4.0 |
| Context management advice & developer clarity | v1.3.2 |
| Interactive report save prompt | v1.3.1 |
| Security-first rebalancing | v1.3.0 |
| Update notifications | v1.2.0 |
| Action plan checkboxes | v1.1.0 |
| Honesty refactor | v1.0.0 |

---

## Community Requests

Have a feature request? Open an issue on [GitHub](https://github.com/maxencemeloni/claude-code-agent-smith/issues).

## Contributing

Contributions welcome! See the main README for guidelines.

### Areas Needing Help

- Additional validation rules
- Documentation improvements
- Platform testing (Windows, various Linux distros)
- Integration examples
