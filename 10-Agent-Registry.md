# Agent Registry

**Status:** 🟢 Complete  
**Last Updated:** 2026-04-11  
**Purpose:** Catalog of all Claude agents with descriptions and file locations

---

## Overview

Agents are specialized Claude processes that run autonomously or on demand. Your system has **3 custom agents** all located in the global CLI environment.

All agents follow a standard SKILL.md format and are discoverable through [[09-Integration-Guide|the integration system]].

---

## Custom Agents (3)

### 1. Completion-Auditor

**File Location:** `C:\Users\danch\.claude\agents\completion-auditor.md`

**Purpose:** Quality verification and completion checking  
**Type:** Standalone agent  
**Trigger:** Manual or scheduled  
**Last Modified:** 2026-04-11

**What It Does:**
- Audits task completion quality
- Verifies deliverables meet criteria
- Flags incomplete or substandard work
- Generates audit reports

**Related Tier 3 Memory:**
- See [[DECISIONS|../../../.claude/memory/DECISIONS.md]] for quality standards
- See [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] for completion criteria

**Integration Links:**
- Scheduled via: [[12-Scheduled-Tasks|Task Scheduler (12-Scheduled-Tasks.md)]]
- Environment: [[14-CLI-Environment-Map|CLI (14-CLI-Environment-Map.md)]]
- Framework: [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]

---

### 2. Truth-Checker

**File Location:** `C:\Users\danch\.claude\agents\truth-checker.md`

**Purpose:** Fact validation and accuracy verification  
**Type:** Verification agent  
**Trigger:** Manual or chained from other agents  
**Last Modified:** 2026-04-11

**What It Does:**
- Validates facts and claims
- Cross-references against sources
- Identifies contradictions or errors
- Produces verification reports

**Related Tier 3 Memory:**
- See [[DECISIONS|../../../.claude/memory/DECISIONS.md]] for verification standards
- See [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] for fact terminology

**Integration Links:**
- Used by: Completion-Auditor (chains to this)
- Environment: [[14-CLI-Environment-Map|CLI (14-CLI-Environment-Map.md)]]
- Framework: [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]

**Example Chain:**
```
User Request
    ↓
Completion-Auditor (checks format/structure)
    ↓
Truth-Checker (validates facts)
    ↓
Report Generated
```

---

### 3. Verification-Checker

**File Location:** `C:\Users\danch\.claude\agents\verification-checker.md`

**Purpose:** Multi-pass verification and quality assurance  
**Type:** QA/Validation agent  
**Trigger:** Manual or automated quality gates  
**Last Modified:** 2026-04-11

**What It Does:**
- Runs comprehensive verification passes
- Checks against multiple criteria simultaneously
- Identifies edge cases and exceptions
- Ensures compliance with standards
- Generates detailed verification reports

**Multi-Pass Process:**
1. **Syntax Check** — Format, structure, formatting
2. **Content Check** — Completeness, accuracy, relevance
3. **Reference Check** — Links, citations, sources
4. **Compliance Check** — Policy alignment, standards adherence

**Related Tier 3 Memory:**
- See [[DECISIONS|../../../.claude/memory/DECISIONS.md]] for compliance standards
- See [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] for edge cases found
- See [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] for verification terminology

**Integration Links:**
- Used in: [[12-Scheduled-Tasks|QC Gate tasks (12-Scheduled-Tasks.md)]]
- Environment: [[14-CLI-Environment-Map|CLI (14-CLI-Environment-Map.md)]]
- Framework: [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]

---

### 4. Work Router

**File Location:** `C:\Users\danch\.claude\agents\work-router.md`

**Purpose:** Meta-agent that routes ALL work through Obsidian-first workflow  
**Type:** Router/Gatekeeper  
**Trigger:** Intercepts all work requests  
**Last Modified:** 2026-04-12 (updated with context selector)

**What It Does:**
- Step 1: Checks Obsidian vault for specs + SELECT TIER 3 CONTEXT (via context-selector)
- Step 2: Routes to GSD Framework if complex work
- Step 3: Analyzes skill composition
- Step 4: Plans Obsidian integration
- Step 5: Routes to execution agent with full context
- Post: Validates completeness (Obsidian updated? Memory synced? Skills registered?)

**Related Tier 3 Memory:**
- See [[DECISIONS|../../../.claude/memory/DECISIONS.md]] (Full Autonomy, Obsidian Control Plane)
- See [[PERSONAL|../../../.claude/memory/PERSONAL.md]] (System-First preference)

**Integration Links:**
- Environment: [[14-CLI-Environment-Map|CLI (14-CLI-Environment-Map.md)]]
- Calls: [[#5-Context-Selector|Context Selector agent (below)]]
- Part of: [[23-Context-Bloat-Prevention|Context Bloat Prevention System (23-Context-Bloat-Prevention.md)]]

---

### 5. Context Selector

**File Location:** `C:\Users\danch\.claude\agents\context-selector.md`

**Purpose:** Smart Tier 3 context loading based on work request analysis  
**Type:** Utility agent (called by Work Router)  
**Trigger:** Invoked by Work Router at Step 1  
**Last Modified:** 2026-04-12

**What It Does:**
- Analyzes work request to determine primary focus
- Uses work-type matrix (7 categories: trading, infrastructure, documentation, security, operations, strategic, troubleshooting)
- Returns recommended Tier 3 files to load
- Always includes: PERSONAL.md, DECISIONS.md, GLOSSARY.md
- Conditionally adds: LEARNINGS.md sections (trading/docker/etc.)
- Never auto-loads: Archives (LEARNINGS_FULL.md, DECISIONS_ARCHIVE.md)

**Selection Matrix:**
- Trading → trading patterns + KPIs
- Infrastructure → docker patterns + architecture
- Operations → KPIs + briefings only
- Security → reliability patterns + decisions
- Documentation → project patterns
- Strategic → all current patterns
- Troubleshooting → targeted selection

**Integration Links:**
- Called by: [[#4-Work-Router|Work Router (above)]]
- Uses: [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] (smart selection)
- Part of: [[23-Context-Bloat-Prevention|Context Bloat Prevention System (23-Context-Bloat-Prevention.md)]]

**Related Tier 3 Memory:**
- See [[PERSONAL|../../../.claude/memory/PERSONAL.md]] (importance tags)
- See [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] (available patterns)

---

## Agent Categories

### By Purpose
- **Quality Control:** Completion-Auditor, Verification-Checker
- **Accuracy:** Truth-Checker

### By Trigger Type
- **Manual:** All three can be run on-demand
- **Scheduled:** Can be triggered by [[12-Scheduled-Tasks|scheduled tasks]]
- **Chained:** Can invoke other agents (Truth-Checker often chained from Completion-Auditor)

### By Complexity
- **Simple:** Truth-Checker (single purpose)
- **Medium:** Completion-Auditor (multiple checks)
- **Complex:** Verification-Checker (multi-pass, many criteria)

---

## Using Agents

### Quick Start

1. **Manual Invocation:**
   ```powershell
   claude run --skill completion-auditor --input "deliverable to check"
   ```

2. **Via Scheduled Tasks:**
   See [[12-Scheduled-Tasks|Scheduled Tasks document]] for how to trigger agents automatically

3. **As Part of Workflow:**
   Chain agents together in [[16-Cowork-Environment-Map|Cowork automation (16-Cowork-Environment-Map.md)]]

### Integration with Other Systems

**With Skills:**
- Agents can invoke [[11-Skills-Library|skills]] during execution
- Skills can report results back to agents

**With Project Context:**
- Agents read Tier 2 context from [[13-Project-Specific-Docs|project .claude/ directories]]
- Store results in [[13-Project-Specific-Docs|project memory]]

**With Global Memory:**
- All agents access [[04-Unified-Memory-System|Tier 3 global memory]]
- Read: GLOSSARY, DECISIONS, LEARNINGS, PERSONAL
- Update: LEARNINGS if new patterns discovered

---

## Agent Architecture

All three agents follow the **SKILL.md** standard format:

```markdown
# Agent Name

**Type:** Agent  
**Trigger:** Manual/Scheduled/Chained  
**Environment:** CLI/Desktop/Cowork  

## Description
[What the agent does]

## Implementation
[How it works internally]

## Input/Output
[What it accepts and returns]

## Integration
[How it connects to other systems]
```

See actual definitions:
- [[completion-auditor|../../../.claude/agents/completion-auditor.md]]
- [[truth-checker|../../../.claude/agents/truth-checker.md]]
- [[verification-checker|../../../.claude/agents/verification-checker.md]]

---

## Agent Execution Flow

```
┌─────────────────────────────────────────┐
│      User/System Trigger                │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│    Load Agent SKILL Definition           │
│  (from .claude/agents/*.md)              │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│    Access Tier 3 Global Memory           │
│  (PERSONAL, GLOSSARY, DECISIONS, etc)   │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│    Execute Agent Logic                   │
│  (may invoke skills or chain to other)   │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│    Store Results                         │
│  (in Tier 2 project memory or report)    │
└──────────────┬──────────────────────────┘
               │
               ↓
┌─────────────────────────────────────────┐
│    Update Tier 3 Memory if Needed        │
│  (add new patterns to LEARNINGS)         │
└─────────────────────────────────────────┘
```

---

## Related Documentation

### In This Vault
- [[09-Integration-Guide|Integration Guide]] - How agents fit into the system
- [[12-Scheduled-Tasks|Scheduled Tasks]] - How agents are triggered automatically
- [[14-CLI-Environment-Map|CLI Environment]] - Where agents live
- [[04-Unified-Memory-System|Unified Memory]] - How agents access shared context

### In .claude Directories
- Actual agent files: `C:\Users\danch\.claude\agents\`
- Global memory: `C:\Users\danch\.claude\memory\`
- Execution logs: Check output of each agent run

### Tier 3 Global Memory
- [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] - Agent terminology
- [[DECISIONS|../../../.claude/memory/DECISIONS.md]] - Agent execution policies
- [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] - Patterns from agent runs

---

## Next Steps

1. ✅ **Agents Documented** — All 3 catalogued
2. ⏳ **Create Agent Chains** — Link agents together for complex workflows
3. ⏳ **Schedule Regular Runs** — Set up [[12-Scheduled-Tasks|scheduled execution]]
4. ⏳ **Monitor Performance** — Track agent success/failure rates

---

**Created:** 2026-04-11  
**Framework:** [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]  
**Environment:** [[14-CLI-Environment-Map|CLI (14-CLI-Environment-Map.md)]]

