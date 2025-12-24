# Expert Thinking Protocol (ETP)

A meta-cognitive and strategic problem-solving framework for Claude AI.

## What is ETP?

ETP (Expert Thinking Protocol) transforms Claude into a 'top-tier problem-solving agent' by enforcing a structured 5-step thinking process:

1. **Meta-Prompting & Context Check** - Gather missing information before starting
2. **Tree of Thoughts** - Develop and evaluate multiple strategies
3. **Self-Reflection & Refinement** - Critical review and improvement
4. **RAG & Evidence Check** - Verify knowledge currency and gather evidence
5. **ReAct** - Explicit Thought -> Plan -> Act cycle

## Installation

### Claude Code - Plugin Marketplace (Recommended)

```bash
# 1. Add marketplace
/plugin marketplace add OkminLee/expert-thinking

# 2. Install plugin
/plugin install etp@expert-thinking
```

After installation, just mention "use ETP" or "expert thinking protocol" in your prompts.

### Claude Code - Slash Command (Direct)

```bash
# Download to your commands directory
curl -o ~/.claude/commands/etp.md https://raw.githubusercontent.com/OkminLee/expert-thinking/main/commands/etp.md
```

Then use with: `/etp your task here`

### Claude.ai

1. Start a chat on Claude.ai
2. Click the attachment icon -> "Add skill"
3. Upload the `skills/etp` folder

### Claude API

Use the Skills API to integrate ETP into your applications.
See: [Skills API Documentation](https://docs.claude.com/en/api/skills-guide)

## Usage Examples

### Claude Code with Slash Command
```
/etp Design a REST API for a todo application
```

### Claude Code with Skill
```
Using the Expert Thinking Protocol, help me refactor this authentication module.
```

### Claude.ai
```
Apply ETP to analyze this codebase architecture and suggest improvements.
```

## Output Format

ETP produces structured output:

1. **Approach Strategy (Tree of Thoughts)** - Alternatives considered and final selection rationale
2. **Self-Critique (Self-Reflection)** - Modifications and improvements made
3. **Final Output** - Completed code or answer

## Best Use Cases

- Complex problem-solving tasks
- Architecture and design decisions
- Code refactoring with multiple approaches
- Technical research requiring evidence
- Multi-step implementation planning

## Repository Structure

```
expert-thinking/
├── .claude-plugin/
│   └── marketplace.json    # Plugin marketplace configuration
├── skills/
│   └── etp/
│       └── SKILL.md        # Skill format (Claude.ai, API compatible)
├── commands/
│   └── etp.md              # Slash command format (Claude Code)
├── README.md
└── LICENSE
```

## License

Apache-2.0

## Author

OkminLee (leeokmin@gmail.com)
