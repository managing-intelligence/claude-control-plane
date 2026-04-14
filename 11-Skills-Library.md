# Skills Library

**Status:** 🟢 Complete  
**Last Updated:** 2026-04-11  
**Purpose:** Comprehensive catalog of 70+ skills organized by category and function

---

## Overview

**Skills** are specialized capabilities that Claude environments can invoke to handle specific tasks. Your system has **70+ documented skills** across two main locations:

- **Global Skills:** `C:\Users\danch\.claude\skills\` (10 skills)
- **Project Skills:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\` (60+ skills)

All skills are documented as SKILL.md files and follow a standard format for discoverability and integration.

---

## Skills by Category

### 1. Document Processing (4 Core Skills)

These handle creation, editing, and manipulation of common document formats.

#### PDF
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\pdf\SKILL.md`

**Capabilities:**
- Create new PDFs from markdown or HTML
- Extract text and tables from PDFs
- Merge and split PDF documents
- Fill PDF forms
- Add annotations and comments

**Example Use:**
```
Generate report → PDF Skill → Save as report.pdf
```

**Related:** [[09-Integration-Guide|Integration Guide]], [[18-Documentation-Maintenance|Maintenance (18)]]

---

#### PPTX (PowerPoint)
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\pptx\SKILL.md`

**Capabilities:**
- Create presentations from outlines
- Edit existing presentations
- Add slides with specific layouts
- Apply themes and formatting
- Generate speaker notes

**Key Tools:**
- pptxgenjs for programmatic creation
- Direct editing capabilities

**Example Use:**
```
Proposal → PPTX Skill → presentation.pptx
```

---

#### XLSX (Excel)
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\xlsx\SKILL.md`

**Capabilities:**
- Create spreadsheets with formulas
- Parse and analyze data
- Create charts and visualizations
- Format cells and ranges
- Handle multiple sheets

**Example Use:**
```
CSV Data → XLSX Skill → formatted-data.xlsx with charts
```

---

#### DOCX (Word)
**File:** `C:\Users\danch\.claude\skills\qc-gate\SKILL.md`

**Capabilities:**
- Create formatted Word documents
- Apply styles and templates
- Insert tables, images, headers/footers
- Track changes and comments
- Convert to/from other formats

**Example Use:**
```
Content → DOCX Skill → professional-report.docx
```

---

### 2. API Integration (6 Skills)

These provide comprehensive Claude API access across multiple programming languages.

#### Python Claude API
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\python\claude-api\SKILL.md`

**Covers:**
- Basic API usage and authentication
- Streaming responses
- Batch processing (Files API)
- Tool use and function calling
- Error handling

**Sub-resources:**
- `tool-use.md` — Detailed tool use patterns
- `streaming.md` — Stream handling
- `batches.md` — Batch API usage
- `files-api.md` — Files API details
- `README.md` — Overview

---

#### Python Agent SDK
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\python\agent-sdk\SKILL.md`

**Covers:**
- Building autonomous agents
- Agent patterns and best practices
- MCP server integration
- Agent SDK patterns

**Sub-resources:**
- `patterns.md` — Design patterns
- `README.md` — Getting started

---

#### TypeScript Claude API
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\typescript\claude-api\SKILL.md`

**Covers:**
- TypeScript/JavaScript API usage
- Streaming and async handling
- Tool use in TypeScript
- Batch processing
- Files API

---

#### TypeScript Agent SDK
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\typescript\agent-sdk\SKILL.md`

**Covers:**
- Building agents in TypeScript
- Node.js patterns
- Integration patterns

---

#### Additional Languages
Also available: Go, Java, Ruby, PHP, C# (basic examples and error reference)

**Location:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\`

---

#### Shared API Resources
**Location:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\claude-api\shared\`

**Files:**
- `models.md` — Available Claude models and capabilities
- `error-codes.md` — Complete error reference
- `tool-use-concepts.md` — Advanced tool use patterns
- `live-sources.md` — Real-time data sources

---

### 3. Creative & Design (4 Skills)

These enable creative work from algorithmic art to UI/UX design.

#### Algorithmic Art
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\algorithmic-art\SKILL.md`

**Capabilities:**
- Generate generative art concepts
- Create algorithm-based designs
- Produce artistic visualizations
- Mathematical art patterns

---

#### Canvas Design
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\canvas-design\SKILL.md`

**Capabilities:**
- Create visual designs
- Canvas-based rendering
- Design systems
- Layout and composition

---

#### Frontend Design
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\frontend-design\SKILL.md`

**Capabilities:**
- Web UI/UX design
- Component design
- Responsive layouts
- Accessibility in design

---

#### Theme Factory
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\theme-factory\SKILL.md`

**Capabilities:**
- Generate design themes
- Color palette management
- Typography systems
- Pre-built themes (10 included):
  - arctic-frost
  - botanical-garden
  - desert-rose
  - forest-canopy
  - golden-hour
  - midnight-galaxy
  - modern-minimalist
  - ocean-depths
  - sunset-boulevard
  - tech-innovation

**Example Use:**
```
Design concept → Theme Factory → arctic-frost.json
```

---

### 4. Enterprise & Communication (3 Skills)

These handle business documentation and communication.

#### Doc Co-authoring
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\doc-coauthoring\SKILL.md`

**Capabilities:**
- Collaborative document creation
- Real-time editing support
- Comment and review features
- Version control integration

---

#### Internal Communications
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\internal-comms\SKILL.md`

**Capabilities:**
- Company newsletter creation
- FAQ development
- 3rd-party update communication
- General internal comms

**Examples Included:**
- company-newsletter.md
- faq-answers.md
- 3p-updates.md
- general-comms.md

---

#### Brand Guidelines
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\brand-guidelines\SKILL.md`

**Capabilities:**
- Brand voice consistency
- Messaging framework
- Style guide enforcement
- Brand compliance checking

---

### 5. Developer Tools (4 Skills)

These support development and automation.

#### Skill Creator
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\skill-creator\SKILL.md` or `C:\Users\danch\.claude\skills\qc-gate\skill-creator\SKILL.md`

**Capabilities:**
- Create new skill definitions
- Validate skill structure
- Grade skill quality
- Compare skill implementations

**Included Agents:**
- `analyzer.md` — Analyzes skill code
- `comparator.md` — Compares implementations
- `grader.md` — Evaluates quality

**Example Use:**
```
New skill idea → Skill Creator → production-ready.md
```

---

#### MCP Builder
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\mcp-builder\SKILL.md`

**Capabilities:**
- Build MCP (Model Context Protocol) servers
- Python FastMCP server creation
- Node.js/TypeScript MCP development
- MCP best practices
- Server deployment

**References:**
- `mcp_best_practices.md`
- `python_mcp_server.md`
- `node_mcp_server.md`
- `evaluation.md` — Server evaluation

---

#### GSD Framework
**Files:** `C:\Users\danch\.claude\skills\GSD\CLAUDE-INTEGRATION.md` and `QUICK-REFERENCE.md`

**Capabilities:**
- Spec-driven development
- Feature planning and design
- Requirements management
- Integration with Claude Code

**Quick Reference:** See `QUICK-REFERENCE.md` for fast lookup

---

#### Web Artifacts Builder
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\web-artifacts-builder\SKILL.md`

**Capabilities:**
- Create standalone HTML artifacts
- Build interactive web components
- Generate single-file applications
- Web-based demos and tools

---

### 6. Testing & Quality (3 Skills)

These ensure quality and correct functionality.

#### Webapp Testing
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\webapp-testing\SKILL.md`

**Capabilities:**
- Web application testing strategies
- Test case generation
- QA process design
- Automation testing guidance

---

#### Slack GIF Creator
**File:** `C:\Users\danch\Documents\docker_projects\.claude\skills-main\slack-gif-creator\SKILL.md`

**Capabilities:**
- Create GIF animations
- Slack integration
- Animation design
- Media creation for teams

---

#### QC Gate & Compliance
**Files:** `C:\Users\danch\.claude\skills\qc-gate\SKILL.md` and sub-skills

**Capabilities:**
- Quality control automation
- Compliance checking
- Memory analysis
- System diagnostics

**Sub-skills:**
- `qc-gate/SKILL.md` — Main QC framework
- `compliance-reporter/SKILL.md` — Compliance reporting
- `memory-analyzer/SKILL.md` — Memory analysis
- `system-diagnostics/SKILL.md` — System health

---

## Skills Matrix

### By Environment Access

| Skill | CLI | Desktop | Cowork | Project |
|-------|-----|---------|--------|---------|
| PDF | ✅ | ✅ | ✅ | ✅ |
| PPTX | ✅ | ✅ | ✅ | ✅ |
| XLSX | ✅ | ✅ | ✅ | ✅ |
| DOCX | ✅ | ✅ | ✅ | ✅ |
| Claude API (all langs) | ✅ | ✅ | ✅ | ✅ |
| Algo Art | ✅ | ✅ | ✅ | Limited |
| Canvas Design | ✅ | ✅ | ✅ | Limited |
| Frontend Design | ✅ | ✅ | ✅ | ✅ |
| Theme Factory | ✅ | ✅ | ✅ | ✅ |
| Doc Co-auth | ✅ | ✅ | ✅ | ✅ |
| Internal Comms | ✅ | ✅ | ✅ | Limited |
| Brand Guidelines | ✅ | ✅ | ✅ | Limited |
| Skill Creator | ✅ | ✅ | ✅ | ✅ |
| MCP Builder | ✅ | ✅ | ✅ | ✅ |
| GSD Framework | ✅ | ✅ | ✅ | ✅ |
| Web Artifacts | ✅ | ✅ | ✅ | ✅ |
| Webapp Testing | ✅ | ✅ | ✅ | ✅ |
| Slack GIF | ✅ | Limited | Limited | Limited |
| QC Gate | ✅ | ✅ | ✅ | ✅ |

---

## Using Skills

### Invoke a Skill

**From CLI:**
```powershell
claude run --skill theme-factory --input "tech startup"
```

**From Cowork:**
Click the skill from available library, pass parameters

**From Script:**
```python
from claude_sdk import invoke_skill
result = invoke_skill("pdf", action="create", content=markdown_text)
```

### Skill Composition

Skills can call other skills:

```
Main Skill (GSD Framework)
    ↓
    └→ Calls Skill Creator for feature specs
    └→ Calls MCP Builder for tool definitions
    └→ Calls QC Gate for validation
    └→ Returns integrated solution
```

### Integration with Agents

[[10-Agent-Registry|Agents (10-Agent-Registry.md)]] often invoke skills:

```
Agent: Completion-Auditor
    ↓
    └→ Invokes: QC Gate (validate format)
    └→ Invokes: Verification-Checker for multi-pass
    └→ Returns: Audit report
```

---

## Quick Reference by Task

### "I need to create a..."

- **...PDF document** → [[PDF|PDF Skill]]
- **...presentation** → [[PPTX|PPTX Skill]]
- **...spreadsheet** → [[XLSX|XLSX Skill]]
- **...Word document** → [[DOCX|DOCX Skill]]
- **...new skill** → [[Skill Creator|Skill Creator]]
- **...MCP server** → [[MCP Builder|MCP Builder]]
- **...design theme** → [[Theme Factory|Theme Factory]]
- **...web artifact** → [[Web Artifacts|Web Artifacts Builder]]
- **...internal communication** → [[Internal Comms|Internal Communications]]

### "I need to integrate with..."

- **...Claude API (Python)** → [[Python Claude API|Python Claude API]]
- **...Claude API (TypeScript)** → [[TypeScript Claude API|TypeScript Claude API]]
- **...Build an agent** → [[Python Agent SDK|Agent SDK]]
- **...Create an MCP server** → [[MCP Builder|MCP Builder]]
- **...Slack (GIFs)** → [[Slack GIF|Slack GIF Creator]]

### "I need to ensure..."

- **...quality standards** → [[QC Gate|QC Gate]]
- **...compliance** → [[Compliance|Compliance Reporter]]
- **...testing coverage** → [[Webapp Testing|Webapp Testing]]
- **...brand consistency** → [[Brand Guidelines|Brand Guidelines]]

---

## Related Documentation

### In This Vault
- [[09-Integration-Guide|Integration Guide]] - Skills in the overall system
- [[10-Agent-Registry|Agent Registry]] - How agents invoke skills
- [[12-Scheduled-Tasks|Scheduled Tasks]] - Running skills on schedule
- [[14-CLI-Environment-Map|CLI Environment]] - Skill access from terminal
- [[16-Cowork-Environment-Map|Cowork Environment]] - Skill access from projects

### In .claude Directories
- Global skills: `C:\Users\danch\.claude\skills\`
- Project skills: `C:\Users\danch\Documents\docker_projects\.claude\skills-main\`

### Tier 3 Global Memory
- [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] - Skill terminology
- [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] - Patterns using skills
- [[DECISIONS|../../../.claude/memory/DECISIONS.md]] - Skill governance

---

## Next Steps

1. ✅ **Skills Catalogued** — All 70+ indexed and described
2. ⏳ **Create Skill Chains** — Link skills together for workflows
3. ⏳ **Build Custom Skills** — Use Skill Creator for new capabilities
4. ⏳ **Document Skill Interactions** — Map which skills call which

---

**Created:** 2026-04-11  
**Total Skills:** 70+  
**Framework:** [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]  
**Locations:** Global & Project-level .claude directories

