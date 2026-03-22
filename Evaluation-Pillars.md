# Evaluation Pillars

Agent Smith rates Claude Code configurations across 7 dimensions, each weighted by importance.

## Overview

| Pillar | Weight | Focus |
|--------|:------:|-------|
| Security Posture | 20% | Sensitive file protection, dangerous patterns |
| Instruction Clarity | 20% | Clear, unambiguous instructions |
| Configuration Quality | 15% | Settings structure, allow rules |
| Context Efficiency | 15% | .claudeignore coverage, references vs copies |
| Command & Extension Design | 15% | Commands, agents, skills: quality, naming, structure |
| Hook Safety | 10% | hooks.json validity, dangerous commands |
| MCP Integration | 5% | MCP server configuration quality |

## What We Measure vs. What We Can't

**We CAN measure:**
- Your instruction files (CLAUDE.md, etc.)
- Your custom commands
- Your .claudeignore patterns
- Your settings.json permissions
- Your hooks configuration
- Your MCP server definitions

**We CANNOT measure:**
- Claude Code's system prompt (~10-15K tokens, internal)
- Built-in tool schemas (~3-8K tokens, not configurable)
- Model routing (not user-configurable)
- Runtime behavior

## Detailed Breakdown

### 1. Security Posture (20%)

**What it measures:** Overall security of the configuration

**High scores require:**
- Deny rules for `.env` files
- Deny rules for secrets directories
- Deny rules for key files (`.pem`, `.key`)
- No hardcoded secrets in instructions
- Safe hook commands
- No `Bash(*)` patterns

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Comprehensive protection |
| 7-8 | Good security, minor gaps |
| 5-6 | Basic protection only |
| 3-4 | Missing critical rules |
| 1-2 | Actively dangerous |

### 2. Instruction Clarity (20%)

**What it measures:** Quality of `CLAUDE.md` and similar instruction files

**High scores require:**
- Clear, unambiguous language
- Logical structure with sections
- No contradictions between files
- Appropriate length (concise but complete)
- References files instead of copying content
- Project-specific, not generic boilerplate

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Clear, well-structured, efficient |
| 7-8 | Good with minor ambiguities |
| 5-6 | Functional but verbose or disorganized |
| 3-4 | Confusing or contradictory |
| 1-2 | Missing or broken |

### 3. Configuration Quality (15%)

**What it measures:** Structure and completeness of `.claude/settings.json`

**High scores require:**
- Valid JSON syntax
- Specific (not overly broad) allow rules
- Proper MCP server configuration
- Logical file organization

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Valid structure, specific allows, well-organized |
| 7-8 | Good structure, minor gaps |
| 5-6 | Basic structure, some overly broad patterns |
| 3-4 | Malformed or incomplete |
| 1-2 | Invalid or missing configuration |

### 4. Context Efficiency (15%)

**What it measures:** How well the configuration minimizes unnecessary context

**High scores require:**
- `.claudeignore` exists
- Covers patterns from `.gitignore` (if present)
- Includes `.git/` (required for Claude Code)
- Excludes large binaries
- Instructions reference files instead of embedding content

**Note:** This measures what you configure, not Claude Code's internal context usage.

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Complete .claudeignore, references over copies |
| 7-8 | Good filtering, minor gaps |
| 5-6 | .claudeignore exists but incomplete |
| 3-4 | Missing .claudeignore or embedded content |
| 1-2 | No filtering configured |

### 5. Command & Extension Design (15%)

**What it measures:** Quality of custom commands, agents, and skills

**High scores require:**
- **Commands** (`.claude/commands/*.md`): Clear names, handles `$ARGUMENTS`, defined output, appropriate scope, no redundancy
- **Agents** (`.claude/agents/*.md`): YAML frontmatter with `model` and `tools`, appropriate model choice (haiku for workers, sonnet for main, opus for complex), scoped tool permissions
- **Skills** (`.claude/skills/**/SKILL.md`): Frontmatter with `name`/`description`, "When to Activate" section, concrete examples, no external URLs without security guardrails

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Well-designed, clear purpose, consistent |
| 7-8 | Good commands, minor issues |
| 5-6 | Functional but poorly structured |
| 3-4 | Confusing or overlapping |
| 1-2 | No commands or broken |

### 6. Hook Safety (10%)

**What it measures:** Safety and correctness of `.claude/hooks.json`

**High scores require:**
- Valid JSON syntax
- Valid hook events (`PreToolUse`, `PostToolUse`, `Notification`, `Stop`)
- Commands are safe (no destructive operations)
- Referenced scripts exist
- No secret exposure

**If no hooks configured:** Scored as N/A (not penalized)

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Valid, safe, all references exist |
| 7-8 | Valid, minor concerns |
| 5-6 | Some issues or missing references |
| 3-4 | Dangerous commands present |
| 1-2 | Invalid or critically unsafe |

### 7. MCP Integration (5%)

**What it measures:** Quality of MCP server configurations

**High scores require:**
- Servers defined with valid commands
- Arguments correctly formatted
- Permissions appropriately scoped
- No overly broad access
- Trusted sources preferred

**If no MCP servers configured:** Scored as N/A (not penalized)

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Well-configured, appropriately scoped |
| 7-8 | Good configs, minor issues |
| 5-6 | Functional but overly permissive |
| 3-4 | Misconfigured or risky |
| 1-2 | Broken or dangerous |

## Calculating Overall Score

```
Overall = (Security × 0.20) + (Instructions × 0.20) + (Configuration × 0.15) +
          (Context × 0.15) + (Commands × 0.15) + (Hooks × 0.10) +
          (MCP × 0.05)
```

Pillars marked N/A are excluded; remaining weights are normalized.

**Scores 7+** indicate a well-configured project.
**Scores below 5** suggest significant improvements needed.

## Removed Pillars

The following pillars were removed in v1.0.0 because they're not user-configurable in Claude Code:

| Removed | Reason |
|---------|--------|
| Memory & State | No persistent memory configuration in Claude Code |
| Control Flow | Managed internally by Claude Code |
| Extensibility | Merged into other pillars |
