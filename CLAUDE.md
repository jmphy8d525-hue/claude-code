# CLAUDE.md - Repository Guide for AI Assistants

This document provides comprehensive guidance for AI assistants (including Claude) working with the Claude Code repository. It explains the codebase structure, development workflows, plugin architecture, and key conventions.

**Last Updated:** 2026-02-01
**Repository:** Claude Code - Agentic coding tool for terminal-based development
**Primary Language:** TypeScript/JavaScript (Node.js 18+)

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Plugin Architecture](#plugin-architecture)
4. [Development Workflows](#development-workflows)
5. [Git Conventions](#git-conventions)
6. [Documentation Standards](#documentation-standards)
7. [Testing and Validation](#testing-and-validation)
8. [Security Guidelines](#security-guidelines)
9. [Common Patterns](#common-patterns)
10. [Key Conventions for AI Assistants](#key-conventions-for-ai-assistants)

---

## Repository Overview

### What is Claude Code?

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps developers code faster by executing routine tasks, explaining complex code, and handling git workflows through natural language commands.

**Official Documentation:** https://code.claude.com/docs/en/overview

### Key Features

- Terminal-based agentic coding assistant
- Plugin system for extensibility
- Command system via slash commands (e.g., `/commit`, `/review`)
- Specialized agents for different tasks
- Auto-activating skills based on context
- Hook system for event-driven automation
- MCP (Model Context Protocol) integration
- GitHub integration via @claude mentions

### Installation Methods

- **curl** (MacOS/Linux): `curl -fsSL https://claude.ai/install.sh | bash`
- **Homebrew**: `brew install --cask claude-code`
- **PowerShell** (Windows): `irm https://claude.ai/install.ps1 | iex`
- **WinGet**: `winget install Anthropic.ClaudeCode`
- **NPM** (deprecated): `npm install -g @anthropic-ai/claude-code`

---

## Codebase Structure

### Top-Level Directory Organization

```
claude-code/
├── .claude/                    # Project-specific commands
│   └── commands/               # Custom slash commands for this repo
├── .claude-plugin/             # Marketplace configuration
│   └── marketplace.json        # Plugin marketplace definition
├── .devcontainer/              # Development container config
├── .github/                    # CI/CD workflows and issue templates
│   ├── workflows/              # 11 GitHub Actions workflows
│   └── ISSUE_TEMPLATE/         # 5 issue templates
├── .vscode/                    # VSCode extension recommendations
├── examples/                   # Example implementations (hooks, etc.)
├── plugins/                    # 13 official plugins
├── scripts/                    # Automation scripts (TS/Bash)
├── Script/                     # PowerShell devcontainer script
├── CHANGELOG.md                # Detailed version history
├── README.md                   # Main project documentation
├── SECURITY.md                 # Security policy and reporting
├── LICENSE.md                  # Anthropic PBC commercial terms
└── demo.gif                    # Product demonstration
```

### Key Directories

#### `.claude/` Directory
Contains **project-specific custom commands** for this repository:
- `commit-push-pr.md` - Automated git workflow command
- `dedupe.md` - Issue deduplication command
- `oncall-triage.md` - Oncall triage command

These are markdown files with YAML frontmatter that define custom slash commands.

#### `.claude-plugin/` Directory
Contains `marketplace.json` which defines **13 bundled official plugins**:

**Categories:**
- **Development** (6): agent-sdk-dev, claude-opus-4-5-migration, feature-dev, frontend-design, plugin-dev, ralph-wiggum
- **Productivity** (4): code-review, commit-commands, pr-review-toolkit, hookify
- **Learning** (2): explanatory-output-style, learning-output-style
- **Security** (1): security-guidance

#### `plugins/` Directory
Each plugin follows a standard structure (see [Plugin Architecture](#plugin-architecture)).

#### `.github/` Directory
**Workflows** (automation):
- `claude.yml` - Main workflow triggered by @claude mentions
- `claude-dedupe-issues.yml`, `auto-close-duplicates.yml` - Issue deduplication
- `claude-issue-triage.yml`, `oncall-triage.yml` - Issue management
- `stale-issue-manager.yml`, `lock-closed-issues.yml` - Issue lifecycle

**Issue Templates** (5 templates):
- `bug_report.yml` - Bug reporting with environment details
- `feature_request.yml` - Feature requests
- `documentation.yml` - Documentation improvements
- `model_behavior.yml` - Model behavior issues
- `config.yml` - Template configuration

#### `scripts/` Directory
Automation utilities:
- `auto-close-duplicates.ts` - TypeScript script for closing duplicate issues
- `backfill-duplicate-comments.ts` - Managing duplicate comments
- `comment-on-duplicates.sh` - Bash script for commenting

#### `examples/` Directory
Example implementations:
- `hooks/bash_command_validator_example.py` - Python hook example showing PreToolUse hook patterns

---

## Plugin Architecture

### Standard Plugin Structure

Every plugin follows this conventional structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # REQUIRED: Plugin manifest with metadata
├── commands/                 # OPTIONAL: Slash commands (.md files)
│   ├── command-name.md
│   └── another-command.md
├── agents/                   # OPTIONAL: Subagent definitions (.md files)
│   ├── agent-name.md
│   └── another-agent.md
├── skills/                   # OPTIONAL: Auto-activating skills
│   └── skill-name/
│       ├── SKILL.md         # REQUIRED for each skill
│       ├── scripts/         # Supporting scripts
│       ├── references/      # Reference documentation
│       └── examples/        # Example files
├── hooks/                    # OPTIONAL: Event-driven automation
│   ├── hooks.json           # Hook configuration
│   └── scripts/             # Hook implementation scripts
├── .mcp.json                # OPTIONAL: MCP server definitions
└── README.md                # Plugin documentation
```

### Plugin Components

#### 1. Plugin Manifest (`plugin.json`)

**Location:** `.claude-plugin/plugin.json`
**Required:** Yes

```json
{
  "name": "plugin-name",           // REQUIRED: kebab-case
  "version": "1.0.0",              // REQUIRED: Semantic versioning
  "description": "Plugin description",
  "author": {
    "name": "Author Name",
    "email": "email@example.com"
  }
}
```

#### 2. Commands (Markdown Files)

**Location:** `commands/` directory
**Auto-discovered:** Yes (all `.md` files)
**File naming:** `command-name.md` → `/plugin-name:command-name` slash command

**Structure:**
```markdown
---
allowed-tools: Bash(git:*), Read, Write
description: Command description
argument-hint: [optional-arg]
---

## Context

Dynamic context can be injected using !`command` syntax:
- Current git status: !`git status`
- Current branch: !`git branch --show-current`

## Your task

Detailed instructions for Claude on what to do...

You can reference arguments with $ARGUMENTS or $0, $1, etc.
```

**Key Features:**
- **Dynamic Context Injection:** Use `!`command`` to inject command output into context
- **Tool Restrictions:** `allowed-tools` frontmatter field limits available tools
- **Arguments:** Access via `$ARGUMENTS`, `$ARGUMENTS[0]`, or shorthand `$0`, `$1`
- **YAML Frontmatter:** Required for metadata
- **Markdown Body:** Instructions for Claude

#### 3. Agents (Markdown Files)

**Location:** `agents/` directory
**Auto-discovered:** Yes (all `.md` files)

**Structure:**
```markdown
---
name: agent-name                    # Required
description: |                      # Required: Triggering context
  Use this agent when...
  <example>User: "Review my code"</example>
  <example>User: "Analyze performance"</example>
tools: Glob, Grep, Read, Bash       # Optional: Tool restrictions
model: sonnet                       # Optional: haiku, sonnet, opus
color: yellow                       # Optional: UI color
---

System prompt for the agent...

This text defines the agent's behavior, expertise, and instructions.
```

**Best Practices:**
- **Description with Examples:** Include `<example>` blocks for reliable triggering
- **Tool Restrictions:** Limit tools to minimum required set
- **Model Selection:** Use haiku for simple tasks, sonnet for most, opus for complex
- **System Prompt Design:** Clear, focused instructions on agent's role

#### 4. Skills (Directory-Based)

**Location:** `skills/` directory
**Auto-discovered:** Yes (all `SKILL.md` files in subdirectories)
**Auto-activation:** Based on context matching

**Structure:**
```
skills/
└── skill-name/
    ├── SKILL.md              # REQUIRED
    ├── scripts/              # Optional: Utility scripts
    ├── references/           # Optional: Detailed guides
    └── examples/             # Optional: Working examples
```

**SKILL.md Format:**
```markdown
---
name: Skill Name
description: |
  This skill should be used when [triggering context].
  Include specific phrases that might trigger this skill.
version: 1.0.0
---

# Skill Content

Detailed guidance, patterns, and instructions...
```

**Progressive Disclosure:**
1. **Metadata** (always loaded): Concise description with strong triggers
2. **Core SKILL.md** (when triggered): Essential guidance (~1,500-2,000 words)
3. **References/Examples** (as needed): Detailed guides and working code

#### 5. Hooks (JSON Configuration + Scripts)

**Location:** `hooks/` directory
**Configuration:** `hooks/hooks.json`
**Scripts:** `hooks/scripts/` directory

**Hook Types:**
- **PreToolUse** - Before tool execution (validation, modification)
- **PostToolUse** - After tool execution (logging, cleanup)
- **Stop** - When Claude wants to stop (interruption, looping)
- **SubagentStop** - When subagent stops
- **SessionStart** - At session start (context loading)
- **SessionEnd** - At session end (cleanup)
- **UserPromptSubmit** - When user submits prompt
- **PreCompact** - Before compaction
- **Notification** - For notifications

**hooks.json Example:**
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write|MultiEdit",
      "hooks": [{
        "type": "command",
        "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/scripts/validate.py",
        "timeout": 30
      }]
    }]
  }
}
```

**Hook Types:**
- **command**: Execute command (deterministic validation)
- **prompt**: LLM-based decision making (recommended for complex logic)

#### 6. MCP Integration

**Location:** `.mcp.json` (root of plugin)

**Server Types:**
- **stdio**: Local command-line tools
- **SSE**: Hosted services with OAuth
- **HTTP**: REST APIs
- **WebSocket**: Real-time services

**Example:**
```json
{
  "mcpServers": {
    "database": {
      "command": "python3",
      "args": ["${CLAUDE_PLUGIN_ROOT}/mcp/db_server.py"],
      "env": {
        "DB_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

### Portable Paths

**CRITICAL:** Always use `${CLAUDE_PLUGIN_ROOT}` for portability:

✅ **Correct:**
```bash
python3 ${CLAUDE_PLUGIN_ROOT}/hooks/script.py
cat ${CLAUDE_PLUGIN_ROOT}/config/template.md
```

❌ **Incorrect:**
```bash
python3 /absolute/path/to/script.py
python3 ~/relative/path/script.py
```

### Auto-Discovery Mechanism

Claude Code automatically discovers:
1. Plugin manifest from `.claude-plugin/plugin.json`
2. All `.md` files in `commands/` directory
3. All `.md` files in `agents/` directory
4. All `SKILL.md` files in `skills/*/` subdirectories
5. Hook configuration from `hooks/hooks.json`
6. MCP servers from `.mcp.json`

---

## Development Workflows

### Naming Conventions

| Component | Convention | Examples |
|-----------|------------|----------|
| Plugins | kebab-case | `feature-dev`, `code-review`, `pr-review-toolkit` |
| Commands | kebab-case | `commit-push-pr.md`, `review-pr.md` |
| Agents | kebab-case | `code-explorer.md`, `test-analyzer.md` |
| Skills | kebab-case | `frontend-design/`, `hook-development/` |
| Scripts | kebab-case + ext | `validate-input.sh`, `parse-config.py` |

### GitHub Integration

- **Trigger:** @claude mentions in issues/PRs/comments
- **Main Workflow:** `.github/workflows/claude.yml`
- **Action:** `anthropics/claude-code-action@v1`
- **CLI Tool:** GitHub CLI (`gh`) for PR and issue operations

**Example @claude usage:**
```
@claude please review this PR and check for security issues
@claude help me debug this error
@claude create a fix for issue #123
```

### CI/CD Workflows

The repository uses specialized workflows:

1. **Claude Automation**
   - `claude.yml` - Responds to @claude mentions
   - Automatically triages issues and PRs

2. **Issue Management**
   - `claude-dedupe-issues.yml` - Deduplicates issues
   - `auto-close-duplicates.yml` - Closes duplicates
   - `stale-issue-manager.yml` - Manages stale issues
   - `lock-closed-issues.yml` - Locks closed issues

3. **Oncall Support**
   - `oncall-triage.yml` - Oncall triage automation

### Development Environment

#### DevContainer Configuration

**Features:**
- Node.js environment
- Python 3 support
- git-delta for enhanced diffs
- zsh shell
- NET_ADMIN and NET_RAW capabilities (for sandbox)
- Persistent bash history

**VSCode Extensions:**
- `anthropic.claude-code` - Claude Code extension
- `dbaeumer.vscode-eslint` - ESLint linting
- `esbenp.prettier-vscode` - Prettier formatting
- `eamodio.gitlens` - Git integration

**To use:**
```bash
# Open in DevContainer
code .
# Select "Reopen in Container"
```

### Plugin Development Workflow

```
┌─────────────────────┐
│  Design Structure   │  → plugin-structure skill
│  (manifest, layout) │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Add Components     │  → Commands, agents, skills
│  (commands, agents, │
│   skills, hooks)    │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Integrate Services │  → MCP integration
│  (MCP servers)      │
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Add Automation     │  → Hooks and validation
│  (hooks, validation)│
└──────────┬──────────┘
           │
┌──────────▼──────────┐
│  Test & Validate    │  → Utility scripts
│                     │     and manual testing
└─────────────────────┘
```

**Use the `/plugin-dev:create-plugin` command for guided plugin creation.**

---

## Git Conventions

### Commit Message Format

Follows **Conventional Commits** style:

```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `chore:` - Maintenance tasks (updates, configs)
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Testing changes
- `ci:` - CI/CD changes

**Examples from recent commits:**
```
chore: Update CHANGELOG.md
feat: Add customizable spinner verbs setting
fix: Fixed startup performance issues with saved_hook_context
docs: Update README with new installation methods
```

### Branch Naming

- **Feature branches:** `feature/description` or `author/feature-name`
- **Bug fixes:** `fix/description` or `author/fix-name`
- **Claude branches:** `claude/description-SessionID` (auto-generated)

**Example:**
```
claude/add-claude-documentation-Py0mF
fvolcic/minor-code-review-fixes
feature/add-new-plugin
```

### Pull Request Workflow

1. **Create feature branch** from main
2. **Make changes** with descriptive commits
3. **Push to remote:** `git push -u origin branch-name`
4. **Create PR:** `gh pr create --title "Title" --body "Description"`
5. **Link session:** PRs created via Claude Code auto-link to sessions
6. **Review:** Use @claude for automated review
7. **Merge:** Squash and merge preferred

### Session URL Footer

Commits made by Claude Code include session URL in footer:
```
feat: Add new feature

Implements X, Y, and Z functionality.

https://claude.ai/code/session_01D2rdfJPNDX7ow6qQcSXN7A
```

---

## Documentation Standards

### README Structure

Every plugin follows this pattern:

1. **Title and Overview** - Brief description
2. **Philosophy/Overview** - Problem it solves
3. **Commands** - Detailed command docs
   - Usage examples
   - Options and flags
   - Expected behavior
4. **Agents** (if applicable) - Agent descriptions
5. **Skills** (if applicable) - Skill documentation
6. **Workflow Examples** - Real-world usage
7. **Installation** - How to install/enable
8. **Best Practices** - When/how to use
9. **Requirements** - Dependencies
10. **Troubleshooting** - Common issues
11. **Configuration** - Customization options
12. **Author and Version** - Metadata

### Markdown Standards

- ✅ Use YAML frontmatter for metadata
- ✅ Include code examples in fenced blocks with language tags
- ✅ Use tables for structured information
- ✅ Provide clear, actionable examples
- ✅ Document all configuration options
- ✅ Use descriptive headers (##, ###)
- ⚠️ Use emoji sparingly (primarily in hookify plugin)
- ❌ Don't use absolute paths
- ❌ Don't include personal credentials/tokens

**Example:**
```markdown
### Installation

Install from marketplace:

```bash
/plugin install plugin-name@claude-code-marketplace
```

Or for development:

```bash
cc --plugin-dir /path/to/plugin-name
```
\```

### Code Comment Standards

- **Python hooks:** Include docstrings
- **Shell scripts:** Include header comments
- **JSON files:** Include description fields
- **TypeScript:** JSDoc comments for public APIs

---

## Testing and Validation

### Hook Validation

**Utility scripts** (in `plugin-dev` plugin):

```bash
# Validate hooks.json structure
./validate-hook-schema.sh hooks/hooks.json

# Test hooks before deployment
./test-hook.sh my-hook.sh test-input.json

# Lint hook scripts for best practices
./hook-linter.sh my-hook.sh
```

### Agent Validation

```bash
# Validate agent structure
./validate-agent.sh agents/my-agent.md
```

### Manual Testing

```bash
# Test plugin locally
cc --plugin-dir /path/to/plugin

# Debug mode
claude --debug

# Test specific command
/plugin-name:command-name
```

### Integration Testing

1. **Test in DevContainer** - Isolated environment
2. **Test with real projects** - Use on actual codebases
3. **Test hooks** - Verify hook triggering and behavior
4. **Test MCP integration** - Verify external service connections

---

## Security Guidelines

### Security Policy

- **Report via:** HackerOne (https://hackerone.com/anthropic-vdp)
- **File:** `SECURITY.md` contains full policy
- **Priority:** Security is Anthropic's top priority

### Security Best Practices

#### Hook Development

✅ **Do:**
- Validate all inputs
- Use timeouts (30s recommended)
- Sanitize command arguments
- Use allowlists, not denylists
- Follow principle of least privilege
- Use HTTPS/WSS for remote connections

❌ **Don't:**
- Execute unsanitized user input
- Use shell=True without validation
- Trust external data without validation
- Hardcode credentials
- Use eval() or exec() on user input

#### MCP Integration

✅ **Do:**
- Use environment variables for credentials
- Implement OAuth for sensitive services
- Use HTTPS for all remote connections
- Validate MCP tool responses
- Set appropriate timeouts

❌ **Don't:**
- Hardcode API keys
- Use HTTP for sensitive data
- Trust MCP responses without validation
- Expose credentials in logs

#### File Operations

✅ **Do:**
- Validate file paths
- Check file existence before operations
- Use relative paths with `${CLAUDE_PLUGIN_ROOT}`
- Sanitize filenames

❌ **Don't:**
- Allow path traversal (../)
- Write to arbitrary locations
- Trust user-provided paths without validation
- Execute files without validation

### Common Vulnerabilities to Avoid

Based on security-guidance plugin patterns:

1. **Command Injection**
   ```python
   # ❌ BAD
   os.system(f"git commit -m {user_input}")

   # ✅ GOOD
   subprocess.run(["git", "commit", "-m", user_input], check=True)
   ```

2. **Path Traversal**
   ```python
   # ❌ BAD
   open(user_path, 'r')

   # ✅ GOOD
   safe_path = os.path.normpath(user_path)
   if safe_path.startswith(ALLOWED_DIR):
       open(safe_path, 'r')
   ```

3. **XSS (in generated HTML/templates)**
   ```javascript
   // ❌ BAD
   innerHTML = user_input

   // ✅ GOOD
   textContent = user_input
   ```

4. **SQL Injection**
   ```python
   # ❌ BAD
   cursor.execute(f"SELECT * FROM users WHERE name = '{name}'")

   # ✅ GOOD
   cursor.execute("SELECT * FROM users WHERE name = ?", (name,))
   ```

---

## Common Patterns

### Multi-Agent Patterns

Several plugins use **parallel agent execution**:

**feature-dev plugin:**
```
Phase 1: Exploration
├── Agent 1: Codebase Explorer (parallel)
├── Agent 2: Dependency Analyzer (parallel)
└── Agent 3: Test Analyzer (parallel)

Phase 2: Design
└── Agent: Code Architect (sequential)

Phase 3: Review
└── Agent: Code Reviewer (sequential)
```

**code-review plugin:**
```
Parallel Review (4 agents):
├── Type Safety Reviewer (confidence scoring)
├── Error Handling Reviewer (confidence scoring)
├── Code Quality Reviewer (confidence scoring)
└── Security Reviewer (confidence scoring)

Aggregation:
└── Filter results by confidence threshold
```

### Hook Patterns

#### 1. Security Validation (PreToolUse)

```json
{
  "PreToolUse": [{
    "matcher": "Edit|Write",
    "hooks": [{
      "type": "command",
      "command": "python3 ${CLAUDE_PLUGIN_ROOT}/hooks/security_check.py"
    }]
  }]
}
```

#### 2. Context Loading (SessionStart)

```json
{
  "SessionStart": [{
    "hooks": [{
      "type": "command",
      "command": "bash ${CLAUDE_PLUGIN_ROOT}/hooks/load_context.sh"
    }]
  }]
}
```

#### 3. Loop Prevention (Stop)

```json
{
  "Stop": [{
    "hooks": [{
      "type": "prompt",
      "prompt": "Should we continue with another iteration? Check if user wants to exit or continue looping."
    }]
  }]
}
```

### Skill Patterns

#### Auto-Activation

Skills activate based on **description matching**:

```markdown
---
name: Frontend Design
description: |
  This skill should be used when creating UI components,
  designing user interfaces, implementing frontend features,
  or when the user mentions "design", "UI", "UX", "frontend".
---
```

**Trigger phrases** should be:
- Specific and descriptive
- Include common user phrases
- Cover variations of the concept

#### Progressive Disclosure

```
skills/hook-development/
├── SKILL.md                    # ~1,600 words - Core API reference
├── references/
│   ├── patterns.md             # ~2,000 words - Common patterns
│   ├── advanced.md             # ~2,500 words - Advanced techniques
│   └── migration.md            # ~1,800 words - Migration guide
├── examples/
│   ├── validate-write.py       # Working example
│   ├── validate-bash.sh        # Working example
│   └── load-context.sh         # Working example
└── scripts/
    ├── validate-hook-schema.sh # Utility
    ├── test-hook.sh            # Utility
    └── hook-linter.sh          # Utility
```

### Command Patterns

#### Dynamic Context Injection

```markdown
---
allowed-tools: Bash(git:*)
---

## Context

- Current branch: !`git branch --show-current`
- Git status: !`git status --short`
- Recent commits: !`git log --oneline -5`

## Your task

Create a pull request for the current branch...
```

The `!`command`` syntax executes the command and injects output into context.

#### Argument Handling

```markdown
## Your task

Review the file at $0 and check for $1 issues.

Arguments provided:
- File: $ARGUMENTS[0]
- Issue type: $ARGUMENTS[1]
- All arguments: $ARGUMENTS
```

Usage: `/plugin:command path/to/file.js security`

---

## Key Conventions for AI Assistants

### When Working in This Repository

1. **Plugin Development**
   - Always use standard plugin structure
   - Include `plugin.json` manifest
   - Use `${CLAUDE_PLUGIN_ROOT}` for all paths
   - Follow auto-discovery conventions
   - Test locally before committing

2. **Command Creation**
   - Use kebab-case filenames
   - Include YAML frontmatter
   - Use `!`command`` for dynamic context
   - Specify `allowed-tools` when restricting
   - Document arguments clearly

3. **Agent Creation**
   - Include `<example>` blocks in description
   - Choose appropriate model (haiku/sonnet/opus)
   - Limit tools to minimum required
   - Write clear, focused system prompts
   - Consider using `/plugin-dev:create-plugin` for assistance

4. **Skill Development**
   - Write strong trigger descriptions
   - Use progressive disclosure (SKILL.md → references → examples)
   - Keep core SKILL.md focused (~1,500-2,000 words)
   - Include working examples
   - Provide utility scripts when helpful

5. **Hook Development**
   - Prefer prompt-based hooks for complex logic
   - Use command hooks for deterministic validation
   - Always include timeouts (30s recommended)
   - Validate inputs thoroughly
   - Use `${CLAUDE_PLUGIN_ROOT}` for scripts

6. **Documentation**
   - Follow standard README structure
   - Include usage examples
   - Document all configuration options
   - Provide troubleshooting guidance
   - Keep descriptions clear and actionable

7. **Git Workflow**
   - Use conventional commit messages
   - Create feature branches (not main)
   - Include session URL in commit footer
   - Test before pushing
   - Use `gh pr create` for PRs

8. **Security**
   - Never hardcode credentials
   - Validate all inputs
   - Sanitize command arguments
   - Use parameterized queries for SQL
   - Escape user input in HTML/templates
   - Follow OWASP top 10 guidelines

9. **Testing**
   - Test plugins locally with `--plugin-dir`
   - Validate hooks with utility scripts
   - Test in DevContainer when possible
   - Verify MCP integrations
   - Check for edge cases

10. **Code Quality**
    - Follow TypeScript/JavaScript best practices
    - Use ESLint and Prettier
    - Include error handling
    - Write clear comments
    - Keep functions focused and small

### Common Mistakes to Avoid

❌ **Using absolute paths:**
```bash
/home/user/.claude-code/plugins/my-plugin/script.sh
```

✅ **Use plugin root variable:**
```bash
${CLAUDE_PLUGIN_ROOT}/script.sh
```

---

❌ **Missing plugin.json:**
```
my-plugin/
└── commands/
    └── my-command.md
```

✅ **Include manifest:**
```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── commands/
    └── my-command.md
```

---

❌ **Weak skill triggers:**
```yaml
description: This is a useful skill for coding.
```

✅ **Strong, specific triggers:**
```yaml
description: |
  This skill should be used when implementing authentication,
  handling user login, managing sessions, or when the user
  mentions "auth", "login", "security", or "permissions".
```

---

❌ **Unsafe command execution:**
```python
os.system(f"rm {user_file}")
```

✅ **Safe command execution:**
```python
if validate_path(user_file):
    subprocess.run(["rm", user_file], check=True)
```

---

❌ **Missing hook timeouts:**
```json
{
  "hooks": [{
    "type": "command",
    "command": "python3 script.py"
  }]
}
```

✅ **Include timeouts:**
```json
{
  "hooks": [{
    "type": "command",
    "command": "python3 script.py",
    "timeout": 30
  }]
}
```

### Quick Reference

| Task | Tool/Command | Example |
|------|--------------|---------|
| Create plugin | `/plugin-dev:create-plugin` | `/plugin-dev:create-plugin Database migration helper` |
| Install plugin | `/plugin install` | `/plugin install code-review@claude-code-marketplace` |
| Test plugin | `cc --plugin-dir` | `cc --plugin-dir ./my-plugin` |
| Validate hooks | `validate-hook-schema.sh` | `./validate-hook-schema.sh hooks/hooks.json` |
| Validate agent | `validate-agent.sh` | `./validate-agent.sh agents/my-agent.md` |
| Debug mode | `claude --debug` | `claude --debug` |
| Create PR | `gh pr create` | `gh pr create --title "Add feature" --body "Description"` |
| Mention Claude | @claude in GitHub | @claude review this PR for security issues |

---

## Additional Resources

- **Official Docs:** https://code.claude.com/docs/en/overview
- **Setup Guide:** https://code.claude.com/docs/en/setup
- **Data Usage:** https://code.claude.com/docs/en/data-usage
- **Discord:** https://anthropic.com/discord
- **HackerOne:** https://hackerone.com/anthropic-vdp
- **GitHub Issues:** https://github.com/anthropics/claude-code/issues

---

## Maintenance

This document should be updated when:
- New plugins are added to the marketplace
- Plugin architecture changes significantly
- New hook types are introduced
- Development workflows change
- Security guidelines are updated
- New patterns emerge

**To update:** Edit this file and create a PR with changes. Tag @claude for review.

---

**Document Version:** 1.0.0
**Last Updated:** 2026-02-01
**Maintainer:** Claude Code team
**Contact:** support@anthropic.com
