# Evaluation Pillars

Agent Smith rates Claude Code configurations across 7 dimensions, each weighted by importance.

## Overview

| Pillar | Weight | Focus |
|--------|--------|-------|
| Configuration Quality | 15% | settings.json structure, deny/allow rules |
| Instruction Clarity | 25% | CLAUDE.md quality, structure, contradictions |
| Context Efficiency | 20% | .claudeignore coverage, references vs copies |
| Command Design | 15% | Custom command quality, naming, structure |
| Hook Safety | 10% | hooks.json validity, dangerous commands |
| MCP Integration | 10% | MCP server configuration quality |
| Security Posture | 5% | Sensitive file protection, dangerous patterns |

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

### 1. Configuration Quality (15%)

**What it measures:** Structure and completeness of `.claude/settings.json`

**High scores require:**
- Valid JSON syntax
- Deny rules cover sensitive files (.env, secrets/, *.pem, *.key)
- Allow rules are specific (not overly broad like `Bash(*)`)
- MCP servers properly defined (if present)

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Complete deny rules, specific allows, valid structure |
| 7-8 | Good coverage, minor gaps |
| 5-6 | Basic rules, some overly broad patterns |
| 3-4 | Missing critical protections |
| 1-2 | Invalid or missing configuration |

### 2. Instruction Clarity (25%)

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

### 3. Context Efficiency (20%)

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

### 4. Command Design (15%)

**What it measures:** Quality of custom slash commands in `.claude/commands/`

**High scores require:**
- Clear, descriptive names
- Handles `$ARGUMENTS` appropriately
- Defines expected output format
- Appropriate scope (not trying to do too much)
- No redundancy between commands

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Well-designed, clear purpose, consistent |
| 7-8 | Good commands, minor issues |
| 5-6 | Functional but poorly structured |
| 3-4 | Confusing or overlapping |
| 1-2 | No commands or broken |

### 5. Hook Safety (10%)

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

### 6. MCP Integration (10%)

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

### 7. Security Posture (5%)

**What it measures:** Overall security of the configuration

**High scores require:**
- Deny rules for sensitive files
- No `Bash(*)` in allow rules
- Hooks don't run dangerous commands
- MCP servers don't have excessive permissions
- No hardcoded secrets in instruction files

**Scoring:**
| Score | Meaning |
|-------|---------|
| 9-10 | Comprehensive protection |
| 7-8 | Good security, minor gaps |
| 5-6 | Basic protection only |
| 3-4 | Missing critical rules |
| 1-2 | Actively dangerous |

## Calculating Overall Score

```
Overall = (ConfigQuality × 0.15) + (Instructions × 0.25) + (Context × 0.20) +
          (Commands × 0.15) + (Hooks × 0.10) + (MCP × 0.10) + (Security × 0.05)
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
