cd C:\Users\danch\Documents\Claude-Control-Plane
mklink /D .claude "C:\Users\danch\.claude"
# Obsidian Setup Guide - Expand Graph to Entire System

**Purpose:** Configure Obsidian to show your ENTIRE Claude ecosystem in the graph view  
**Time to Setup:** 10-15 minutes  
**Plugins Needed:** 2-3 (free and official)

---

## 🎯 What This Does

After setup, your Obsidian graph will show:
- ✅ All vault documents (24 files)
- ✅ All .claude directories (configs, memories, agents)
- ✅ All project files (crypto-league-v2, docker_projects, etc.)
- ✅ All research files (TekAiBrain, data science)
- ✅ All interconnections between systems

**Result:** One unified graph showing your entire system!

---

## 📦 Setup Steps

### Step 1: Install Obsidian Plugins

1. **Open Obsidian** → Settings (bottom left gear icon)
2. Go to **Community Plugins** → "Browse"
3. Search for and install these:

#### **Plugin 1: Folder Note** (Optional but helpful)
- Search: `folder note`
- Install: By Aidenlx
- Purpose: Create index files for folders
- Enable after install

#### **Plugin 2: Local Graph Extended** (Recommended)
- Search: `local graph`
- Install: By Samuchan
- Purpose: Better local graph visualization
- Enable after install

#### **Plugin 3: Graph Analysis** (Optional)
- Search: `graph analysis`
- Install: By neilsustc
- Purpose: Analyze and visualize graph relationships
- Enable after install

### Step 2: Create Symbolic Link Folders (Windows Approach)

**Option A: Symlink .claude directory** (Recommended)
```cmd
cd C:\Users\danch\Documents\Claude-Control-Plane
mklink /D .claude "C:\Users\danch\.claude"
```

This creates a shortcut folder that Obsidian can read.

**Option B: Symlink docker_projects**
```cmd
cd C:\Users\danch\Documents\Claude-Control-Plane
mklink /D docker_projects "C:\Users\danch\Documents\docker_projects"
```

**Option C: Symlink ReplitProjects**
```cmd
cd C:\Users\danch\Documents\Claude-Control-Plane
mklink /D ReplitProjects "C:\Users\danch\Documents\ReplitProjects"
```

**Option D: Symlink PycharmProjects**
```cmd
cd C:\Users\danch\Documents\Claude-Control-Plane
mklink /D PycharmProjects "C:\Users\danch\PycharmProjects"
```

**How to run these commands:**
1. Press `Win + R` → Type `cmd` → Enter
2. Paste the command above
3. Press Enter
4. Close command prompt
5. Restart Obsidian (it may ask permission to access new folders)

### Step 3: Create Index Files for External Systems

I've created index files that will live IN the vault but reference external files:

**Create these files in the vault:**

#### **File 1: 20-External-Systems-Index.md**
```markdown
# External Systems Index

This file indexes all external directories linked into Obsidian.

## 📁 .claude Directory
- Location: `C:\Users\danch\.claude\` (symlinked as `./.claude`)
- Contains: Global config, memory, projects, agents, skills
- See: [[.claude/CLAUDE.md]] (if symlinked)

## 📁 docker_projects
- Location: `C:\Users\danch\Documents\docker_projects\` (symlinked)
- Contains: All project source code
- Key projects: crypto-league-v2, NanoClaw, OpenClaw, etc.

## 📁 ReplitProjects
- Location: `C:\Users\danch\Documents\ReplitProjects\` (symlinked)
- Contains: TekAiBrain AI research
- See: [[11-External-Projects-and-Research#tekaibrain]]

## 📁 PycharmProjects
- Location: `C:\Users\danch\PycharmProjects\` (symlinked)
- Contains: Data science work (DataBase, DA_test, etc.)
```

---

## 🔗 Enable Graph to Show External Files

1. **Vault Settings** → Settings (gear)
2. Go to **Core Plugins** → Find **Graph view**
3. Enable if not already enabled
4. Go back to **Settings** → **Files & Links**
5. In "Excluded files" - make sure the linked folders are NOT excluded

### If Graph Still Limited

Try this approach:

1. **Create an "External Connections" document** in the vault:

```markdown
# External Connections Map

This document links to key external files to make them appear in graph.

## Global Config
- [[.claude/CLAUDE.md]]

## Project Memories
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/MEMORY.md]]

## Trading System
- [[docker_projects/crypto-league-v2/docs/...]]

[Continue for all major files you want in the graph]
```

---

## 🎨 Better Visualization

After setup, your graph can be enhanced:

1. **Open Graph View** (top right, or Ctrl+G)
2. **Graph Settings** (gear icon in graph):
   - Adjust "Node Size" for visibility
   - Enable "Show All" to see everything
   - Increase "Max visible nodes" to 1000
   - Enable "Show attachments"
   - Adjust physics for better layout

---

## 🧪 Test Your Setup

After completing above steps:

1. **Open Obsidian**
2. **Press Ctrl+G** to open Graph view
3. **Look for:**
   - Vault documents (should be visible)
   - External folders (if symlinked correctly)
   - Files from .claude directory
   - Files from docker_projects

**If you see files:** ✅ Setup successful!  
**If you don't:** See troubleshooting below

---

## 🚨 Troubleshooting

### Symlinks not showing up
**Solution:**
1. Close Obsidian completely
2. Verify symlinks were created: `dir C:\Users\danch\Documents\Claude-Control-Plane`
3. Look for folders with `[junction]` or `<SYMLINK>` label
4. Restart Obsidian
5. Settings → About → Reinstall vault

### Too many files making graph slow
**Solution:**
1. Open Graph view
2. Settings gear → Reduce "Max visible nodes"
3. Or exclude certain file types in Settings

### External files appear but no connections showing
**Solution:**
1. Create index files that explicitly link to external content
2. Use `[[path/to/external/file.md]]` in vault documents
3. This creates explicit connections for the graph

---

## 📊 Alternative: Comprehensive Index Files

If symlinks don't work well, create detailed index files IN the vault:

**Create: 20-All-Project-Files.md**
- Lists every project's key files
- Links to them with [[../external/path/file.md]]
- Graph shows all these connections

**Create: 21-All-Memory-Files.md**
- Lists every memory file
- Links to them
- Shows memory structure

**Create: 22-All-Automation-Files.md**
- Lists every agent/task
- Links to them
- Shows automation structure

---

## 🎯 Ultimate Goal

After setup, your graph should look like:

```
CONTROL PLANE VAULT (center)
├── 24 vault documents (primary documents)
├── .claude directory (configs & memory)
├── docker_projects (all projects)
├── ReplitProjects (research)
└── PycharmProjects (data science)

All connected with:
- 100+ memory files
- 7 automation agents
- 23+ projects
- Cross-system relationships visible
```

**One unified, interconnected system visualized!**

---

## ✅ Recommended Setup (Easiest)

If symlinks feel too technical:

1. **Keep vault as-is**
2. **Create comprehensive index files** in vault:
   - `20-Projects-Complete-Index.md` (links to all projects)
   - `21-Agents-Complete-Index.md` (links to all agents)
   - `22-Memory-Complete-Index.md` (links to all memory files)
3. **Use Ctrl+K search** to find anything
4. **Use graph** to see document relationships

This gives you navigation without needing symlinks.

---

## 🔗 See Also

- [[MEMORY.md]] - Quick navigation
- [[19-Global-System-Map]] - System architecture
- [[09-System-Wide-Project-Registry]] - All projects
- [[10-Scheduled-Automation-Index]] - All agents

---

**Last Updated:** 2026-04-11  
**Difficulty:** Intermediate (symlinks) or Easy (index files)  
**Time Investment:** 15 minutes for huge payoff
