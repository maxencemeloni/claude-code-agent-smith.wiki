# Commands

Agent Smith provides 9 slash commands organized into analysis and utility commands.

## Core Analysis Commands

### `/analyze-agent`

**Full comprehensive analysis** — The flagship command that rates your agent across all 8 pillars.

```
/analyze-agent                          # Analyze current project
/analyze-agent https://github.com/...   # Analyze remote repo
/analyze-agent /path/to/project         # Analyze local path
```

**Output includes:**
- Ratings table (1-10 for each of 8 pillars)
- Issues categorized by severity (Critical, High Impact, Nice-to-have)
- Before/after optimization examples
- Token savings estimates
- Actionable recommendation roadmap
- Optional: Save as `AGENT_SMITH_REPORT.md`

### `/quick-rate`

**Rapid 5-minute assessment** — Get quick ratings without deep analysis.

```
/quick-rate
```

**Output includes:**
- Snapshot ratings across all 8 pillars
- Quick strengths/issues summary
- Quick-win checklist
- Potential false positive flags

## Specialized Analysis Commands

### `/audit-tokens`

**Token optimization focused** — Find and eliminate token waste.

```
/audit-tokens
```

**Output includes:**
- Approximate token counts for prompts/config
- Redundant/duplicated sections identified
- Wasteful patterns highlighted
- Savings potential (Conservative/Moderate/Aggressive)
- Before/after token comparisons

### `/model-routing`

**Model selection strategy** — Optimize costs with proper model routing.

```
/model-routing
```

**Output includes:**
- Tasks categorized by complexity (Simple/Moderate/Complex/Critical)
- Optimal model recommendations (Haiku/Sonnet/Opus)
- Cost savings calculations
- Routing decision matrix
- Implementation examples

### `/rate-prompts`

**Prompt engineering deep-dive** — Improve prompt quality.

```
/rate-prompts
```

**Evaluates prompts on:**
- Clarity
- Structure
- Completeness
- Efficiency
- Robustness

**Output includes:**
- Anti-patterns identified
- Best practices recommendations
- Before/after optimization examples
- Line-level improvements

### `/optimize-tools`

**Tool schema optimization** — Better tool definitions.

```
/optimize-tools
```

**Rates tool definitions on:**
- Naming
- Description
- Parameters
- Granularity
- Error Handling
- Response Design

**Output includes:**
- Better tool name/description suggestions
- Merge/split recommendations
- Token impact quantification

## Utility Commands

### `/validate-agent`

**Quick validation checks** — Fast syntax and configuration verification.

```
/validate-agent
```

**Checks:**
- JSON syntax in settings files
- File references exist (no broken paths)
- Command markdown structure
- hooks.json validity
- Dangerous shell commands
- Duplicate command names

**Output:** PASS/WARN/FAIL with detailed breakdown

### `/create-agent`

**Scaffold new agent** — Generate optimized starter template.

```
/create-agent
```

**Creates:**
- `.claude/` directory structure
- `CLAUDE.md` with best practices
- `settings.json` with security deny rules
- `.claudeignore` file
- Example command template

### `/fix-agent`

**Auto-fix common issues** — Automatically repair problems.

```
/fix-agent
```

**Fixes:**
- Security issues (adds missing deny rules)
- JSON syntax errors
- Contradictions between files
- Duplicate consolidation
- Copied content → file references
- Missing `.claudeignore`

Always shows changes before applying and offers backup creation.

## Command Comparison

| Command | Speed | Depth | Output |
|---------|-------|-------|--------|
| `/analyze-agent` | Slow | Deep | Full report |
| `/quick-rate` | Fast | Surface | Quick ratings |
| `/audit-tokens` | Medium | Focused | Token analysis |
| `/model-routing` | Medium | Focused | Cost optimization |
| `/rate-prompts` | Medium | Focused | Prompt quality |
| `/optimize-tools` | Medium | Focused | Tool schemas |
| `/validate-agent` | Fast | Syntax | PASS/WARN/FAIL |
| `/create-agent` | Fast | N/A | New project |
| `/fix-agent` | Medium | Deep | Auto-repairs |
