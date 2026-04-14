# Integration Guide: Vault ↔ Claude Environments

**Status:** 🟢 Framework Complete  
**Last Updated:** 2026-04-11  
**Purpose:** Unified documentation system linking Obsidian vault to three Claude environments

---

## Overview

Your three Claude environments each have scattered MD files across `/agents/`, `/skills/`, `/scheduled-tasks/`, `/plans/`, etc. This guide creates a **unified documentation hub** that aggregates and links all of them.

**The Pattern:**
```
Obsidian Vault (Tier 0 - Central Hub)
    ↓↓↓ Links to ↓↓↓
Tier 3 Memory (Global settings/preferences)
Tier 2 Memory (Project-specific context)
Tier 1 Session (Temporary working context)
    ↓↓↓ Points to ↓↓↓
Actual .claude directories (agents/, skills/, etc.)
```

---

## Environment-Specific Directory Maps

### Environment 1: CLI (Terminal)
**Root:** `C:\Users\danch\.claude\`

**Key Subdirectories:**
```
.claude/
├── agents/                    → Agent definitions
│   ├── completion-auditor.md
│   ├── truth-checker.md
│   └── verification-checker.md
├── skills/                    → Skill definitions
│   ├── GSD/
│   │   ├── CLAUDE-INTEGRATION.md
│   │   └── QUICK-REFERENCE.md
│   └── qc-gate/
│       ├── mcp-builder/
│       ├── skill-creator/
│       └── [others]
├── scheduled-tasks/           → Recurring automation
│   ├── crypto-league-dev-sprint/
│   ├── tier1-config-audit-agent/
│   ├── tier1-health-check-agent/
│   ├── tier1-hyperparameter-tuner-agent/
│   ├── tier1-orchestration-report-agent/
│   └── tier1-pnl-verification-agent/
├── plans/                     → Session plans (5 files)
├── memory/                    → Tier 3 memory (YOUR TIER 3 FILES HERE)
│   ├── PERSONAL.md
│   ├── GLOSSARY.md
│   ├── DECISIONS.md
│   └── LEARNINGS.md
├── plugins/                   → Plugin cache
├── projects/                  → Project memory files
├── cache/                     → Cache files (changelog.md, etc.)
└── CLAUDE.md                  → Global autonomy policy
```

**Total MD Files in CLI:** ~200+ (mostly in plugins/ cache)
**Curated Files (not cache):** ~40

### Environment 2: Desktop (AppData)
**Root:** `C:\Users\danch\AppData\Roaming\Claude\`

**Structure:** Similar to CLI, but Desktop uses the same global `.claude/` directory as CLI for configuration.

### Environment 3: Cowork (Project-Level)
**Root:** `C:\Users\danch\Documents\docker_projects\.claude\`

**Key Subdirectories:**
```
docker_projects/.claude/
├── MainClaudeDocs/
│   └── README.md
├── skills-main/               → Shared skill library (80+ files)
│   ├── algorithmic-art/
│   ├── brand-guidelines/
│   ├── canvas-design/
│   ├── claude-api/
│   ├── pdf/
│   ├── pptx/
│   ├── xlsx/
│   └── [many more]
└── webClaude/
    └── instructions.md
```

**Total MD Files:** ~100+
**Curated Files:** ~70+ quality skill definitions

---

## MD File Inventory by Category

### 1. Agent Definitions (3 files)
**Location:** `C:\Users\danch\.claude\agents\`

| File | Purpose | Size |
|------|---------|------|
| completion-auditor.md | Quality verification | ~2 KB |
| truth-checker.md | Fact validation | ~2 KB |
| verification-checker.md | Multi-pass verification | ~2 KB |

**Unified Doc:** Create `10-Agent-Registry.md` in vault

### 2. Skill Definitions (70+ files)
**Locations:** 
- `C:\Users\danch\.claude\skills\` (10 files)
- `C:\Users\danch\Documents\docker_projects\.claude\skills-main\` (80+ files)

**Categories:**
- **Core Skills:** pdf, pptx, xlsx, docx (document handling)
- **API Skills:** claude-api (Python, TypeScript, Go, Java, Ruby, PHP, C#)
- **Creative Skills:** algorithmic-art, canvas-design, frontend-design
- **Enterprise Skills:** doc-coauthoring, internal-comms, brand-guidelines
- **Developer Skills:** mcp-builder, skill-creator, theme-factory
- **Specialized:** slack-gif-creator, webapp-testing, web-artifacts-builder

**Unified Doc:** Create `11-Skills-Library.md` in vault (with organization by category)

### 3. Scheduled Tasks (6 files)
**Location:** `C:\Users\danch\.claude\scheduled-tasks\`

| File | Purpose |
|------|---------|
| crypto-league-dev-sprint | Trading system development |
| tier1-config-audit-agent | Configuration verification |
| tier1-health-check-agent | System health monitoring |
| tier1-hyperparameter-tuner-agent | Parameter optimization |
| tier1-orchestration-report-agent | Status reporting |
| tier1-pnl-verification-agent | P&L accuracy checks |

**Unified Doc:** Create `12-Scheduled-Tasks.md` in vault

### 4. Project-Level Documentation
**Locations:**
- `crypto-league-v2/.claude/memory/` (50+ phase-specific files)
- `docker_projects/.claude/MainClaudeDocs/` and `webClaude/`

**Files:** ARCHITECTURE_OVERVIEW.md, backtester analysis, health reports, orchestration reports, feedback docs, phase-specific learnings (p31-p164)

**Unified Doc:** Create `13-Project-Specific-Docs.md` in vault (index + links)

---

## Linking Strategy

### Level 1: Vault → Environments
Create a new "Integration Hub" document:

```markdown
## How Environments Connect

### CLI Environment
- Read: `~/.claude/` (all config)
- Write: `~/.claude/memory/` (Tier 3 memory)
- Reference: `~/.claude/agents/`, `~/.claude/skills/`

### Desktop Environment
- Uses same global `~/.claude/` as CLI
- Can read/write Tier 3 memory
- Can reference all agent/skill files

### Cowork Environment
- Project root: `C:\Users\danch\Documents\docker_projects\`
- Project memory: `.claude/` subdirectory
- Skills: `.claude/skills-main/` (shared library)
- Instructions: `.claude/webClaude/instructions.md`
```

### Level 2: Vault Documents → .claude Files

Create bidirectional links:

```markdown
# In 11-Skills-Library.md:
See actual definitions at:
- [[PDF Skills|file:///C:\Users\danch\.claude\skills\qc-gate\SKILL.md]]
- [[pptx Skills|file:///C:\Users\danch\Documents\docker_projects\.claude\skills-main\pptx\SKILL.md]]
```

### Level 3: Tier 2 Project Memory → Tier 3 Global Memory

Link crypto-league-v2 project memory to global context:

```markdown
# In crypto-league-v2/.claude/CLAUDE.md
See global context at:
- GLOSSARY.md (Tier 3): [[Trading terminology|file:///.claude\memory\GLOSSARY.md]]
- DECISIONS.md (Tier 3): [[System decisions|file:///.claude\memory\DECISIONS.md]]
- LEARNINGS.md (Tier 3): [[Trading patterns|file:///.claude\memory\LEARNINGS.md]]
```

---

## Implementation: 4-Step Unification

### Step 1: Create Integration Documents (Do Now)

Create these 4 new vault documents:

1. **10-Agent-Registry.md** — Index of all agents
   - Completion-Auditor
   - Truth-Checker
   - Verification-Checker
   - Links to actual files
   - What each does

2. **11-Skills-Library.md** — Organized skill index
   - By category (Core, API, Creative, Enterprise, Developer)
   - 70+ skills catalogued
   - What each skill does
   - Links to SKILL.md files in both locations
   - Example usage

3. **12-Scheduled-Tasks.md** — Automation index
   - All 6 scheduled tasks
   - What each does
   - How often runs
   - Where the SKILL.md files live

4. **13-Project-Specific-Docs.md** — Project memory index
   - crypto-league-v2 memory files (50+ phase docs)
   - docker_projects documentation
   - Links to all .claude/memory/ directories

### Step 2: Create Environment Connector Documents

1. **14-CLI-Environment-Map.md** — Complete CLI setup
   - Root directory: ~/.claude/
   - Configuration files
   - How to access agents, skills, scheduled-tasks
   - Tier 3 memory location
   - Commands to use

2. **15-Desktop-Environment-Map.md** — Desktop setup
   - Same as CLI (shared .claude/)
   - Settings UI configuration
   - Where to find everything
   - How it integrates with Desktop app

3. **16-Cowork-Environment-Map.md** — Project automation
   - Root: Documents/docker_projects/
   - .claude/ subdirectory structure
   - skills-main/ library
   - How to use with automation

### Step 3: Create Consolidation Index

**17-Unified-Documentation-Index.md** — Master index

```markdown
# Unified Documentation Index

## By Type
- [[Agents|10-Agent-Registry.md]]
- [[Skills|11-Skills-Library.md]]
- [[Scheduled Tasks|12-Scheduled-Tasks.md]]
- [[Project Memory|13-Project-Specific-Docs.md]]

## By Environment
- [[CLI Environment|14-CLI-Environment-Map.md]]
- [[Desktop Environment|15-Desktop-Environment-Map.md]]
- [[Cowork Environment|16-Cowork-Environment-Map.md]]

## Quick Links
- Global Memory: [[PERSONAL|.claude/memory/PERSONAL.md]], [[GLOSSARY|.claude/memory/GLOSSARY.md]], etc.
- CLI Config: [[Global CLAUDE.md|.claude/CLAUDE.md]]
- Project Config: [[crypto-league-v2|Documents/crypto-league-v2/.claude/CLAUDE.md]]
```

### Step 4: Create Update Procedures

**18-Documentation-Maintenance.md** — How to keep it current

```markdown
# Documentation Maintenance

## When You Add a New...

### Agent
1. Save to `.claude/agents/` with AGENT-NAME.md
2. Add entry to 10-Agent-Registry.md
3. Link from appropriate environment doc (14, 15, or 16)
4. Add to GLOSSARY.md if new term

### Skill
1. Save to appropriate skills location
2. Add entry to 11-Skills-Library.md (correct category)
3. Link from appropriate environment doc
4. Note dependencies/references

### Scheduled Task
1. Create SKILL.md in `.claude/scheduled-tasks/TASK-NAME/`
2. Add entry to 12-Scheduled-Tasks.md
3. Document timing and purpose
4. Link from 16-Cowork-Environment-Map.md

### Project Phase/Learning
1. Save to `project/.claude/memory/` with clear name
2. Add entry to 13-Project-Specific-Docs.md
3. Update LEARNINGS.md if new pattern discovered
4. Update DECISIONS.md if decision made

## Monthly Maintenance
- [ ] Run discovery scan (find new .claude directories)
- [ ] Update 13-Project-Specific-Docs.md with new phase files
- [ ] Review agents/skills/tasks for deprecation
- [ ] Check links still valid
- [ ] Update GLOSSARY.md with new terminology
```

---

## Linking Implementation Details

### Wiki-Style Links in Obsidian
```markdown
[[Target Name|relative/path/to/file.md]]
[[Agent Registry|10-Agent-Registry.md]]
[[Skills|11-Skills-Library.md]]
```

### File Links to .claude Directories
```markdown
For internal .claude files:
[[GLOSSARY|../../../.claude/memory/GLOSSARY.md]]
[[completion-auditor|../../../.claude/agents/completion-auditor.md]]

For project .claude files:
[[crypto-league memory|../../../../Documents/crypto-league-v2/.claude/CLAUDE.md]]
[[skills-main|../../../../Documents/docker_projects/.claude/skills-main/README.md]]
```

### Visual Organization in Vault

```
Claude-Control-Plane/ (Vault Root)
├── 📄 00-START-HERE.md
├── 📄 INDEX.md
├── 📄 01-Environment-Overview.md
│
├── 🔵 TIER 0: CORE SYSTEM
├── 📄 02-Claude-Directory-Registry.md
├── 📄 03-Project-Inventory.md
├── 📄 04-Unified-Memory-System.md
├── 📄 05-Discovery-Process.md
├── 📄 06-Configuration-Guide.md
│
├── 🟢 TIER 0: STATUS & PLANNING
├── 📄 07-Discovery-Summary.md
├── 📄 08-Session-Summary.md
│
├── 🔴 INTEGRATION LAYER (NEW)
├── 📄 09-Integration-Guide.md ← You are here
├── 📄 10-Agent-Registry.md (TO CREATE)
├── 📄 11-Skills-Library.md (TO CREATE)
├── 📄 12-Scheduled-Tasks.md (TO CREATE)
├── 📄 13-Project-Specific-Docs.md (TO CREATE)
├── 📄 14-CLI-Environment-Map.md (TO CREATE)
├── 📄 15-Desktop-Environment-Map.md (TO CREATE)
├── 📄 16-Cowork-Environment-Map.md (TO CREATE)
├── 📄 17-Unified-Documentation-Index.md (TO CREATE)
├── 📄 18-Documentation-Maintenance.md (TO CREATE)
│
└── 🟠 REFERENCE
    └── All files link back to actual .claude directories
```

---

## File Location Reference

### Where Everything Lives

| Category | CLI Location | Project Location | Vault Links |
|----------|---|---|---|
| **Agents** | `~/.claude/agents/` | N/A | 10-Agent-Registry.md |
| **Skills** | `~/.claude/skills/` | `.claude/skills-main/` | 11-Skills-Library.md |
| **Scheduled Tasks** | `~/.claude/scheduled-tasks/` | N/A | 12-Scheduled-Tasks.md |
| **Project Memory** | N/A | `.claude/memory/` | 13-Project-Specific-Docs.md |
| **Global Memory** | `~/.claude/memory/` | Links to global | Via all docs |
| **Tier 2 Context** | `~/.claude/CLAUDE.md` | `.claude/CLAUDE.md` | 14, 15, 16 |

---

## Quick Start: Using the Integration

### For CLI Work
1. Open vault → Click [[14-CLI-Environment-Map|14-CLI-Environment-Map.md]]
2. Find what you need (agents, skills, tasks)
3. Click link to jump to .claude file location
4. Make changes, update vault documentation

### For Desktop Work
1. Open vault → Click [[15-Desktop-Environment-Map|15-Desktop-Environment-Map.md]]
2. Same as CLI (shares .claude directory)
3. Navigate, reference, update

### For Cowork/Project Work
1. Open vault → Click [[16-Cowork-Environment-Map|16-Cowork-Environment-Map.md]]
2. Access project-specific skills and memory
3. Reference phase-specific docs from [[13-Project-Specific-Docs|13-Project-Specific-Docs.md]]
4. Update project memory as you work

### For Learning Across Projects
1. Open vault → Click [[11-Skills-Library|11-Skills-Library.md]]
2. Find similar patterns across 70+ skills
3. Reference [[LEARNINGS|.claude/memory/LEARNINGS.md]] for cross-project patterns
4. Add new patterns as you discover them

---

## Benefits of This System

✅ **Single Source of Truth** — All docs organized in vault, linked to actual files
✅ **Environment Agnostic** — Works across CLI, Desktop, Cowork
✅ **Discoverable** — Find agents, skills, tasks by browsing vault
✅ **Maintainable** — Update vault when you change .claude files
✅ **Scalable** — Add new agents/skills/tasks; update vault reference
✅ **Contextual** — Jump from vault to actual .claude files instantly
✅ **Memory Integration** — Tier 3 memory embedded in every integration point

---

## Next Steps

### Create These 9 Documents (In Order)
1. ✅ 09-Integration-Guide.md (THIS FILE)
2. ⏳ 10-Agent-Registry.md
3. ⏳ 11-Skills-Library.md
4. ⏳ 12-Scheduled-Tasks.md
5. ⏳ 13-Project-Specific-Docs.md
6. ⏳ 14-CLI-Environment-Map.md
7. ⏳ 15-Desktop-Environment-Map.md
8. ⏳ 16-Cowork-Environment-Map.md
9. ⏳ 17-Unified-Documentation-Index.md
10. ⏳ 18-Documentation-Maintenance.md

### Update INDEX.md
Add new "Integration Layer" section pointing to documents 10-18

### Test Links
Once created, verify all wiki-links work in Obsidian

---

## Related Documentation

- [[01-Environment-Overview|01-Environment-Overview.md]] — How three environments work
- [[02-Claude-Directory-Registry|02-Claude-Directory-Registry.md]] — All .claude locations
- [[04-Unified-Memory-System|04-Unified-Memory-System.md]] — Three-tier memory
- [[GLOSSARY|.claude/memory/GLOSSARY.md]] — Terminology
- [[DECISIONS|.claude/memory/DECISIONS.md]] — System decisions

---

**Status:** Framework complete. Documents 10-18 ready to be created.  
**Estimated Time:** 2-3 hours to create all linking documents.  
**Maintenance:** Monthly discovery + quarterly link audits.

