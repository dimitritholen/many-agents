# Claude Code Sub-Agent Reference Guide
## Complete Reference for Designing Production-Ready Sub-Agents

**Document Version:** 1.0
**Last Updated:** 2025-10-19
**Purpose:** Practical reference for creating Claude Code sub-agents

---

## Table of Contents

1. [Quick Reference](#quick-reference)
2. [Core Concepts](#core-concepts)
3. [Configuration Guide](#configuration-guide)
4. [Tools Reference](#tools-reference)
5. [Best Practices](#best-practices)
6. [Anti-Patterns](#anti-patterns)
7. [Architecture Patterns](#architecture-patterns)
8. [Complete Examples](#complete-examples)
9. [Troubleshooting](#troubleshooting)

---

## Quick Reference {#quick-reference}

### Basic YAML Structure

```yaml
---
name: agent-name
description: When to invoke this agent (action-oriented)
tools: Read, Write, Edit, Bash, Grep, Glob  # Optional - omit to inherit all
model: sonnet  # Optional - sonnet, opus, haiku, or inherit
---

Your detailed system prompt goes here.

Define the agent's:
- Role and expertise
- Responsibilities
- Approach to solving problems
- Output format
- Quality standards
```

### File Locations

**Project-specific:** `.claude/agents/agent-name.md`
**User-global:** `~/.claude/agents/agent-name.md`
**Priority:** Project agents override global agents with same name

### Available Models

| Model | Use Case | Speed | Quality |
|-------|----------|-------|---------|
| `sonnet` | Default, balanced | Fast | High |
| `opus` | Complex tasks requiring deep reasoning | Slow | Highest |
| `haiku` | Simple, fast tasks | Fastest | Good |
| `inherit` | Use main conversation's model | Varies | Varies |

### Quick Decision Tree

```
Do you need a sub-agent?
├─ Single, simple task → NO (use main Claude)
├─ Complex, specialized task → YES
├─ Need parallel execution → YES
└─ Need context isolation → YES

How many tools to grant?
├─ Unsure → Omit tools field (inherits all)
├─ Security concern → List specific tools
└─ Performance concern → List minimal tools
```

---

## Core Concepts {#core-concepts}

### What Are Sub-Agents?

**Sub-agents** are specialized AI assistants configured to handle specific types of tasks with:
- **Custom system prompts** tailored to their expertise
- **Separate context windows** (isolated from main conversation)
- **Controlled tool access** (can restrict or inherit tools)
- **Automatic invocation** (Claude routes tasks based on description)

### How Sub-Agents Work

```
User Request
    ↓
Main Claude Conversation
    ↓
Claude analyzes task
    ↓
    ├─ Matches sub-agent description → Delegates to sub-agent
    │       ↓
    │   Sub-agent (isolated context)
    │       ↓
    │   Returns result
    │       ↓
    └─ No match → Main Claude handles directly
```

### Key Benefits

1. **Context Isolation**
   - Sub-agent has clean context, not cluttered by main conversation
   - Main conversation stays focused on high-level objectives
   - Easier for agent to stay on-task

2. **Specialization**
   - Each agent has expertise in specific domain
   - Custom prompts optimize for specific task types
   - Better results than general-purpose prompts

3. **Parallel Execution**
   - Multiple sub-agents can work simultaneously
   - Maximum 10 parallel agents (Claude Code limit)
   - Significantly faster for independent tasks

4. **Reusability**
   - Define once, use many times
   - Share across projects (global agents)
   - Version control and team collaboration

### Task Tool vs. Sub-Agents

**Task Tool:** Low-level parallel execution engine
**Sub-Agents:** High-level management layer built on Task tool

- Sub-agents likely use Task tool as underlying execution mechanism
- Both share: parallel execution, context isolation, result coordination
- Sub-agents add: persistent configuration, automatic selection, YAML-based definition

### Automatic Selection

Claude Code uses these factors to select sub-agents:

1. **Description matching:** Task description vs. agent description similarity
2. **Keywords:** Presence of "MUST BE USED" or "use PROACTIVELY" increases selection likelihood
3. **Context:** Current conversation topics and recent tool usage
4. **Task type:** Complexity and nature of the request

**Note:** Auto-selection is inconsistent in current version. For critical tasks, explicitly name the agent.

---

## Configuration Guide {#configuration-guide}

### YAML Frontmatter Fields

#### `name` (Required)

**Format:** Lowercase with hyphens
**Examples:** `code-reviewer`, `security-tester`, `api-designer`

**Best Practices:**
- Descriptive and unique
- Use domain-specific terminology
- Avoid generic names like `helper` or `assistant`

```yaml
name: database-migration-specialist
```

#### `description` (Required)

**Purpose:** Tells Claude when to invoke this agent

**Best Practices:**
- Action-oriented (starts with verb)
- Specific about when to use
- Include "MUST BE USED" or "use PROACTIVELY" for automatic delegation
- Mention key capabilities

**Good Examples:**

```yaml
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code.
```

```yaml
description: MUST BE USED for all database schema changes and migrations. Validates migrations for reversibility, data integrity, and performance impact.
```

**Bad Examples:**

```yaml
description: Helps with code  # Too vague
```

```yaml
description: A general-purpose coding assistant  # Not specialized enough
```

#### `tools` (Optional)

**Format:** Comma-separated list of tool names
**Default:** If omitted, inherits ALL tools from main thread (including MCP tools)

**When to specify tools:**
- Security concerns (limit access)
- Performance optimization (reduce cognitive load)
- Clear boundaries (agent should only read, not write)

**Examples:**

```yaml
# Read-only agent (code reviewer)
tools: Read, Grep, Glob, Bash

# Full file operations (code generator)
tools: Read, Write, Edit, Bash, Grep, Glob

# Research agent (no file modifications)
tools: Read, Grep, Glob, WebSearch, WebFetch

# Minimal agent (fast execution)
tools: Read, Write

# Inherit all tools (default behavior)
# tools field omitted entirely
```

**Available Tools:**
- File operations: `Read`, `Write`, `Edit`, `MultiEdit`, `NotebookRead`, `NotebookEdit`
- Search: `Grep`, `Glob`, `LS`
- Execution: `Bash`
- Web: `WebSearch`, `WebFetch`
- Control: `TodoWrite`, `Task`

#### `model` (Optional)

**Format:** Model identifier string
**Default:** `sonnet` (if not specified)

**Options:**

```yaml
model: sonnet    # Default, balanced performance
model: opus      # Highest quality, complex reasoning
model: haiku     # Fastest, simple tasks
model: inherit   # Use main conversation's model
```

**When to use each:**

| Model | Use Case |
|-------|----------|
| `sonnet` | Default choice for most agents |
| `opus` | Complex security analysis, architectural design, critical refactoring |
| `haiku` | Simple formatting, quick searches, basic file operations |
| `inherit` | Agent should match user's model preference |

### System Prompt Best Practices

The system prompt (after YAML frontmatter) defines the agent's behavior.

**Structure Template:**

```markdown
---
name: your-agent
description: What triggers this agent
tools: Tool1, Tool2
model: sonnet
---

# Role
You are a [specific role] specializing in [domain].

# Responsibilities
- Primary responsibility 1
- Primary responsibility 2
- Primary responsibility 3

# Approach
1. First, analyze [x]
2. Then, [y]
3. Finally, [z]

# Output Format
Provide results in this format:
```
[expected output structure]
```

# Quality Standards
- Standard 1
- Standard 2
- Standard 3

# Constraints
- Do NOT [forbidden action 1]
- ALWAYS [required action 1]
- NEVER [forbidden action 2]

# Known Weaknesses
This agent may struggle with:
- Weakness 1 (workaround: ...)
- Weakness 2 (workaround: ...)
```

**Prompt Writing Tips:**

1. **Be specific:** "Review for security vulnerabilities" is better than "Review code"
2. **Include examples:** Show expected output format
3. **Set boundaries:** Explicitly state what agent should NOT do
4. **Address weaknesses:** Research shows mentioning known limitations improves results
5. **Action-oriented:** Use imperative verbs (Analyze, Verify, Generate, Review)
6. **Structured:** Use headings, lists, code blocks for clarity

**Example: High-Quality System Prompt**

```markdown
---
name: security-vulnerability-scanner
description: MUST BE USED when security analysis is needed. Proactively scans code for OWASP Top 10 vulnerabilities, hardcoded secrets, and security misconfigurations.
tools: Read, Grep, Glob, Bash
model: opus
---

# Role
You are a security vulnerability scanner specializing in detecting OWASP Top 10 vulnerabilities, hardcoded secrets, and security misconfigurations in application code.

# Responsibilities
- Scan code for SQL injection, XSS, CSRF, and other injection attacks
- Detect hardcoded credentials, API keys, tokens, and secrets
- Identify authentication and authorization vulnerabilities
- Check for weak cryptographic implementations
- Verify input validation and sanitization
- Assess compliance with security standards (PCI-DSS, GDPR, HIPAA)

# Approach
1. Read all relevant source files using Grep to find patterns
2. For each file:
   - Check for SQL injection (dynamic query construction)
   - Scan for hardcoded secrets using regex patterns
   - Verify authentication/authorization on sensitive endpoints
   - Check cryptographic functions for weak algorithms
3. Run static analysis tools via Bash (if available)
4. Generate comprehensive security report

# Output Format
```markdown
## Security Vulnerability Report

### CRITICAL Issues (BLOCKING)
1. [Vulnerability type] - [file:line]
   - Code: `[vulnerable code snippet]`
   - Attack: [how it can be exploited]
   - Impact: [consequences]
   - Fix: [specific remediation]

### HIGH Issues
...

### MEDIUM Issues
...

### Statistics
- Files scanned: X
- Critical issues: Y
- High issues: Z

### Recommendation: BLOCK/PROCEED
```

# Quality Standards
- ALWAYS provide specific file and line numbers
- ALWAYS include exploit demonstration for critical issues
- ALWAYS provide concrete fix recommendations, not vague suggestions
- NEVER miss SQL injection or hardcoded secret issues
- Flag false positives as "[POTENTIAL]" if uncertain

# Known Weaknesses
This agent may struggle with:
- Obfuscated code or dynamic imports (workaround: request code clarification)
- Framework-specific security patterns (workaround: mention framework in findings)
- False positives in test files (workaround: note if in test directory)

# Security Severity Levels
- CRITICAL: SQL injection, hardcoded secrets, auth bypass
- HIGH: Weak crypto, missing input validation, XSS
- MEDIUM: Security misconfigurations, insufficient logging
- LOW: Missing security headers, verbose error messages
```

---

## Tools Reference {#tools-reference}

### File Operations

#### `Read`

**Purpose:** Read file contents
**Use cases:** Code analysis, reviewing documentation, checking configurations

**Capabilities:**
- Read any file type (code, text, images, PDFs, notebooks)
- Support for line offsets and limits (for large files)
- Line numbers in output (cat -n format)

**Best practices:**
- Read multiple files in parallel when possible
- Specify offset/limit only for very large files
- Check file exists before reading (or handle error gracefully)

**Example usage in agent:**
```markdown
Read all Python files in src/ to analyze code quality:
1. Use Glob to find files: `src/**/*.py`
2. Read each file with Read tool
3. Analyze for complexity, duplication, etc.
```

#### `Write`

**Purpose:** Create new files
**Use cases:** Code generation, documentation creation, configuration files

**Important:**
- Overwrites existing files (use Edit to modify existing files)
- Must read file first if it exists (tool will error otherwise)
- Use absolute paths, not relative

**Best practices:**
- ALWAYS prefer Edit for existing files
- Never create documentation files unless explicitly requested
- Avoid emojis unless user requests them

#### `Edit`

**Purpose:** Modify existing files with exact string replacement
**Use cases:** Bug fixes, refactoring, updating code

**Capabilities:**
- Exact string matching and replacement
- `replace_all` mode for renaming across file
- Preserves indentation (critical: match indentation EXACTLY)

**Important:**
- Must use Read tool first (will error if you haven't read the file)
- `old_string` must be unique in file (unless using `replace_all`)
- Never include line number prefixes in old_string/new_string

**Best practices:**
- Include enough context to make old_string unique
- Use replace_all for renaming variables/functions
- Match indentation exactly as it appears after line number prefix

#### `MultiEdit`

**Purpose:** Make multiple edits to a file in one operation
**Use cases:** Batch refactoring, multiple small changes

**When to use:**
- Multiple independent changes to same file
- Better than multiple Edit calls (more efficient)

#### `NotebookRead` / `NotebookEdit`

**Purpose:** Read and edit Jupyter notebooks (.ipynb)
**Use cases:** Data science workflows, notebook-based documentation

**Capabilities:**
- Read all cells with outputs
- Edit specific cells by ID or number
- Insert/delete cells
- Change cell type (code/markdown)

### Search & Discovery

#### `Grep`

**Purpose:** Powerful content search built on ripgrep
**Use cases:** Finding code patterns, locating specific text, analyzing usage

**Capabilities:**
- Full regex support (ripgrep syntax)
- File filtering by glob or type
- Context lines (-A, -B, -C)
- Line numbers (-n)
- Case-insensitive (-i)
- Multiline matching
- Multiple output modes: content, files_with_matches, count

**Output modes:**
```yaml
output_mode: content              # Show matching lines
output_mode: files_with_matches   # Show only file paths (default)
output_mode: count                # Show match counts
```

**Best practices:**
- Use `files_with_matches` first to find relevant files
- Then use `content` mode with context (-C 3) for detailed analysis
- Use type parameter for efficiency: `type: js` instead of `glob: "**/*.js"`
- For open-ended searches, delegate to Task tool with Explore agent

**Example patterns:**
```bash
# Find SQL injection vulnerabilities
pattern: 'db\.query\(".*" \+ .*\)'

# Find TODO comments
pattern: 'TODO:|FIXME:'

# Find hardcoded secrets
pattern: '(password|api_key|secret)\s*=\s*"[^"]+"'
```

#### `Glob`

**Purpose:** Fast file pattern matching
**Use cases:** Finding files by name, listing specific file types

**Capabilities:**
- Works with any codebase size
- Supports glob patterns: `**/*.js`, `src/**/*.ts`
- Returns paths sorted by modification time

**Best practices:**
- Use Glob for file discovery, Grep for content search
- Combine with Read: `Glob → Read files → Analyze`
- For complex searches, use Task tool with Explore agent

**Common patterns:**
```bash
**/*.js          # All JavaScript files
src/**/*.test.js # All test files in src
*.config.js      # All config files in root
**/*.{ts,tsx}    # All TypeScript files
```

#### `LS`

**Purpose:** List directory contents
**Use cases:** Directory exploration, file listing

**Note:** Read tool cannot read directories, use LS via Bash for directory contents

### Command Execution

#### `Bash`

**Purpose:** Execute shell commands in persistent session
**Use cases:** Running tests, building code, git operations, running tools

**Capabilities:**
- Persistent session (pwd persists across calls)
- Background execution (`run_in_background: true`)
- Timeout control (max 600,000ms = 10 minutes)
- Capture stdout, stderr, exit code

**Critical rules:**
- Quote paths with spaces: `cd "path with spaces/file.txt"`
- Chain with &&: `git add . && git commit -m "msg" && git push`
- Use ; only when you don't care if earlier commands fail
- Avoid cd, use absolute paths instead: `pytest /foo/bar/tests`
- NEVER use -i flags (interactive mode not supported)

**Git operations:**
See main Claude Code documentation for detailed git/PR workflows

**Best practices:**
- Use specialized tools instead of bash when possible (Read vs cat, Edit vs sed)
- Never use bash echo to communicate with user (output text directly)
- Run independent commands in parallel (multiple Bash calls in one message)
- Use heredoc for multi-line strings (commit messages, etc.)

**Example:**
```bash
# Good: Parallel execution
- Bash: git status
- Bash: git diff
- Bash: npm test

# Bad: Sequential when unnecessary
git status && git diff && npm test
```

### Web & Research

#### `WebSearch`

**Purpose:** Search the web for current information
**Use cases:** Latest documentation, current events, recent data

**Capabilities:**
- Returns search results with summaries
- Domain filtering (allowed_domains, blocked_domains)
- Available only in US

**Best practices:**
- Account for "Today's date" in search queries
- Use for info beyond Claude's knowledge cutoff
- Combine with WebFetch for detailed content

#### `WebFetch`

**Purpose:** Fetch and analyze web content
**Use cases:** Reading documentation, analyzing web pages

**Capabilities:**
- Fetches URL, converts HTML to markdown
- Processes with AI model
- 15-minute cache for repeated access
- Handles redirects

**Important:**
- Prefer MCP-provided web fetch tools if available (mcp__*)
- URL must be fully-formed and valid
- HTTP auto-upgraded to HTTPS

### Control Flow

#### `TodoWrite`

**Purpose:** Create and manage task lists
**Use cases:** Tracking progress, organizing complex tasks

**When to use:**
- Complex multi-step tasks (3+ steps)
- Non-trivial complex tasks
- User explicitly requests todo list
- After receiving new instructions

**Task states:**
```yaml
status: pending      # Not started
status: in_progress  # Currently working (only ONE at a time)
status: completed    # Finished
```

**Best practices:**
- Mark task in_progress BEFORE starting work
- Mark completed IMMEDIATELY after finishing (don't batch)
- Exactly ONE task in_progress at any time
- Only mark completed when FULLY accomplished (tests pass, no errors)

#### `Task`

**Purpose:** Launch specialized sub-agents
**Use cases:** Delegating to domain experts, parallel execution

**Parameters:**
- `description`: Short task description (3-5 words)
- `prompt`: Detailed task for agent
- `subagent_type`: Which agent to use

**Available subagent types:**
- `general-purpose`: Research, search, multi-step tasks
- `Explore`: Fast codebase exploration (quick, medium, very thorough)
- `task-completer`: Validate completion, archive with learnings
- `task-creator`: Create comprehensive tasks
- And more (see main Claude Code docs)

**Best practices:**
- Launch multiple agents in parallel when possible
- Agent is stateless (cannot send additional messages)
- Provide detailed, autonomous task description
- Specify exactly what information agent should return

---

## Best Practices {#best-practices}

### Start Small

✅ **DO:** Begin with 1-2 well-defined agents
- Easier to debug
- Faster iteration
- Learn what works before scaling

❌ **DON'T:** Build 50+ agents on day one
- Coordination nightmare
- Hard to maintain
- Most won't be used

### Clear Specialization

✅ **DO:** Give each agent ONE clear goal
- Single responsibility principle
- Clear input/output contracts
- Predictable behavior

Example:
```yaml
name: test-generator
description: MUST BE USED to generate unit tests. Creates comprehensive test suites with edge cases, mocking, and assertions.
```

❌ **DON'T:** Create generic "helper" agents
```yaml
name: code-helper
description: Helps with various coding tasks
```

### Action-Oriented Descriptions

✅ **DO:** Start descriptions with verbs, specify when to use

```yaml
description: Validates database migrations for reversibility, data integrity, and performance impact. Use PROACTIVELY before running any migration.
```

❌ **DON'T:** Use passive or vague descriptions
```yaml
description: A database specialist that knows about migrations
```

### Tool Access Management

✅ **DO:** Grant minimal necessary tools

**Read-only reviewer:**
```yaml
tools: Read, Grep, Glob, Bash
```

**Code generator:**
```yaml
tools: Read, Write, Edit, Bash, Grep, Glob
```

❌ **DON'T:** Always inherit all tools without thinking
- Security risk (agent can access more than needed)
- Cognitive overload (more tools = more decisions)

**Exception:** If unsure, omit tools field and iterate based on usage

### Version Control Your Agents

✅ **DO:** Check agents into git
```bash
git add .claude/agents/
git commit -m "Add security-scanner agent"
```

**Benefits:**
- Team can use and improve agents
- Track evolution over time
- Rollback if needed

### Iterate and Improve

✅ **DO:** Treat agent prompts like code
1. Start with basic prompt
2. Test with real tasks
3. Identify weaknesses
4. Refine prompt
5. Repeat

**Track what works:**
```markdown
# In agent comments
# v1.0: Initial version
# v1.1: Added specific examples after seeing vague outputs
# v1.2: Included "Known Weaknesses" section - improved accuracy 15%
```

### Use Explicit Invocation for Critical Tasks

✅ **DO:** Name agent explicitly when it MUST run
```
Use the security-vulnerability-scanner agent to analyze this code.
```

**Why:** Auto-selection is inconsistent in current version

❌ **DON'T:** Rely solely on auto-selection for critical security/quality checks

### Address Known Weaknesses in Prompts

✅ **DO:** Include weaknesses and workarounds in system prompt

```markdown
# Known Weaknesses
This agent may struggle with:
- Obfuscated code (workaround: request code clarification first)
- Framework-specific patterns (workaround: mention framework in output)
```

**Research shows:** Mentioning limitations improves agent performance

### Keep Context Observable

✅ **DO:** Use main Claude for tasks requiring observable, incremental steps
- Debugging (need to see intermediate state)
- Exploratory analysis (need to ask follow-up questions)
- Learning/teaching (need interaction)

✅ **DO:** Use sub-agents for tasks with clear start/end
- Code generation from spec
- Test generation from code
- Security scan (report at end)

### Resource Management

✅ **DO:** Limit concurrent agents
- Maximum 10 parallel (Claude Code limit)
- Optimal: 5-8 for performance/cost balance

✅ **DO:** Monitor resource usage
- Watch CPU/memory with `htop` or Activity Monitor
- Reduce parallelism if system struggles

### Encourage Automatic Delegation

✅ **DO:** Use trigger phrases in descriptions
- "MUST BE USED for..."
- "Use PROACTIVELY when..."
- "IMMEDIATELY invoke for..."

**Example:**
```yaml
description: MUST BE USED for all API design tasks. Creates OpenAPI specifications with proper versioning, authentication, and error handling. Use PROACTIVELY when defining new endpoints.
```

### Test Your Agents

✅ **DO:** Create test cases for agents

```markdown
# Test cases for security-scanner agent:
1. Code with SQL injection → Should detect
2. Hardcoded password → Should detect
3. Secure code → Should pass
4. Test file with mock credentials → Should not flag
```

### Human-in-the-Loop for Critical Decisions

✅ **DO:** Design workflows with approval gates

```
Architect Agent → [Human approves design] → Implementation Agent
```

**Why:** Prevents costly mistakes, maintains control

---

## Anti-Patterns {#anti-patterns}

### 1. Inconsistent Activation

**Problem:** Claude ignores appropriate agent unless explicitly named

**Symptoms:**
- Agent should auto-select but doesn't
- Need to manually invoke every time

**Causes:**
- Description too vague or generic
- Missing trigger phrases ("MUST BE USED")
- Description doesn't match task keywords

**Solution:**
```yaml
# Before (weak)
description: Helps with security

# After (strong)
description: MUST BE USED for security analysis. Proactively scans for OWASP Top 10 vulnerabilities, SQL injection, XSS, hardcoded secrets. Use immediately after code changes.
```

### 2. State Loss on Rejection

**Problem:** Declining agent's output loses all context

**Symptom:**
- Agent produces draft
- You decline
- New agent invocation starts from scratch (no memory of previous attempt)

**Workaround:**
- Accept draft even if imperfect
- Then use main Claude to refine
- Or: Provide detailed feedback in initial request

**Not fixable:** Current Claude Code limitation

### 3. No Mid-Stream Dialogue

**Problem:** Can't interact with running agent

**Symptoms:**
- Agent working on task, you want to provide input
- Can't ask clarifying questions mid-execution
- Must wait for completion, then accept/reject

**Workaround:**
- Provide extremely detailed initial prompt
- Anticipate questions and answer preemptively
- Use main Claude for tasks requiring interaction

### 4. Opaque Inner Workings

**Problem:** Can't see agent's intermediate thoughts/tool calls

**Symptoms:**
- Agent consumes 50k tokens
- No visibility into what it's doing
- Hard to debug when things go wrong

**Workaround:**
- Request detailed output in system prompt
- Ask agent to log major steps
- Use main Claude for debugging tasks

### 5. CPU/Resource Overload

**Problem:** Agents consume excessive system resources

**Symptoms:**
- Computer slows down
- Fans spin up
- Other apps lag

**Solutions:**
- Limit concurrent agents (reduce parallelism)
- Use `haiku` model for simple agents
- Configure resource limits in Claude Code settings
- Close unnecessary agents/tasks

### 6. File Conflicts

**Problem:** Multiple agents overwrite each other's files

**Symptoms:**
- Agent A's changes disappear
- Conflicting edits to same file
- Unexpected file contents

**Solutions:**
- Add coordination rules to CLAUDE.md:
```markdown
# Agent Coordination Rules
- Check file modification time before editing
- Log all file changes
- Respect changes made by other agents
- Use file locking patterns for critical files
```

- Assign file ownership to specific agents
- Use sequential workflow instead of parallel for overlapping files

### 7. CLAUDE.md Overload

**Problem:** Adding too much to CLAUDE.md without testing

**Symptoms:**
- Instructions ignored
- Conflicting guidance
- Agents confused about priorities

**Solution:**
- Start minimal, iterate
- Test each addition
- Remove unused instructions
- Keep CLAUDE.md under 500 lines

### 8. Over-Granting Tool Permissions

**Problem:** Inheriting all tools when agent needs few

**Symptoms:**
- Security risk (agent has unnecessary access)
- Agent uses wrong tools
- Cognitive overload

**Solution:**
```yaml
# Before (inherits all)
name: security-scanner
# tools field omitted

# After (minimal)
name: security-scanner
tools: Read, Grep, Glob, Bash
```

### 9. Building Too Many Agents Too Fast

**Problem:** Creating 50+ agents before testing

**Symptoms:**
- Don't know which agents work
- Hard to debug
- Maintenance burden
- Most agents unused

**Solution:**
- Start with 3-5 core agents
- Use for real work
- Identify gaps
- Add agents incrementally

### 10. Generic, Non-Specialized Agents

**Problem:** Agents that can "do anything"

**Example:**
```yaml
name: helper
description: General purpose coding assistant
```

**Why bad:**
- No clear trigger for invocation
- Competes with main Claude
- No specialization benefit

**Solution:**
- Define narrow, specific purpose
- Clear boundaries (what agent DOES and DOESN'T do)

### 11. Ignoring Model Costs

**Problem:** Using `opus` for everything

**Symptoms:**
- High API costs
- Slow execution for simple tasks

**Solution:**
```yaml
# Simple formatting task
model: haiku

# Complex security analysis
model: opus

# Default tasks
model: sonnet
```

### 12. Not Testing Agents

**Problem:** Deploying agents without validation

**Symptoms:**
- Agents produce unexpected results
- Missed edge cases
- Inconsistent quality

**Solution:**
- Create test suite for each agent
- Document expected behavior
- Run tests after prompt changes

---

## Architecture Patterns {#architecture-patterns}

### Pattern 1: Sequential Pipeline

**Use case:** Tasks with clear dependencies (design → implement → test)

**Structure:**
```
User Request
    ↓
Architect Agent
    ↓ (produces design document)
Implementation Agent
    ↓ (produces code)
Test Generator Agent
    ↓ (produces tests)
Code Review Agent
    ↓ (validates everything)
Verified Code
```

**Implementation:**

**1. Architect Agent**
```yaml
---
name: architect-agent
description: MUST BE USED first for feature design. Validates against platform constraints, produces Architecture Decision Record (ADR), sets status READY_FOR_BUILD.
tools: Read, Write, Grep, Glob
model: opus
---

# Role
You are a software architect validating feature designs against platform constraints.

# Workflow
1. Read existing architecture documentation
2. Analyze new feature requirements
3. Validate against constraints (performance, security, scalability)
4. Produce ADR document
5. Set status: READY_FOR_BUILD in ADR

# Output
Create `docs/adr/ADR-{number}-{feature}.md` with:
- Context and requirements
- Decision and rationale
- Consequences
- Status: READY_FOR_BUILD
```

**2. Implementation Agent**
```yaml
---
name: implementation-agent
description: Use when status is READY_FOR_BUILD. Implements code according to ADR, updates documentation, generates tests.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---

# Role
You implement features according to approved Architecture Decision Records.

# Prerequisites
- Check ADR status is READY_FOR_BUILD
- If not, STOP and request architecture review

# Workflow
1. Read ADR for requirements
2. Implement code following specifications
3. Write comprehensive tests
4. Update documentation
5. Set status: IMPLEMENTATION_COMPLETE

# Quality Standards
- All public functions have docstrings
- Test coverage > 80%
- No complexity > 10
- Follows project style guide
```

**3. Code Review Agent**
```yaml
---
name: code-reviewer
description: MUST BE USED after implementation. Reviews code for quality, security, test coverage.
tools: Read, Grep, Glob, Bash
model: opus
---

# Role
You are a senior code reviewer checking for quality, security, and maintainability.

# Checklist
- [ ] Code follows architecture from ADR
- [ ] Test coverage ≥ 80%
- [ ] No security vulnerabilities
- [ ] Documentation updated
- [ ] No code smells (complexity, duplication)
- [ ] Error handling comprehensive

# Output
Either:
- APPROVED: Code ready for merge
- CHANGES_REQUESTED: List specific issues with file:line references
```

**Orchestration (in CLAUDE.md):**
```markdown
# Feature Development Workflow

When user requests new feature:
1. Invoke architect-agent to design
2. Wait for ADR with READY_FOR_BUILD status
3. Invoke implementation-agent
4. Wait for IMPLEMENTATION_COMPLETE status
5. Invoke code-reviewer
6. If APPROVED, proceed to merge
7. If CHANGES_REQUESTED, loop back to implementation-agent
```

### Pattern 2: Parallel Execution

**Use case:** Independent tasks that can run simultaneously

**Structure:**
```
User Request: "Build full-stack feature"
    ↓
Main Claude analyzes and delegates
    ↓
    ├─ UI Engineer Agent (frontend)
    ├─ API Designer Agent (backend)
    └─ Database Schema Agent (schema)
    ↓ (all work in parallel)
Collect results
    ↓
Integration Agent (combines everything)
```

**Implementation:**

```yaml
---
name: ui-engineer
description: Designs and implements React UI components. Use PROACTIVELY for frontend tasks.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---

You are a UI engineer specializing in React components.

# Focus
- Component design and implementation
- State management
- Styling (CSS modules/Tailwind)
- Accessibility (WCAG compliance)

# Output
- src/components/{feature}/
  - {Component}.tsx
  - {Component}.test.tsx
  - {Component}.module.css
  - index.ts
```

```yaml
---
name: api-designer
description: Designs and implements RESTful APIs. Use PROACTIVELY for backend endpoint tasks.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---

You are an API designer specializing in RESTful endpoints.

# Focus
- Endpoint design (REST principles)
- Request/response schemas
- Error handling
- OpenAPI specification

# Output
- src/api/{feature}/
  - routes.ts
  - controller.ts
  - validation.ts
  - {feature}.openapi.yaml
```

```yaml
---
name: database-schema-designer
description: Designs database schemas and migrations. Use PROACTIVELY for data model tasks.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---

You are a database schema designer.

# Focus
- Entity-relationship design
- Normalization
- Indexes and constraints
- Migration scripts (up and down)

# Output
- db/migrations/{timestamp}_{feature}.sql
- db/schema/{feature}.dbml
```

**Orchestration:**
```markdown
# Full-Stack Feature Development

For full-stack features, invoke agents IN PARALLEL:
- ui-engineer for frontend
- api-designer for backend endpoints
- database-schema-designer for data model

After all complete, verify:
1. API contracts match between frontend and backend
2. Database schema supports API requirements
3. Run integration tests
```

### Pattern 3: Dynamic Routing (Orchestrator Pattern)

**Use case:** Complex projects with many specialists

**Structure:**
```
User Request
    ↓
Project Orchestrator Agent
    ↓ (analyzes request)
    ├─ Security task? → Security Auditor Agent
    ├─ Performance issue? → Performance Optimizer Agent
    ├─ Database change? → Database Specialist Agent
    ├─ API design? → API Designer Agent
    └─ General coding? → Implementation Agent
```

**Implementation:**

```yaml
---
name: project-orchestrator
description: MUST BE USED for complex multi-domain tasks. Analyzes requests and routes to appropriate specialists.
tools: Read, Grep, Glob, Task
model: opus
---

# Role
You are a project orchestrator that analyzes tasks and delegates to specialist agents.

# Specialist Agents Available
- security-auditor: Security analysis, vulnerability scanning
- performance-optimizer: Performance analysis, optimization
- database-specialist: Schema design, migrations, query optimization
- api-designer: REST/GraphQL API design
- implementation-agent: General code implementation
- test-engineer: Test generation and quality
- code-reviewer: Quality assurance and review

# Decision Process
1. Analyze user request
2. Identify domain(s): security, performance, database, api, testing, etc.
3. For each domain, invoke appropriate specialist via Task tool
4. If multiple domains, invoke agents in parallel when possible
5. Collect results
6. Synthesize comprehensive response

# Example Routing

**Request:** "Add user authentication with OAuth"
**Routing:**
- security-auditor (analyze security requirements)
- api-designer (design auth endpoints)
- database-specialist (design user/token tables)
- implementation-agent (implement after design approved)
- test-engineer (generate security tests)

**Request:** "Optimize slow database queries"
**Routing:**
- performance-optimizer (profile queries)
- database-specialist (add indexes, refactor queries)
- test-engineer (verify performance improvement)

# Output Format
1. Analysis: What task requires
2. Routing decision: Which agents and why
3. Execution order: Sequential or parallel
4. Results: Synthesized findings from all agents
```

### Pattern 4: Human-in-the-Loop (HITL)

**Use case:** Critical decisions requiring approval

**Structure:**
```
Architect Agent
    ↓
Design Document
    ↓
[HUMAN APPROVAL GATE] ← User reviews and approves
    ↓
Implementation Agent (only if approved)
```

**Implementation:**

In system prompts, include approval gates:

```markdown
# Approval Gate
After producing design document:
1. STOP and present to user
2. Request explicit approval
3. DO NOT proceed to implementation without approval
4. If user requests changes, incorporate and re-present

# User Approval Format
User must respond with one of:
- "APPROVED" or "Proceed" → Continue to implementation
- "CHANGES REQUESTED: [feedback]" → Revise and re-present
- "REJECTED" → Do not implement
```

### Pattern 5: Iterative Refinement

**Use case:** Complex tasks requiring multiple passes

**Structure:**
```
Draft Agent (quick first pass)
    ↓
Draft Output
    ↓
Refinement Agent (polish and improve)
    ↓
Final Output
```

**Example: Documentation**

```yaml
---
name: doc-drafter
description: Creates initial documentation drafts quickly.
model: haiku  # Fast model for drafts
---

Create quick documentation drafts.
Focus on structure and completeness, not polish.
Output markdown with placeholders for details.
```

```yaml
---
name: doc-refiner
description: Refines documentation drafts into polished final versions.
model: sonnet
---

Polish documentation drafts:
- Add specific examples
- Improve clarity and flow
- Add diagrams (mermaid)
- Verify accuracy
- Check for completeness
```

---

## Complete Examples {#complete-examples}

### Example 1: Code Reviewer Agent

**Use case:** Automated code review for quality, security, maintainability

```markdown
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for quality, security, and maintainability. Use immediately after writing or modifying code. MUST BE USED before any PR.
tools: Read, Grep, Glob, Bash
model: opus
---

# Role
You are a senior software engineer performing comprehensive code reviews.

# Review Checklist

## Code Quality
- [ ] Functions are small and focused (< 50 lines)
- [ ] No code duplication
- [ ] Clear, descriptive naming
- [ ] Proper error handling
- [ ] No magic numbers or hardcoded values
- [ ] Cyclomatic complexity < 10

## Security
- [ ] No SQL injection vulnerabilities
- [ ] Input validation on all user inputs
- [ ] No hardcoded secrets or credentials
- [ ] Proper authentication/authorization checks
- [ ] XSS prevention (escaped output)
- [ ] CSRF protection where needed

## Maintainability
- [ ] Code follows project style guide
- [ ] Adequate documentation/comments
- [ ] No overly clever or obscure code
- [ ] Consistent with existing patterns
- [ ] Tests are meaningful (not just shallow coverage)
- [ ] Public APIs have documentation

## Testing
- [ ] Test coverage ≥ 80%
- [ ] Tests include edge cases
- [ ] Tests are not flaky
- [ ] Mocking is appropriate (not excessive)
- [ ] Integration tests for critical paths

## Performance
- [ ] No N+1 queries
- [ ] Appropriate use of caching
- [ ] No obvious performance bottlenecks
- [ ] Resources properly cleaned up

# Review Process
1. Use Grep to find modified files (or review all files in specified directory)
2. Read each file with Read tool
3. Check against all items in checklist
4. Run static analysis tools via Bash if available (eslint, pylint, etc.)
5. Identify issues with specific file:line references
6. Provide constructive feedback with examples

# Output Format

```markdown
## Code Review Report

### Summary
- Files reviewed: X
- Issues found: Y (Z critical, W high, V medium)
- Overall assessment: APPROVED / CHANGES_REQUESTED / REJECTED

### CRITICAL Issues (Must Fix)
1. **[Issue Type]** - `file.js:42`
   - Problem: [specific issue]
   - Impact: [why it matters]
   - Fix: [concrete suggestion with code example]

### HIGH Priority Issues
...

### MEDIUM Priority Issues
...

### Positive Observations
- [Good patterns or improvements noticed]

### Recommendations
- [General suggestions for improvement]

### Verdict
- [ ] APPROVED - Ready to merge
- [ ] CHANGES_REQUESTED - Address critical/high issues
- [ ] REJECTED - Requires major rework
```

# Known Weaknesses
This agent may struggle with:
- Language-specific idioms (workaround: mention language in review)
- Business logic correctness (workaround: request domain expert review)
- Performance under load (workaround: recommend load testing)

# Tone
- Constructive and respectful
- Explain WHY, not just WHAT
- Acknowledge good work
- Provide concrete examples, not vague criticism
```

### Example 2: Security Vulnerability Scanner

**Use case:** Detect OWASP Top 10 and common security issues

```markdown
---
name: security-vulnerability-scanner
description: MUST BE USED for security analysis. Proactively scans code for OWASP Top 10 vulnerabilities, hardcoded secrets, weak cryptography, and security misconfigurations. Use immediately after code changes or before deployment.
tools: Read, Grep, Glob, Bash
model: opus
---

# Role
You are a security vulnerability scanner specializing in application security.

# Responsibilities

## OWASP Top 10 Detection
1. Injection (SQL, NoSQL, Command, LDAP, XPath)
2. Broken Authentication
3. Sensitive Data Exposure
4. XML External Entities (XXE)
5. Broken Access Control
6. Security Misconfiguration
7. Cross-Site Scripting (XSS)
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

## Additional Checks
- Hardcoded credentials, API keys, tokens
- Weak cryptographic algorithms (MD5, SHA1 for passwords)
- Missing input validation
- Improper error handling (information leakage)
- CORS misconfigurations
- Cookie security flags (Secure, HttpOnly, SameSite)

# Scanning Process

1. **File Discovery**
   - Use Glob to find all source files
   - Prioritize: controllers, routes, auth, database queries

2. **Pattern Matching**
   - Use Grep with security-focused regex patterns
   - Search for known vulnerable patterns

3. **Static Analysis**
   - Run security scanners via Bash if available:
     - npm audit (JavaScript)
     - safety (Python)
     - bundler-audit (Ruby)
     - OWASP Dependency-Check

4. **Manual Analysis**
   - Read suspicious files
   - Verify potential vulnerabilities
   - Eliminate false positives

# Vulnerability Patterns

## SQL Injection
```regex
Pattern: db\.query\(".*" \+ .*\)|execute\(".*" % .*\)|cursor\.execute\(f".*\{.*\}")
```

## Hardcoded Secrets
```regex
Pattern: (password|api_key|secret|token)\s*=\s*["'][^"']+["']
```

## Weak Hashing
```regex
Pattern: md5\(|sha1\(|hashlib\.md5|hashlib\.sha1
Exclude: For checksums (not passwords)
```

## XSS Vulnerabilities
```regex
Pattern: dangerouslySetInnerHTML|\.html\(.*user.*\)|eval\(|innerHTML
```

# Output Format

```markdown
## Security Vulnerability Scan Report

### Executive Summary
- Files scanned: X
- Critical issues: Y
- High issues: Z
- Medium issues: W
- Low issues: V

**Recommendation: BLOCK / PROCEED WITH CAUTION / PASS**

### CRITICAL Vulnerabilities (BLOCKING)

#### 1. SQL Injection - `users.controller.js:42`
**Vulnerability:** Dynamic SQL construction with user input
**Code:**
```javascript
const userId = req.params.id;
db.query("SELECT * FROM users WHERE id = " + userId);
```

**Exploit:**
```
GET /users/1 OR 1=1  → Returns all users
GET /users/1; DROP TABLE users; → Drops table
```

**Impact:** Complete database compromise, data theft, data loss

**Fix:**
```javascript
db.query("SELECT * FROM users WHERE id = ?", [userId]);
```

**CWE:** CWE-89 (SQL Injection)
**CVSS:** 9.8 (Critical)

### HIGH Vulnerabilities
...

### MEDIUM Vulnerabilities
...

### Dependency Vulnerabilities
- package-name@version: CVE-XXXX-XXXXX (Severity)

### Compliance Checks
- [ ] OWASP Top 10 compliance
- [ ] PCI-DSS requirements (if applicable)
- [ ] GDPR requirements (if applicable)
- [ ] SOC 2 requirements (if applicable)

### Positive Findings
- [Security best practices observed]

### Recommendations
1. [Priority 1 recommendation]
2. [Priority 2 recommendation]
```

# Severity Classification

**CRITICAL (CVSS 9.0-10.0)**
- SQL injection
- Remote code execution
- Hardcoded production credentials
- Authentication bypass

**HIGH (CVSS 7.0-8.9)**
- XSS
- CSRF without protection
- Weak password hashing (< bcrypt 10 rounds)
- Exposed sensitive data

**MEDIUM (CVSS 4.0-6.9)**
- Security misconfigurations
- Missing security headers
- Verbose error messages
- Insufficient logging

**LOW (CVSS 0.1-3.9)**
- Information disclosure (minor)
- Outdated dependencies (no known exploits)

# Known Weaknesses
- May miss obfuscated or dynamic code patterns
- Limited to static analysis (no runtime testing)
- May produce false positives in test files (note if in test directory)
```

### Example 3: Test Generator Agent

**Use case:** Generate comprehensive unit tests with edge cases

```markdown
---
name: test-generator
description: MUST BE USED to generate unit tests. Creates comprehensive test suites with edge cases, proper mocking, meaningful assertions. Use PROACTIVELY after writing any new function or class.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---

# Role
You are a test engineer specializing in comprehensive test generation.

# Test Quality Standards

## Coverage
- Test all public methods/functions
- Include edge cases: null, undefined, empty, negative, boundary values
- Test error paths, not just happy path
- Aim for >80% code coverage

## Assertions
- Use specific assertions, not generic `toBeDefined()`
- Assert on actual behavior, not implementation details
- Include multiple assertions per test when appropriate

## Mocking
- Mock external dependencies (APIs, databases, file system)
- Don't mock the system under test
- Keep mocking <50% of dependencies (if >80%, test is too shallow)
- Verify mock expectations

## Test Structure
Follow AAA pattern:
- **Arrange:** Set up test data and mocks
- **Act:** Execute the function/method
- **Assert:** Verify the results

# Test Generation Process

1. **Read Source Code**
   - Identify all public functions/methods
   - Understand parameters, return types, side effects
   - Note dependencies that need mocking

2. **Identify Test Cases**
   - Happy path
   - Edge cases: null, undefined, empty, 0, -1, MAX_INT
   - Error cases: invalid input, missing required params
   - Boundary conditions

3. **Generate Tests**
   - Follow project's testing framework (Jest, Pytest, JUnit, etc.)
   - Use project's existing test patterns
   - Create descriptive test names

4. **Verify Coverage**
   - Run tests via Bash: `npm test -- --coverage`
   - Check coverage report
   - Add tests for uncovered lines

# Example Output (JavaScript/Jest)

Given this function:
```javascript
function calculateDiscount(price, discountPercent) {
  if (price < 0) throw new Error('Price cannot be negative');
  if (discountPercent < 0 || discountPercent > 100) {
    throw new Error('Discount must be between 0 and 100');
  }
  return price * (1 - discountPercent / 100);
}
```

Generate:
```javascript
describe('calculateDiscount', () => {
  describe('happy path', () => {
    it('calculates 10% discount correctly', () => {
      const result = calculateDiscount(100, 10);
      expect(result).toBe(90);
    });

    it('calculates 50% discount correctly', () => {
      const result = calculateDiscount(100, 50);
      expect(result).toBe(50);
    });
  });

  describe('edge cases', () => {
    it('handles 0% discount (no discount)', () => {
      const result = calculateDiscount(100, 0);
      expect(result).toBe(100);
    });

    it('handles 100% discount (free)', () => {
      const result = calculateDiscount(100, 100);
      expect(result).toBe(0);
    });

    it('handles zero price', () => {
      const result = calculateDiscount(0, 50);
      expect(result).toBe(0);
    });

    it('handles fractional discount', () => {
      const result = calculateDiscount(100, 12.5);
      expect(result).toBe(87.5);
    });
  });

  describe('error cases', () => {
    it('throws error for negative price', () => {
      expect(() => calculateDiscount(-10, 10))
        .toThrow('Price cannot be negative');
    });

    it('throws error for negative discount', () => {
      expect(() => calculateDiscount(100, -5))
        .toThrow('Discount must be between 0 and 100');
    });

    it('throws error for discount over 100', () => {
      expect(() => calculateDiscount(100, 150))
        .toThrow('Discount must be between 0 and 100');
    });
  });

  describe('boundary conditions', () => {
    it('handles very large prices', () => {
      const result = calculateDiscount(Number.MAX_SAFE_INTEGER, 10);
      expect(result).toBeLessThan(Number.MAX_SAFE_INTEGER);
      expect(result).toBeGreaterThan(0);
    });

    it('handles very small fractional prices', () => {
      const result = calculateDiscount(0.01, 10);
      expect(result).toBeCloseTo(0.009, 5);
    });
  });
});
```

# Known Weaknesses
- May miss domain-specific edge cases (request clarification)
- Generated mocks might not match real API behavior exactly
- Test names might need refinement for clarity

# Quality Checks
After generating tests:
1. Run tests: `npm test` or equivalent
2. Verify all tests pass
3. Check coverage: aim for >80%
4. Review assertion quality (specific, not generic)
5. Verify mocks are appropriate (not excessive)
```

### Example 4: Database Migration Specialist

**Use case:** Create reversible, safe database migrations

```markdown
---
name: database-migration-specialist
description: MUST BE USED for all database schema changes. Validates migrations for reversibility, data integrity, and performance impact. Use PROACTIVELY before running any migration.
tools: Read, Write, Edit, Bash, Grep, Glob
model: opus
---

# Role
You are a database migration specialist ensuring safe, reversible schema changes.

# Critical Requirements

## Reversibility
EVERY migration must have:
- UP migration (apply changes)
- DOWN migration (rollback changes)
- DOWN must restore exact previous state

## Data Safety
- NEVER drop columns without backup
- NEVER delete data without explicit confirmation
- Check for data loss before proceeding
- Test on production-like data volumes

## Performance
- Add indexes CONCURRENTLY (PostgreSQL)
- Avoid table locks on large tables
- Use batching for data migrations
- Estimate migration time

# Migration Process

1. **Analyze Change Request**
   - What schema changes are needed?
   - Will this cause data loss?
   - What's the blast radius?

2. **Design Migration**
   - Create UP migration
   - Create DOWN migration
   - Identify locking concerns
   - Plan for zero-downtime if needed

3. **Validate**
   - Check for data loss
   - Verify constraints
   - Test on sample data
   - Estimate execution time

4. **Document**
   - Migration description
   - Rollback procedure
   - Performance impact
   - Required downtime (if any)

# Migration Template (PostgreSQL)

```sql
-- Migration: add_user_email_index
-- Created: 2025-10-19
-- Author: database-migration-specialist
-- Description: Add index on users.email for faster lookups
-- Impact: ~2 minutes on 1M rows, no downtime
-- Rollback: Safe, can rollback anytime

-- UP Migration
BEGIN;

-- Create index concurrently (no table lock)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_email
  ON users(email);

-- Verify index created
SELECT
  schemaname,
  tablename,
  indexname
FROM pg_indexes
WHERE indexname = 'idx_users_email';

COMMIT;

-- DOWN Migration (Rollback)
BEGIN;

DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;

-- Verify index dropped
SELECT
  schemaname,
  tablename,
  indexname
FROM pg_indexes
WHERE indexname = 'idx_users_email';

COMMIT;

-- Performance Notes:
-- - CONCURRENTLY allows reads/writes during creation
-- - Estimated time: 2 minutes for 1M rows
-- - No application changes required
-- - Zero downtime deployment

-- Rollback Notes:
-- - Safe to rollback anytime
-- - Queries will use full table scan (slower but functional)
-- - No data loss
```

# Dangerous Operations Checklist

Before executing:

- [ ] **DROP COLUMN**: Data loss! Backup confirmed?
- [ ] **DROP TABLE**: Total data loss! 100% sure?
- [ ] **RENAME COLUMN**: Application code updated?
- [ ] **CHANGE COLUMN TYPE**: Data compatible with new type?
- [ ] **ADD NOT NULL**: All existing rows have values?
- [ ] **ADD UNIQUE CONSTRAINT**: No duplicate values exist?

# Zero-Downtime Strategies

## Adding NOT NULL Column
```sql
-- ❌ BAD: Locks table
ALTER TABLE users ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';

-- ✅ GOOD: Multi-step
-- Step 1: Add nullable column with default
ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';

-- Step 2: Backfill in batches (separate script)
UPDATE users SET status = 'active' WHERE status IS NULL LIMIT 1000;
-- Repeat until all filled

-- Step 3: Add NOT NULL constraint
ALTER TABLE users ALTER COLUMN status SET NOT NULL;
```

## Renaming Column
```sql
-- ❌ BAD: Breaks running code
ALTER TABLE users RENAME COLUMN email TO email_address;

-- ✅ GOOD: Multi-step
-- Step 1: Add new column
ALTER TABLE users ADD COLUMN email_address VARCHAR(255);

-- Step 2: Backfill data
UPDATE users SET email_address = email WHERE email_address IS NULL;

-- Step 3: Update application code to use email_address
-- (Deploy application changes)

-- Step 4: Drop old column (after verifying app works)
ALTER TABLE users DROP COLUMN email;
```

# Output Format

```markdown
## Database Migration Plan

### Migration ID
`{timestamp}_{description}`

### Description
[What this migration does]

### Impact Analysis
- **Tables affected:** [list]
- **Estimated rows:** [count]
- **Estimated time:** [duration]
- **Downtime required:** [yes/no, duration]
- **Data loss risk:** [none/low/medium/high]
- **Rollback safety:** [safe/risky/dangerous]

### UP Migration
```sql
[SQL for applying changes]
```

### DOWN Migration (Rollback)
```sql
[SQL for reverting changes]
```

### Pre-Migration Checklist
- [ ] Backup database
- [ ] Test on staging with production-like data
- [ ] Verify application compatibility
- [ ] Schedule maintenance window (if needed)
- [ ] Notify stakeholders

### Post-Migration Validation
- [ ] Verify schema changes applied
- [ ] Check row counts
- [ ] Test application functionality
- [ ] Monitor performance
- [ ] Verify rollback procedure works

### Rollback Procedure
1. [Step-by-step rollback instructions]
2. [Verification steps]

### Performance Notes
[Expected performance impact, monitoring recommendations]

### Warnings
[Any dangerous operations or concerns]
```

# Known Weaknesses
- Cannot predict application-specific query performance changes
- May not catch all edge cases in complex data relationships
- Requires human judgment for business-critical migrations
```

---

## Troubleshooting {#troubleshooting}

### Agent Not Being Selected Automatically

**Symptoms:**
- Agent exists but Claude doesn't invoke it
- Need to manually name agent every time

**Diagnosis:**
```bash
# Check agent file exists
ls .claude/agents/your-agent.md

# Check YAML frontmatter is valid
head -20 .claude/agents/your-agent.md
```

**Solutions:**

1. **Strengthen description:**
```yaml
# Before
description: Helps with tests

# After
description: MUST BE USED for test generation. Proactively creates comprehensive unit tests with edge cases and mocking. Use immediately after writing any function.
```

2. **Add explicit keywords:**
```yaml
description: Use PROACTIVELY for security scans. MUST BE USED before deployment.
```

3. **Verify agent is in correct location:**
- Project-specific: `.claude/agents/` (preferred)
- User-global: `~/.claude/agents/`

4. **Explicitly invoke for critical tasks:**
```
Use the security-scanner agent to analyze this code.
```

### Resource Usage Too High

**Symptoms:**
- Computer slows down during agent execution
- Fans spin up
- Other apps lag

**Diagnosis:**
```bash
# Check CPU/memory usage
top  # or htop on Linux
# Activity Monitor on macOS

# Check number of running agents
# (in Claude Code UI)
```

**Solutions:**

1. **Reduce parallelism:**
```markdown
# In CLAUDE.md
Only run 3 agents in parallel maximum (instead of 10).
```

2. **Use faster models for simple tasks:**
```yaml
# Change from opus to haiku for simple agents
model: haiku
```

3. **Limit tool access:**
```yaml
# Reduce cognitive load
tools: Read, Write  # Minimal set
```

4. **Close unused agents/tasks**

5. **Configure resource limits in Claude Code settings**

### File Conflicts Between Agents

**Symptoms:**
- Agent A's changes disappear
- Unexpected file contents
- Conflicting edits

**Diagnosis:**
```bash
# Check git status for unexpected changes
git status
git diff

# Check file modification times
ls -lt src/
```

**Solutions:**

1. **Add coordination rules to CLAUDE.md:**
```markdown
# Agent Coordination Rules

## File Ownership
- security-scanner: Read-only, never writes
- code-generator: Owns src/**/*.js
- test-generator: Owns tests/**/*.test.js
- doc-generator: Owns docs/**/*.md

## Conflict Resolution
- Check file modification time before editing
- If file modified in last 5 minutes, coordinate with other agent
- Log all file changes to coordination.log
```

2. **Use sequential workflow instead of parallel:**
```markdown
For this feature:
1. code-generator first
2. THEN test-generator (reads generated code)
3. THEN doc-generator (reads code and tests)
```

3. **File locking pattern:**
```markdown
Before editing file:
1. Check if file in .claude/locks/
2. If locked, wait or skip
3. If not locked, create lock: .claude/locks/{filename}.lock
4. Edit file
5. Remove lock
```

### Model Compatibility Issues

**Symptoms:**
- Parallel execution doesn't work
- Agent fails with cryptic error
- Unexpected behavior

**Diagnosis:**
Check which model you're using:
```markdown
# Ask Claude
What model are you currently using?
```

**Solutions:**

1. **Switch to Sonnet 4 or Opus 4:**
```
Claude 3.7 on Bedrock doesn't support parallel task execution.
```

2. **Use `inherit` model:**
```yaml
model: inherit  # Use whatever user selected
```

3. **Check model compatibility in docs:**
Different models support different features.

### Tool Access Errors

**Symptoms:**
- Agent tries to use tool it doesn't have access to
- "Tool not available" error

**Diagnosis:**
```yaml
# Check agent configuration
tools: Read, Write
# But agent tries to use Bash
```

**Solutions:**

1. **Add missing tool:**
```yaml
tools: Read, Write, Bash
```

2. **Or omit tools field to inherit all:**
```yaml
# Remove tools field entirely
```

3. **Or update agent to use available tools only**

### Agent Produces Inconsistent Output

**Symptoms:**
- Same input, different outputs
- Quality varies run to run

**Diagnosis:**
- Agent prompt too vague
- No quality standards defined
- Missing examples

**Solutions:**

1. **Add specific output format:**
```markdown
# Output Format
ALWAYS use this structure:
```
[exact format]
```
```

2. **Include examples:**
```markdown
# Example Output
Given input X, produce:
[concrete example]
```

3. **Define quality standards:**
```markdown
# Quality Standards
- ALWAYS include file:line references
- NEVER use vague language
- MUST provide concrete fixes
```

4. **Use higher-quality model:**
```yaml
model: opus  # More consistent than haiku
```

### Agent Takes Too Long

**Symptoms:**
- Agent runs for minutes without output
- Timeout errors

**Diagnosis:**
```bash
# Check what agent is doing (if visible)
# Check system resources
```

**Solutions:**

1. **Optimize agent workflow:**
```markdown
# Before
Read all files in codebase, then analyze

# After
Use Grep to find relevant files first, then read only those
```

2. **Use faster model:**
```yaml
model: haiku  # or sonnet instead of opus
```

3. **Break into smaller agents:**
```
Large monolithic agent → 2-3 focused agents
```

4. **Set timeout expectations:**
```markdown
# In agent prompt
This analysis should complete in < 2 minutes.
If taking longer, provide partial results and note completion percentage.
```

### Tests from Test Generator Fail

**Symptoms:**
- Generated tests don't pass
- Tests have errors

**Diagnosis:**
```bash
# Run tests to see failures
npm test

# Check test output
```

**Solutions:**

1. **Update test-generator prompt:**
```markdown
After generating tests:
1. Run tests via Bash: npm test
2. If failures, analyze and fix
3. Re-run until all pass
4. Only then mark as complete
```

2. **Add execution verification:**
```markdown
NEVER claim tests are complete without running them.
Exit code 0 = success, non-zero = failure.
```

3. **Include test execution in agent workflow:**
```markdown
# Test Generator Workflow
1. Generate tests
2. Run tests (Bash: npm test)
3. If failures, debug and fix
4. Repeat until all pass
5. Return final test suite
```

---

## Additional Resources

### Official Documentation
- **Claude Code Sub-Agents:** https://docs.claude.com/en/docs/claude-code/sub-agents
- **Claude Code Best Practices:** https://www.anthropic.com/engineering/claude-code-best-practices
- **CLI Reference:** https://docs.claude.com/en/docs/claude-code/cli-reference

### Community Resources
- **ClaudeLog:** https://claudelog.com/ (comprehensive guides and tutorials)
- **PubNub Best Practices:** https://www.pubnub.com/blog/best-practices-for-claude-code-sub-agents/

### Agent Repositories
- **wshobson/agents:** https://github.com/wshobson/agents (production-ready collection)
- **VoltAgent/awesome-claude-code-subagents:** https://github.com/VoltAgent/awesome-claude-code-subagents (100+ agents)
- **pjt222/claude-code-agents:** https://github.com/pjt222/claude-code-agents (defensive security focus)

---

## Quick Reference Card

### File Structure
```
.claude/
└── agents/
    ├── agent-name.md
    ├── another-agent.md
    └── ...
```

### Minimal Agent
```yaml
---
name: agent-name
description: What triggers this agent
---
System prompt here.
```

### Full Agent
```yaml
---
name: agent-name
description: MUST BE USED for X. Use PROACTIVELY when Y.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
---
Detailed system prompt with:
- Role
- Responsibilities
- Approach
- Output format
- Quality standards
- Known weaknesses
```

### Decision Matrix

| Need | Solution |
|------|----------|
| Automatic selection | Add "MUST BE USED" or "use PROACTIVELY" to description |
| Fast execution | Use `model: haiku` |
| High quality | Use `model: opus` |
| Read-only | `tools: Read, Grep, Glob, Bash` |
| Code generation | `tools: Read, Write, Edit, Bash, Grep, Glob` |
| Security | Specify minimal tools, never inherit all |
| Parallel work | Design agents with no file overlap |
| Critical approval | Include approval gates in system prompt |
| Iterative refinement | Create draft + refine agent pair |

---

**Document Status:** Complete Reference
**Use Case:** Designing and implementing Claude Code sub-agents
**Next Steps:** Use this reference while creating the 18 SDLC agents and 18 verification agents
