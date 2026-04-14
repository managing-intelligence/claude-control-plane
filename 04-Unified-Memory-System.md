# Unified Memory System

**Status:** 📝 Foundation Document  
**Last Updated:** 2026-04-11  
**Critical For:** Consistent context across all Claude environments

---

## Vision

All three Claude environments can work together seamlessly because they share a **unified memory layer**. Information learned in one environment is immediately accessible in another. Context is never lost, never duplicated, and always synchronized.

This document defines:
- Where memory lives
- How it's organized
- How it's accessed across environments
- How to keep it consistent

---

## The Three Memory Tiers

```
┌─────────────────────────────────────────┐
│   TIER 1: Session-Specific Context      │
│   (Temporary, conversation-level)       │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   TIER 2: Project Memory                │
│   (Persistent, project-level)           │
│   Location: .claude/ directories        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│   TIER 3: Global/Shared Memory          │
│   (System-wide, across all projects)    │
│   Location: C:\Users\danch\.claude/mem/ │
└─────────────────────────────────────────┘
```

---

## Tier 1: Session-Specific Context

**Location:** RAM and in-memory sessions  
**Scope:** Single session with one Claude instance  
**Lifetime:** Session duration only  
**Access:** Only within that session

**What it contains:**
- Conversation history
- Mid-task variables and state
- Temporary notes
- Working context

**When to use:**
- Immediate task work
- Quick back-and-forth conversations
- Temporary problem-solving

**Persistence:** None - session ends, context is gone

---

## Tier 2: Project Memory

**Location:** `.claude/` directories within each project  
**Scope:** Single project, all sessions  
**Lifetime:** Project lifetime  
**Access:** By any Claude instance working in that project

**What it contains:**
- Project-specific context (CLAUDE.md)
- Working memory from multiple sessions
- Project configurations
- Integration points with Tier 3

**Typical Structure:**
```
project/.claude/
├── CLAUDE.md              [Project context]
├── .memory/
│   ├── project-state.md   [Current project state]
│   ├── decisions.md       [Key decisions made]
│   └── notes.md           [Accumulated notes]
├── config.yaml            [Project config]
└── integrations.md        [Links to shared memory]
```

**When to use:**
- Work within a specific project
- Need to maintain context across sessions
- Multiple team members working on same project

**Persistence:** Permanent (unless project is deleted)

---

## Tier 3: Global/Shared Memory

**Location:** `C:\Users\danch\.claude/memory/`  
**Scope:** System-wide, accessible to all instances  
**Lifetime:** Indefinite  
**Access:** By any Claude instance, any project, any environment

**What it contains:**
- Personal preferences and working style
- Learned patterns and best practices
- Cross-project insights
- System-wide decisions
- Glossary and terminology
- Contact/reference information

**Typical Structure:**
```
C:\Users\danch\.claude/memory/
├── PERSONAL.md            [You: preferences, style, goals]
├── GLOSSARY.md            [Terms, definitions, abbreviations]
├── PATTERNS.md            [Common patterns you like]
├── DECISIONS.md           [Major system decisions]
├── CONTACTS.md            [People, teams, references]
├── LEARNINGS.md           [Lessons learned across projects]
└── PROJECTS/
    ├── linking.md         [How projects connect]
    └── [other cross-project info]
```

**When to use:**
- Information that applies across projects
- Personal preferences and style
- System-wide decisions that affect all work

**Persistence:** Permanent (core to system)

### Tier 3 Optimization (Phase 1 - 2026-04-12)

As of Phase 1 context bloat prevention, Tier 3 memory is structured for intelligent loading:

**Always Loaded:**
- `PERSONAL.md` (preferences, goals, working style)
- `DECISIONS.md` (10 critical system decisions)
- `GLOSSARY.md` (terminology and conventions)

**Conditionally Loaded (by work type):**
- `LEARNINGS.md` (summary of top 15 patterns, ~30KB)
- Selected sections based on work category (trading, infrastructure, operations, etc.)

**Archive (Load on Demand Only):**
- `LEARNINGS_FULL.md` (all 50+ patterns)
- `DECISIONS_ARCHIVE.md` (pending and historical decisions)

**How It Works:**
- [[../23-Context-Bloat-Prevention|Context Bloat Prevention System (23-Context-Bloat-Prevention.md)]] - Overview & status
- `context-selector.md` agent determines which files to load based on work request
- Work Router Step 1 calls context-selector before execution
- Result: 40-50% context reduction (~115KB → ~60KB typical session)

---

## Memory Synchronization

### Pattern: Multi-Tier Reference

When working in a project:

1. **Check Tier 3 first** - Load global context and preferences
2. **Load Tier 2** - Get project-specific memory
3. **Start session (Tier 1)** - Begin work with full context
4. **Update** - Write learnings back to appropriate tier
5. **Sync** - Ensure changes cascade properly

### Example Workflow

**Starting a session in docker_projects:**

```yaml
1. CLI starts
   └─ Loads: C:\Users\danch\.claude/memory/PERSONAL.md
   └─ Loads: C:\Users\danch\.claude/memory/GLOSSARY.md

2. Project CLI starts
   └─ Loads: docker_projects/.claude/CLAUDE.md
   └─ Loads: docker_projects/.claude/.memory/project-state.md
   └─ Reads: docker_projects/.claude/integrations.md
        └─ Links back to Tier 3 items

3. Session context (Tier 1) created with:
   - Your personal preferences (Tier 3)
   - Terminology you use (Tier 3)
   - Project context (Tier 2)
   - Project decisions (Tier 2)

4. Work happens

5. Learning from session captured:
   - New patterns → Tier 3 (PATTERNS.md)
   - Project insights → Tier 2 (project-state.md)
   - Cross-project learnings → Tier 3 (LEARNINGS.md)
```

---

## Access Patterns by Environment

### Claude Code (CLI)

**Access to Tiers:**
- ✅ Tier 3 (Global memory)
- ✅ Tier 2 (Project memory if in project directory)
- ⚠️ Tier 1 (Limited - can create but limited persistence)

**Pattern:**
```bash
# Start in a project
cd docker_projects/

# CLI automatically loads:
# 1. Tier 3: ~/.claude/memory/PERSONAL.md
# 2. Tier 2: ./.claude/CLAUDE.md
# 3. Creates Tier 1 for this session

claude analyze ./src/
```

---

### Claude Code (Desktop)

**Access to Tiers:**
- ✅ Tier 3 (Global memory)
- ✅ Tier 2 (Project memory)
- ✅ Tier 1 (Full session support)

**Pattern:**
```
1. Open Desktop App
2. Open project folder
3. Automatically loads:
   - Tier 3: Global preferences
   - Tier 2: Project CLAUDE.md
4. Creates full Tier 1 session
5. Can sync changes back to both tiers
```

---

### Cowork Mode

**Access to Tiers:**
- ✅ Tier 3 (Global memory - full access)
- ✅ Tier 2 (Project memory - full access)
- ✅ Tier 1 (Excellent session management)

**Pattern:**
```
1. Mount project folder
2. Loads all three tiers
3. Can read/write all tiers
4. Excellent for syncing and maintaining memory
5. Can update project structure automatically
```

---

## Memory Files Reference

### Global Memory (Tier 3)

#### PERSONAL.md
```
---
name: Personal Context
type: global
---

# Your Profile
- Working style preferences
- Communication style
- Learning style
- Project preferences
- Tools you like
- Coding style preferences
```

#### GLOSSARY.md
```
---
name: Glossary & Terminology
type: reference
---

# Terms You Use
- Abbreviations
- Internal naming conventions
- Project-specific terms
- Technical jargon preferences
```

#### DECISIONS.md
```
---
name: System Decisions
type: decisions
---

# Major Decisions
- Architecture choices
- Technology selections
- Process improvements
- Strategic directions
```

---

### Project Memory (Tier 2)

#### CLAUDE.md (Project Root)
```
---
name: [Project Name] Context
description: Complete context for this project
type: project
---

# Project Overview
# Architecture
# Key Decisions
# Integration Points
# Current State
```

#### .memory/project-state.md
```
---
name: Project State
type: project-memory
---

# Current Status
# In-Progress Work
# Recent Changes
# Known Issues
# Next Steps
```

---

## Maintaining Consistency

### Rules for Tier Synchronization

1. **No Duplication** - If info exists in Tier 3, don't repeat in Tier 2
2. **Link, Don't Copy** - Use references between tiers
3. **Update at Appropriate Level** - Change info where it's most relevant
4. **Cascade Updates** - Let changes flow from specific to general
5. **Periodic Review** - Check for inconsistencies monthly

### Anti-Patterns to Avoid

❌ **Don't:** Keep same information in multiple tiers  
✅ **Do:** Store once, link to it from other tiers

❌ **Don't:** Make project-specific changes to global memory  
✅ **Do:** Update project memory, aggregate to global if pattern detected

❌ **Don't:** Forget to update parent tiers after session work  
✅ **Do:** Always sync learnings back up

---

## Implementation Status

| Component | Status | Location |
|---|---|---|
| Tier 3 Global Memory | 🔴 Not yet created | `C:\Users\danch\.claude/memory/` |
| Tier 2 Project Templates | 🔴 Pending | Each `.claude/` |
| Tier 1 Session Management | ✅ Built-in | Each environment |
| Sync Process | 🔴 Needs definition | [[05-Discovery-Process\|Discovery]] |
| Maintenance Schedule | 🔴 Needs creation | [[08-Maintenance-Schedule\|Maintenance]] |

---

## Next Steps

1. ✅ Define unified memory system (THIS DOCUMENT)
2. ⏳ Create Tier 3 directory structure
3. ⏳ Populate PERSONAL.md with your context
4. ⏳ Create GLOSSARY.md with your terminology
5. ⏳ Audit existing Tier 2 files
6. ⏳ Create migration plan for existing context
7. ⏳ Establish sync/maintenance schedule
8. ⏳ Document in [[08-Maintenance-Schedule|Maintenance Schedule]]

---

## Related Documents

- [[INDEX|Back to Index]]
- [[01-Environment-Overview|Environment Overview]]
- [[03-Project-Inventory|Project Inventory]]
- [[06-Configuration-Guide|Configuration Guide]]
- [[08-Maintenance-Schedule|Maintenance Schedule]]
