# Best Practices

Tips for building high-quality Claude Code agents, based on Agent Smith's evaluation criteria.

## Architecture

### Do: Organize Logically
```
.claude/
├── settings.json           # Global config
├── settings.local.json     # Local overrides (gitignored)
└── commands/
    ├── domain-action.md    # Descriptive names
    └── another-action.md
```

### Don't: Create Monolithic Files
Avoid putting everything in a single massive `CLAUDE.md`. Split by concern.

### Do: Use Consistent Naming
- Commands: `verb-noun.md` (e.g., `analyze-code.md`, `generate-tests.md`)
- Settings: Use clear, descriptive keys

## Prompt Engineering

### Do: Be Specific
```markdown
# Good
Analyze the TypeScript files in src/ for unused exports.
Report each unused export with file path and line number.

# Bad
Look at the code and find problems.
```

### Do: Provide Examples
```markdown
## Output Format
Each issue should be formatted as:
- **File:** `src/utils.ts:42`
- **Issue:** Unused export `formatDate`
- **Suggestion:** Remove or use the export
```

### Don't: Contradict Yourself
Ensure instructions across files are consistent. Use `/analyze-agent` to check.

### Do: Structure with Headers
```markdown
# Purpose
Brief description of what this command does.

# Steps
1. First, do X
2. Then, do Y
3. Finally, do Z

# Output
Describe expected output format.
```

## Token Optimization

### Do: Reference Instead of Copy
```markdown
# Good
See the style guide in `docs/STYLE.md` for formatting rules.

# Bad
[300 lines of copied style guide content]
```

### Do: Use Appropriate Models
```yaml
# In your routing logic
simple_tasks: haiku     # Fast, cheap
moderate_tasks: sonnet  # Balanced
complex_tasks: opus     # When needed
```

### Don't: Repeat Instructions
If the same instruction appears in multiple places, consolidate it.

### Do: Minimize Verbosity
```markdown
# Good
Format output as JSON with keys: file, line, message.

# Bad
When you generate the output, please make sure to format it
as JSON. The JSON should have the following keys: first,
there should be a "file" key that contains the file path,
then there should be a "line" key...
```

## Tool Design

### Do: Write Clear Descriptions
```json
{
  "name": "search_codebase",
  "description": "Search for patterns in source files. Use for finding function definitions, imports, or specific code patterns. Returns matching lines with file paths and line numbers."
}
```

### Don't: Be Vague
```json
{
  "name": "search",
  "description": "Searches stuff"
}
```

### Do: Type Parameters
```json
{
  "parameters": {
    "pattern": {
      "type": "string",
      "description": "Regex pattern to search for"
    },
    "file_types": {
      "type": "array",
      "items": { "type": "string" },
      "description": "File extensions to include, e.g., ['.ts', '.js']"
    }
  }
}
```

## Security

### Do: Configure Deny Rules
```json
{
  "deny": [
    "**/.env",
    "**/.env.*",
    "**/secrets/**",
    "**/*.pem",
    "**/*.key",
    "**/credentials.*"
  ]
}
```

### Do: Create .claudeignore
```
# .claudeignore
node_modules/
.env
.env.*
*.pem
*.key
secrets/
credentials/
```

### Don't: Allow Dangerous Commands in Hooks
Validate any shell commands in `hooks.json` for safety.

## Control Flow

### Do: Define Fallbacks
```markdown
If the primary approach fails:
1. Try alternative method X
2. If X fails, try method Y
3. If all fail, report the error clearly
```

### Do: Track Progress
```markdown
For long-running tasks, report progress:
- "Analyzing file 1 of 10..."
- "Found 3 issues so far..."
```

## Memory & State

### Do: Be Context-Aware
```markdown
This conversation may have prior context about:
- Previously analyzed files
- User preferences stated earlier
- Ongoing task state

Check conversation history before asking redundant questions.
```

### Don't: Overflow Context
For large codebases, analyze incrementally rather than loading everything at once.

## Extensibility

### Do: Use Configuration
```json
{
  "settings": {
    "output_format": "markdown",
    "verbosity": "normal",
    "auto_fix": false
  }
}
```

### Do: Document Extension Points
```markdown
## Customization

To modify the analysis rules:
1. Edit `.claude/commands/analyze.md`
2. Add your custom checks in the "Checks" section
3. Update the output format if needed
```

## Quick Wins Checklist

- [ ] Add deny rules for `.env` and secrets
- [ ] Create `.claudeignore` file
- [ ] Consolidate duplicate instructions
- [ ] Replace copied content with file references
- [ ] Add examples to prompts
- [ ] Use specific, unambiguous language
- [ ] Configure model routing
- [ ] Validate JSON syntax
- [ ] Use descriptive tool names
- [ ] Add error handling guidance

Run `/analyze-agent` to see your current scores and identify quick improvements.
