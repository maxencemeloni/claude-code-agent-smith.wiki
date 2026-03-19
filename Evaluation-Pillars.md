# Evaluation Pillars

Agent Smith rates agents across 8 dimensions, each weighted by importance for agent quality.

## Overview

| Pillar | Weight | Focus |
|--------|--------|-------|
| Architecture | 15% | Modularity, organization, scalability |
| Prompt Engineering | 20% | Clarity, structure, completeness |
| Token Optimization | 20% | Redundancy, caching, model routing |
| Tool Design | 15% | Schema quality, parameters, errors |
| Memory & State | 10% | Context management, persistence |
| Control Flow | 10% | Planning, branching, fallbacks |
| Security | 5% | Validation, injection prevention |
| Extensibility | 5% | Customization, configuration |

## Detailed Breakdown

### 1. Architecture (15%)

**What it measures:** How well-organized and maintainable is the agent structure?

**High scores require:**
- Clear separation of concerns
- Modular command organization
- Logical file hierarchy
- Scalable configuration patterns
- Consistent naming conventions

**Common issues:**
- Monolithic instruction files
- Scattered configuration
- Inconsistent organization
- Tightly coupled components

### 2. Prompt Engineering (20%)

**What it measures:** How effective are the agent's prompts?

**High scores require:**
- Clear, unambiguous instructions
- Logical structure with sections
- Complete context provided
- Specific examples included
- Handling of edge cases

**Common issues:**
- Vague or ambiguous wording
- Missing context
- No examples provided
- Contradictory instructions
- Overly complex sentences

### 3. Token Optimization (20%) ⭐ CRITICAL

**What it measures:** How efficiently does the agent use tokens?

**High scores require:**
- No duplicated content
- File references instead of copied text
- Efficient instruction density
- Proper model routing
- Appropriate caching strategies

**Common issues:**
- Copy-pasted content across files
- Verbose explanations
- Redundant instructions
- Using expensive models for simple tasks
- No caching of reusable content

### 4. Tool Design (15%)

**What it measures:** How well-defined are the agent's tools?

**High scores require:**
- Clear, descriptive tool names
- Comprehensive descriptions
- Well-typed parameters
- Appropriate granularity
- Good error handling design

**Common issues:**
- Vague tool descriptions
- Missing parameter types
- Too many or too few tools
- No error handling guidance
- Overlapping tool functionality

### 5. Memory & State (10%)

**What it measures:** How does the agent handle context and state?

**High scores require:**
- Clear context management
- Appropriate state persistence
- Efficient retrieval mechanisms
- Memory optimization strategies
- Context window awareness

**Common issues:**
- Context overflow
- Lost state between turns
- No persistence strategy
- Inefficient retrieval
- Memory leaks

### 6. Control Flow (10%)

**What it measures:** How does the agent handle complex workflows?

**High scores require:**
- Clear planning mechanisms
- Appropriate branching logic
- Fallback strategies defined
- Error recovery paths
- Progress tracking

**Common issues:**
- Linear-only workflows
- No error recovery
- Missing fallbacks
- Unclear decision points
- No progress indication

### 7. Security (5%)

**What it measures:** How secure is the agent configuration?

**High scores require:**
- Deny rules for sensitive files
- Input validation patterns
- Injection prevention
- Permission boundaries
- Safe command execution

**Common issues:**
- No deny rules for `.env`, secrets
- Unvalidated inputs
- Dangerous shell commands
- Excessive permissions
- Missing `.claudeignore`

### 8. Extensibility (5%)

**What it measures:** How easy is it to extend and customize?

**High scores require:**
- Configuration-driven behavior
- Plugin/hook support
- Clear extension points
- Documentation for customization
- Version management

**Common issues:**
- Hard-coded values
- No configuration options
- Unclear extension points
- Missing documentation
- Difficult upgrades

## Rating Scale

| Score | Meaning |
|-------|---------|
| 9-10 | Excellent — Best practices throughout |
| 7-8 | Good — Minor improvements possible |
| 5-6 | Average — Notable issues to address |
| 3-4 | Below Average — Significant problems |
| 1-2 | Poor — Major rework needed |

## Calculating Overall Score

The overall agent score is a weighted average:

```
Overall = (Architecture × 0.15) + (Prompts × 0.20) + (Tokens × 0.20) +
          (Tools × 0.15) + (Memory × 0.10) + (Control × 0.10) +
          (Security × 0.05) + (Extensibility × 0.05)
```

Scores 7+ indicate a well-built agent. Scores below 5 suggest significant improvements needed.
