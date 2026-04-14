# Discovery Process: Finding & Documenting All .claude Locations

**Status:** 📝 Process Definition  
**Last Updated:** 2026-04-11  
**Purpose:** Systematic method to discover all .claude directories and incomplete projects

---

## Overview

This document defines the **systematic process** for discovering, cataloguing, and integrating all .claude directories and Claude-related configurations across your system.

Currently, we know of only **3-4 .claude locations** when there are likely **20+ more** hidden throughout your projects.

---

## Discovery Workflow

### Phase 1: Automated Filesystem Scan ⚙️

**Goal:** Find all .claude directories systematically  
**Tools:** PowerShell / Bash  
**Estimated Time:** 5-10 minutes

#### Step 1: Recursive Directory Search

```powershell
# PowerShell command to find all .claude directories

$results = Get-ChildItem -Path "C:\Users\danch" -Filter ".claude" -Directory -Recurse -ErrorAction SilentlyContinue

$results | ForEach-Object {
    [PSCustomObject]@{
        Path = $_.FullName
        Created = $_.CreationTime
        Modified = $_.LastWriteTime
        Size = (Get-ChildItem $_.FullName -Recurse | Measure-Object -Property Length -Sum).Sum
    }
} | Export-Csv -Path "C:\Users\danch\claude-discovery.csv" -NoTypeInformation

# Display results
$results | ForEach-Object { $_.FullName }
```

**Output:** All .claude directories with their paths and timestamps

**Store results in:** `C:\Users\danch\claude-discovery.csv`

---

#### Step 2: Search for Claude-Related Config Files

```powershell
# Find CLAUDE.md, claude.yaml, claude.json, etc.

Get-ChildItem -Path "C:\Users\danch\Documents" -Include "CLAUDE.md", "claude.*", ".claude*" -Recurse -ErrorAction SilentlyContinue | 
    Select-Object FullName, LastWriteTime, Length |
    Export-Csv -Path "C:\Users\danch\claude-configs.csv" -NoTypeInformation
```

---

### Phase 2: Manual Verification 👀

**Goal:** Verify scan results and check for false negatives  
**Time:** 15-30 minutes

#### Step 1: Review Each Found Directory

For each .claude directory found:

```markdown
- [ ] Verify path is valid
- [ ] Check parent project name
- [ ] Check modification date (active?)
- [ ] List contents (what's stored here?)
- [ ] Check for CLAUDE.md or similar
- [ ] Determine project purpose
- [ ] Note any special configs
```

#### Step 2: Check Known Projects

Go through [[03-Project-Inventory|Project Inventory]] and manually check each active/moderate project:

```
For each project:
- [ ] Navigate to project folder
- [ ] Look for .claude/ subdirectory
- [ ] If not found, check parent directories
- [ ] Check for CLAUDE.md in project root
- [ ] Check for recent .claude files
```

**Known projects to check:**
- docker_projects ✅ (already known)
- usefulPrompts ✅ (already known)
- Claude_projects
- Claude_stuff
- Claude_
- AntGrav_
- AntGravAI
- CursorProjects
- RepliProjects
- CyberSec
- DeepAgent
- ScreenPlays
- VoidProjects
- [+30 others in Documents folder]

---

### Phase 3: Interview & Context Extraction 💭

**Goal:** Understand the purpose and status of each project/directory  
**Time:** 30-60 minutes

**Questions to answer for each .claude location:**

```yaml
Project Information:
  - What is the project about?
  - When was it last actively worked on?
  - Is it still in use?
  - Status: Active / Archived / Experimental?

Claude Integration:
  - Which Claude environment primarily uses it?
  - What context is stored here?
  - How much does Claude understand about it?
  - Any special integrations?

Related Systems:
  - Does it connect to other projects?
  - Are there dependent projects?
  - External integrations?

Maintenance:
  - Who maintains it?
  - How often is it updated?
  - Any known issues or tech debt?

Documentation:
  - CLAUDE.md exists? Quality?
  - Other documentation?
  - Knowledge needs consolidation?
```

---

### Phase 4: Consolidation & Documentation 📋

**Goal:** Add all findings to the vault  
**Time:** 30-45 minutes

#### Step 1: Update Directory Registry

For each discovered .claude directory, add entry to [[02-Claude-Directory-Registry|Directory Registry]]:

```markdown
### [Project Name]

**Location:** Full/path/to/.claude
**Type:** [CLI/Application/Project/Other]
**Status:** [Active/Archived/Experimental]
**Purpose:** [Brief description]
**Size:** [MB/GB]
**Contains:**
- [Key files]

**Access Pattern:**
- [How it's used]

**Last Modified:** [Date]

**Related Entries:**
- [[link|to other docs]]
```

#### Step 2: Update Project Inventory

Add comprehensive entries to [[03-Project-Inventory|Project Inventory]] for each project

#### Step 3: Link to Tier 2 Memory

Create/update `.claude/CLAUDE.md` in each project with:
- Project context
- Claude integration points
- Links to [[04-Unified-Memory-System|Unified Memory]]

---

## Tools & Scripts

### PowerShell Scanning Script

```powershell
# save as: C:\Users\danch\scan-claude-dirs.ps1

param(
    [string]$StartPath = "C:\Users\danch",
    [string]$OutputPath = "C:\Users\danch\claude-discovery.csv"
)

Write-Host "Scanning for .claude directories in $StartPath..."

$results = @()

Get-ChildItem -Path $StartPath -Filter ".claude" -Directory -Recurse -ErrorAction SilentlyContinue | ForEach-Object {
    $size = (Get-ChildItem $_.FullName -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum
    
    $results += [PSCustomObject]@{
        Path = $_.FullName
        ParentProject = Split-Path -Parent $_.FullName
        Created = $_.CreationTime
        Modified = $_.LastWriteTime
        SizeBytes = $size
        SizeMB = [math]::Round($size / 1MB, 2)
    }
}

Write-Host "Found $($results.Count) .claude directories"

$results | Format-Table -AutoSize
$results | Export-Csv -Path $OutputPath -NoTypeInformation

Write-Host "Results saved to: $OutputPath"
```

**Run:** `powershell -ExecutionPolicy Bypass -File C:\Users\danch\scan-claude-dirs.ps1`

---

## Discovery Checklist

### Initial Scan
- [ ] Run filesystem search for .claude directories
- [ ] Run search for CLAUDE.md and config files
- [ ] Export results to CSV
- [ ] Review for false positives/negatives

### Verification
- [ ] Check each directory found
- [ ] Verify parent project names
- [ ] Check modification dates
- [ ] List directory contents

### Interview
- [ ] Ask about each project's purpose
- [ ] Determine active status
- [ ] Identify dependencies
- [ ] Note any special details

### Documentation
- [ ] Update [[02-Claude-Directory-Registry|Directory Registry]]
- [ ] Update [[03-Project-Inventory|Project Inventory]]
- [ ] Create/update CLAUDE.md files
- [ ] Create [[04-Unified-Memory-System|Tier 2 Memory]] files

### Completion
- [ ] All directories documented
- [ ] All projects inventoried
- [ ] All links created
- [ ] [[08-Maintenance-Schedule|Maintenance schedule]] updated

---

## Expected Outcomes

After full discovery, we should have:

**Numbers:**
- 20-40+ .claude directories identified
- 15-30+ active projects documented
- Complete project-to-environment mapping
- Size analysis of memory usage

**Documentation:**
- ✅ [[02-Claude-Directory-Registry|Complete registry]]
- ✅ [[03-Project-Inventory|Full project inventory]]
- ✅ [[04-Unified-Memory-System|Tier 2 memory files]] in each project
- ✅ All interconnections mapped

**Systems:**
- ✅ Unified memory functioning
- ✅ Automated discovery process
- ✅ Regular maintenance schedule

---

## Timeline

**Quick Discovery (Skip interviews):**
- 1 hour total
- Automated scan + basic verification
- Suitable for immediate baseline

**Comprehensive Discovery (Full process):**
- 4-6 hours total
- All phases including interviews
- Complete understanding of system

**Recommended:** Start with quick discovery, then deeper dives per project as needed

---

## Ongoing Discovery

After initial full discovery, maintain continuous discovery with:

- **Weekly:** Check for new projects in Documents folder
- **Monthly:** Scan for new .claude directories
- **Quarterly:** Review and update all entries

---

## Related Documents

- [[INDEX|Back to Index]]
- [[02-Claude-Directory-Registry|Directory Registry]]
- [[03-Project-Inventory|Project Inventory]]
- [[08-Maintenance-Schedule|Maintenance Schedule]]
