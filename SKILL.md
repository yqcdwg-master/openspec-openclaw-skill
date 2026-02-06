---
name: openspec-openclaw-skill
description: Configure and use OpenSpec (Spec-Driven Development) with Claude Code for structured AI-assisted development workflow.
metadata:
  {
    "openclaw": {
      "emoji": "📋",
      "requires": {
        "anyBins": ["openspec"],
        "node": ">=20.19.0"
      }
    }
  }
---

# OpenSpec OpenClaw Skill

**Spec-Driven Development (SDD) for AI coding assistants**

OpenSpec adds a lightweight spec layer so you agree on what to build before any code is written. Lighter and more iterative than Spec Kit.

## Overview

### What is OpenSpec?

OpenSpec is a **Spec-Driven Development** framework that:
- ✅ Creates structured specifications before coding
- ✅ Organizes changes in dedicated folders
- ✅ Works fluidly with iterative updates
- ✅ Supports 20+ AI assistants via slash commands
- ✅ More lightweight than Spec Kit

**Compared to Spec Kit:**
- OpenSpec: Lighter, iterative, built for brownfield projects
- Spec Kit: Thorough but heavyweight, rigid phase gates

---

## Installation

### Requirements

- **Node.js**: 20.19.0 or higher
- **Package Manager**: npm, pnpm, or yarn

### Install OpenSpec

```bash
# Global installation (recommended)
npm install -g @fission-ai/openspec@latest

# Verify installation
openspec --version
```

### Verify Requirements

```bash
# Check Node.js version
node --version

# Should show v20.19.0 or higher
```

---

## Quick Start

### 1. Initialize Project

```bash
# Navigate to your project
cd $(openclaw config get agents.defaults.workspace)
cd your-project

# Initialize OpenSpec
openspec init

# This creates:
# - openspec/ directory
# - openspec.json configuration
# - AI guidance files
```

### 2. Tell Your AI to Use OpenSpec

Once initialized, tell Claude Code:

```
Use OpenSpec for this project:
- New feature: /opsx:new <description>
- Generate docs: /opsx:ff (fast-forward all)
- Apply changes: /opsx:apply
- Archive: /opsx:archive
```

### 3. Start Developing

```bash
# Create a new feature
/opsx:new add dark mode support

# AI generates:
# - openspec/changes/add-dark-mode/
#   - proposal.md (why we're doing this)
#   - specs/ (requirements and scenarios)
#   - design.md (technical approach)
#   - tasks.md (implementation checklist)

# Apply the changes
/opsx:apply

# AI implements all tasks
# Archive when done
/opsx:archive
```

---

## OpenSpec Commands

### Slash Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/opsx:new` | Create new feature proposal | `/opsx:new add user authentication` |
| `/opsx:ff` | Fast-forward (generate all docs) | `/opsx:ff` |
| `/opsx implementation tasks:apply` | Apply | `/opsx:apply` |
| `/opsx:onboard` | Initialize new project | `/opsx:onboard` |
| `/opsx:archive` | Archive completed feature | `/opsx:archive` |
| `/opsx:status` | Check current status | `/opsx:status` |
| `/opsx:update` | Update AI instructions | `/opsx:update` |

### CLI Commands

| Command | Description | Example |
|---------|-------------|---------|
| `openspec init` | Initialize OpenSpec in project | `openspec init` |
| `openspec update` | Refresh agent instructions | `openspec update` |
| `openspec status` | Check OpenSpec status | `openspec status` |
| `openspec --version` | Show version | `openspec --version` |
| `openspec --help` | Show help | `openspec --help` |

---

## Workflow Example

### Complete Feature Development Flow

```bash
# 1. Start a new feature
/opsx:new implement login page

# 2. Review generated specs
#    - proposal.md: Why we're doing this
#    - specs/: Requirements and scenarios
#    - design.md: Technical approach
#    - tasks.md: Implementation checklist

# 3. Refine specs if needed
/opsx:ff

# 4. Apply implementation
/opsx:apply

# 5. AI implements all tasks
#    ✓ 1.1 Create login form
#    ✓ 1.2 Add validation
#    ✓ 2.1 Connect to API
#    ✓ 2.2 Handle errors

# 6. Archive when complete
/opsx:archive
# Moved to openspec/changes/archive/
```

### Iterative Development

```bash
# Make changes to any spec anytime
/opsx:ff

# Apply updates
/opsx:apply

# No rigid phases - update freely!
```

---

## Project Structure

After `openspec init`:

```
your-project/
├── openspec/
│   ├── openspec.json          # Configuration
│   ├── changes/               # Feature proposals
│   │   └── archive/          # Completed features
│   ├── specs/                # Global specs
│   └── templates/            # Custom templates
├── src/                      # Your code
└── ...                       # Other project files
```

After `/opsx:new feature-name`:

```
openspec/changes/feature-name/
├── proposal.md              # Why we're doing this
├── specs/
│   ├── requirements.md      # Functional requirements
│   └── scenarios.md          # User scenarios
├── design.md                 # Technical design
└── tasks.md                 # Implementation checklist
```

---

## Configuration

### openspec.json

```json
{
  "version": "1.0.0",
  "ai": {
    "model": "claude-code",
    "instructions": "custom-instructions.md"
  },
  "templates": {
    "proposal": "custom-proposal.md",
    "tasks": "custom-tasks.md"
  },
  "settings": {
    "autoArchive": true,
    "taskTracking": true
  }
}
```

### Environment Variables

```bash
# Disable telemetry
export OPENSPEC_TELEMETRY=0

# Or use standard opt-out
export DO_NOT_TRACK=1
```

---

## Integration with Claude Code

### Step 1: Install OpenSpec

```bash
npm install -g @fission-ai/openspec@latest
```

### Step 2: Initialize Project

```bash
cd $(openclaw config get agents.defaults.workspace)
cd your-project
openspec init
openspec update  # Refresh AI guidance
```

### Step 3: Tell Claude Code

Provide this prompt to Claude Code:

```
This project uses OpenSpec for Spec-Driven Development.

Available commands:
- /opsx:new <feature> - Create new feature proposal
- /opsx:ff - Generate all planning documents
- /opsx:apply - Implement tasks
- /opsx:archive - Archive completed feature

Follow the OpenSpec workflow:
1. Use /opsx:new to create feature proposals
2. Review and refine specs in openspec/changes/
3. Use /opsx:apply to implement tasks
4. Use /opsx:archive when complete

Check openspec/changes/ for current proposals.
```

### Step 4: Use in Claude Code

```bash
# Create new feature
claude -p "/opsx:new add dark mode support"

# Generate docs
claude -p "/opsx:ff"

# Implement
claude -p "/opsx:apply"

# Archive
claude -p "/opsx:archive"
```

---

## Best Practices

### 1. Start Small

```bash
# ✅ Good
/opsx:new add login button

# ❌ Too broad
/opsx:new build entire authentication system
```

### 2. Iterate Frequently

```bash
# Update specs anytime
/opsx:ff

# No phase gates - iterate freely!
```

### 3. Keep Context Clean

- Clear context before starting implementation
- Update specs before applying
- Archive completed features

### 4. Use Descriptive Names

```bash
# ✅ Good
/opsx:new add-password-reset-flow

# ❌ Vague
/opsx:new fix auth
```

### 5. Review Before Apply

```bash
# Always review tasks.md before applying
cat openspec/changes/feature-name/tasks.md

# Then apply
/opsx:apply
```

---

## Troubleshooting

### Issue 1: Node.js Version Too Low

**Error:**
```
Node.js version 18.x detected. OpenSpec requires 20.19.0 or higher.
```

**Solution:**
```bash
# Check version
node --version

# Update Node.js using nvm
nvm install 20
nvm use 20

# Or download from nodejs.org
```

### Issue 2: Command Not Found

**Error:**
```
command not found: openspec
```

**Solution:**
```bash
# Verify installation
npm list -g @fission-ai/openspec

# Reinstall if needed
npm install -g @fission-ai/openspec@latest

# Check npm prefix
npm config get prefix
# Ensure it's in your PATH
```

### Issue 3: Slash Commands Not Working

**Solution:**
```bash
# Update AI guidance
openspec update

# Restart Claude Code session
```

### Issue 4: Changes Not Applied

**Solution:**
```bash
# Check feature status
openspec status

# Verify tasks.md exists
ls openspec/changes/feature-name/

# Regenerate if needed
/opsx:ff
```

---

## Comparison: OpenSpec vs Spec Kit

| Feature | OpenSpec | Spec Kit |
|---------|----------|----------|
| Setup | Lightweight | Heavyweight |
| Phases | Iterative | Rigid gates |
| Files | Minimal | Many Markdown |
| Setup | npm install | Python + pip |
| Brownfield | Excellent | Limited |
| Model Support | 20+ tools | Claude only |
| Speed | Fast | Slower |

**Recommendation:**
- **Use OpenSpec**: For most projects, iterative workflow, lightweight setup
- **Use Spec Kit**: For enterprise requiring strict phase gates

---

## Tips for Claude Code

### Model Selection

OpenSpec works best with high-reasoning models:
- ✅ Claude Opus 4.5
- ✅ GPT-5.2
- ✅ MiniMax-M2.1

### Context Hygiene

```bash
# Clear context before starting
# Implementation starts fresh

# Update specs before applying
# Better context for tasks

# Archive completed features
# Reduces context load
```

### Example Session

```bash
# Start
claude -p "/opsx:new add user profile page"

# Review
claude -p "Review the generated proposal and suggest improvements"

# Refine
claude -p "/opsx:ff"

# Implement
claude -p "/opsx:apply"

# Test
claude -p "Run tests and verify implementation"

# Archive
claude -p "/opsx:archive"
```

---

## Commands Quick Reference

### Daily Workflow

```bash
# Start new feature
/opsx:new feature-name

# Generate all docs
/opsx:ff

# Implement
/opsx:apply

# Archive when done
/opsx:archive

# Update AI guidance
openspec update
```

### Project Setup

```bash
# Initialize
cd project
openspec init
openspec update

# Check status
openspec status
```

---

## Related Resources

- **GitHub**: https://github.com/Fission-AI/OpenSpec
- **NPM**: https://www.npmjs.com/package/@fission-ai/openspec
- **Docs**: https://github.com/Fission-AI/OpenSpec/tree/main/docs
- **Discord**: https://discord.gg/YctCnvvshC

---

**Last Updated:** 2026-02-06
**Version:** 1.0.0
**Author:** Claude Code + OpenClaw
