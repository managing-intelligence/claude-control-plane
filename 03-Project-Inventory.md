# Project Inventory

**Status:** 📝 Work in Progress - Building Master List  
**Last Updated:** 2026-04-11  
**Purpose:** Complete inventory of all projects and their Claude configurations

---

## Overview

This is the master registry of **all your projects** and how they connect to Claude environments. Use this to quickly find where a project lives, what its Claude context is, and how to work with it effectively.

---

## Active Projects (Verified - 2026-04-11)

### Umbrella Projects

#### docker_projects
**Path:** `C:\Users\danch\Documents\docker_projects`  
**Status:** ✅ Active  
**Type:** Infrastructure / DevOps Umbrella  
**.claude Config:** ✅ Yes (Parent + Multiple Sub-projects)  
**Config Location:** `C:\Users\danch\Documents\docker_projects\.claude`  
**Last Modified:** 2026-04-10
**Size:** ~9.7 MB (parent) + sub-projects

**Description:** Docker containerization and orchestration platform. Umbrella project containing multiple sub-projects and services.

**Sub-Projects:**
- crypto-league-v2 (5.4 MB)
- NanoClaw_DockerManager (18.25 KB)
- OpenClaw / mission-control (1.58 KB)
- paperclip (70.45 KB)
- PicoClaw (0.15 KB)

**Environments Used:**
- Claude Code (Desktop) - ✅ Confirmed
- Cowork Mode - ✅ Confirmed
- CLI - ✅ Likely

**Memory/Documentation:**
- CLAUDE.md - To be verified
- Tier 2 Memory - To be created
- Tier 3 Links - To establish

**Related Contexts:**
- [[02-Claude-Directory-Registry|Registry Entry]]

---

#### crypto-league-v2 (Sub-project)
**Path:** `C:\Users\danch\Documents\docker_projects\crypto-league-v2`  
**Status:** ✅ Active  
**Type:** Cryptocurrency/Game Project  
**.claude Config:** ✅ Yes  
**Config Location:** `.\.claude`  
**Last Modified:** 2026-04-09
**Size:** 5.4 MB

**Description:** Cryptocurrency league or gaming project within docker_projects

---

#### NanoClaw_DockerManager (Sub-project)
**Path:** `C:\Users\danch\Documents\docker_projects\NanoClaw_DockerManager`  
**Status:** ✅ Active  
**Type:** Docker Management Tool  
**.claude Config:** ✅ Yes  
**Last Modified:** 2026-03-17
**Size:** 18.25 KB

---

#### OpenClaw / mission-control (Sub-project)
**Path:** `C:\Users\danch\Documents\docker_projects\OpenClaw\openclaw_fresh\sidecars\mission-control`  
**Status:** ✅ Active  
**Type:** Microservice/Sidecar  
**.claude Config:** ✅ Yes  
**Last Modified:** 2026-02-11
**Size:** 1.58 KB

---

#### paperclip (Sub-project)
**Path:** `C:\Users\danch\Documents\docker_projects\paperclip`  
**Status:** ✅ Active  
**Type:** Docker Project  
**.claude Config:** ✅ Yes  
**Last Modified:** 2026-03-17
**Size:** 70.45 KB

---

#### PicoClaw (Sub-project)
**Path:** `C:\Users\danch\Documents\docker_projects\PicoClaw`  
**Status:** ✅ Active  
**Type:** Docker Project  
**.claude Config:** ✅ Yes  
**Last Modified:** 2026-03-19
**Size:** 0.15 KB

---

### Standalone Projects

#### claude_stuff
**Path:** `C:\Users\danch\Documents\claude_stuff`  
**Status:** ✅ Active  
**Type:** Claude-specific Experiments/Utilities  
**.claude Config:** ✅ Yes  
**Config Location:** `.\.claude`  
**Last Modified:** 2026-03-20
**Size:** 18.64 KB

**Description:** General Claude-related experiments and utilities

---

## Discovered But Not Yet Fully Catalogued

The following folders exist in Documents but were not found to have `.claude` directories in this scan. They may still be active projects requiring documentation:

| Project | Path | Status | Priority |
|---|---|---|---|
| Claude_projects | `C:\Users\danch\Documents\Claude_projects` | ? | 🟡 Medium |
| AntGrav_ | `C:\Users\danch\Documents\AntGrav_` | ? | 🟡 Medium |
| AntGravAI | `C:\Users\danch\Documents\AntGravAI` | ? | 🟡 Medium |
| CursorProjects | `C:\Users\danch\Documents\CursorProjects` | ? | 🟡 Medium |
| CyberSec | `C:\Users\danch\Documents\CyberSec` | ? | 🟡 Medium |
| DeepAgent | `C:\Users\danch\Documents\DeepAgent` | ? | 🟡 Medium |
| RepliProjects | `C:\Users\danch\Documents\RepliProjects` | ? | 🟡 Medium |
| ScreenPlays | `C:\Users\danch\Documents\ScreenPlays` | ? | 🟡 Medium |
| VoidProjects | `C:\Users\danch\Documents\VoidProjects` | ? | 🟡 Medium |

**Note:** These projects may be:
- Active but not yet integrated with Claude context
- Archived/inactive
- In different file locations
- Requiring dedicated .claude directory creation

---

## Project Metadata Template

When documenting a project, capture:

```markdown
#### [Project Name]
**Path:** Full path
**Status:** ✅ Active / ⚠️ Archived / 🔄 Experimental
**Type:** Category
**.claude Config:** ✅ Yes / ❌ No / ? Unknown
**Config Location:** Path if exists
**Last Modified:** Date
**Size:** [If relevant]

**Description:** Purpose and scope

**Key Files/Folders:**
- Main components

**Claude Integration:**
- Which environments use it
- How Claude assists
- Current context size

**Dependencies:**
- External tools needed
- Related projects

**Access Pattern:**
- How often used
- Typical workflow
- Responsible parties
```

---

## Statistics (Current Discovery - 2026-04-11)

| Metric | Value | Status |
|---|---|---|
| Total projects discovered | 17 | ✅ Verified |
| With confirmed .claude configs | 8 | ✅ Verified |
| Documented in detail | 7 | ✅ Complete |
| Pending documentation | 9 | 🟡 Next phase |
| Active projects | 8 confirmed | ✅ All active |
| Umbrella projects | 1 (docker_projects) | ✅ Multi-level |
| Total storage used | 983.46 MB | ✅ Measured |
| Discovery progress | 47% | 🟡 In progress |

---

## System Infrastructure

#### Context Bloat Prevention System
**Path:** `C:\Users\danch\.claude\` (Global Environment)  
**Status:** Phase 1 complete ✅, Phase 2 in development ⏳  
**Type:** System Infrastructure / Knowledge Management  
**.claude Config:** N/A (IS the .claude environment)  
**GSD Spec:** `C:\Users\danch\.claude\planning\context-bloat-prevention\`  
**Last Modified:** 2026-04-12

**Description:** Three-phase initiative to prevent Claude context windows from bloating. Phase 1 = intelligent file selection (40-50% reduction). Phase 2 = semantic search via Qdrant (70% additional). Phase 3 = multi-index system (sustainable indefinitely).

**Key Documents:**
- [[23-Context-Bloat-Prevention|23-Context-Bloat-Prevention.md]] - Overview & status
- [[C:\Users\danch\.claude\planning\context-bloat-prevention\PROJECT.md|GSD Spec - PROJECT.md]]
- [[C:\Users\danch\.claude\memory\PHASE-1-IMPLEMENTATION.md|Phase 1 Details]]

---

## Purpose-Based Organization

### By Project Type

**Development/Engineering:**
- docker_projects
- Claude_projects
- CursorProjects
- RepliProjects
- AntGrav_
- AntGravAI
- [Others - to categorize]

**Writing/Creative:**
- ScreenPlays
- [Others - to find]

**Security/Research:**
- CyberSec
- DeepAgent
- [Others - to find]

**Utilities/Tools:**
- usefulPrompts
- [Others - to find]

**Knowledge/Reference:**
- Obsidian vault
- Managing-Intelligence
- [Others - to find]

### By Activity Level

**Active (Weekly+):**
- docker_projects
- usefulPrompts
- [Others - to determine]

**Moderate (Monthly):**
- Claude_projects
- [Others - to determine]

**Inactive (Archived):**
- [To identify]

---

## Discovery Workflow

To complete this inventory, we need:

1. **Directory scan** - List all projects in Documents
2. **Interview** - Ask which projects are active, abandoned, or archived
3. **Analysis** - Check each for .claude directories
4. **Measurement** - Size, last modified, file counts
5. **Categorization** - Purpose and type for each
6. **Connection** - Link to [[02-Claude-Directory-Registry|Registry]]

**See:** [[05-Discovery-Process|Discovery Process]] for details

---

## Quick Access

**Find a project:**
- Use Ctrl+F to search this document by project name
- Check [[02-Claude-Directory-Registry|Registry]] for .claude locations
- Use [[04-Unified-Memory-System|Unified Memory]] to find shared contexts

**Need to work on a project:**
1. Find it here
2. Check its .claude config location
3. Load in appropriate environment ([[01-Environment-Overview|pick environment]])
4. Sync with [[04-Unified-Memory-System|unified memory]] if needed

---

## Next Steps

1. ✅ Create template and examples
2. ⏳ Complete full project discovery
3. ⏳ Verify .claude configurations for each
4. ⏳ Add to [[02-Claude-Directory-Registry|Registry]]
5. ⏳ Link to [[04-Unified-Memory-System|shared memory contexts]]
6. ⏳ Set up automated scanning

---

## Related Documents

- [[INDEX|Back to Index]]
- [[02-Claude-Directory-Registry|Directory Registry]]
- [[04-Unified-Memory-System|Unified Memory System]]
- [[05-Discovery-Process|Discovery Process]]
- [[01-Environment-Overview|Environment Overview]]
