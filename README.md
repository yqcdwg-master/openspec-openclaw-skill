# OpenSpec OpenClaw Skill

📋 **Spec-Driven Development (SDD) for AI coding assistants**

A skill that provides complete guide for using OpenSpec with Claude Code, including installation, workflow, commands, and best practices.

## What is OpenSpec?

OpenSpec is a **Spec-Driven Development** framework that:
- ✅ Creates structured specifications before coding
- ✅ Organizes changes in dedicated folders
- ✅ Works fluidly with iterative updates
- ✅ Supports 20+ AI assistants via slash commands
- ✅ More lightweight than Spec Kit

## Quick Start

### 1. Install OpenSpec

```bash
# Requires Node.js 20.19.0+
npm install -g @fission-ai/openspec@latest
```

### 2. Initialize Project

```bash
cd $(openclaw config get agents.defaults.workspace)
cd your-project
openspec init
openspec update
```

### 3. Start Using

```bash
# Create new feature
/opsx:new add dark mode

# Generate all docs
/opsx:ff

# Implement
/opsx:apply

# Archive
/opsx:archive
```

## Documentation

| Document | Purpose |
|----------|---------|
| **SKILL.md** | Complete guide (start here) |
| **examples/** | Workflow examples |

## Key Features

### Slash Commands

| Command | Description |
|---------|------------|
| `/opsx:new` | Create new feature proposal |
| `/opsx:ff` | Fast-forward (generate all docs) |
| `/opsx:apply` | Apply implementation |
| `/opsx:archive` | Archive completed feature |
| `/opsx:status` | Check current status |
| `/opsx:update` | Refresh AI instructions |

### Workflow

```
1. /opsx:new feature-name
   └── Creates proposal, specs, design, tasks

2. /opsx:ff
   └── Generates all planning documents

3. /opsx:apply
   └── Implements all tasks

4. /opsx:archive
   └── Moves to archive
```

## Comparison

| Feature | OpenSpec | Spec Kit |
|---------|----------|----------|
| Setup | Lightweight | Heavyweight |
| Phases | Iterative | Rigid |
| Speed | Fast | Slower |
| Brownfield | Excellent | Limited |

## Resources

- 📖 **[SKILL.md](./SKILL.md)** - Complete documentation
- 🔗 [GitHub](https://github.com/Fission-AI/OpenSpec)
- 📦 [NPM](https://www.npmjs.com/package/@fission-ai/openspec)
- 💬 [Discord](https://discord.gg/YctCnvvshC)

---

**Version:** 1.0.0
**Last Updated:** 2026-02-06
