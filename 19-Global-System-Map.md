# Global System Map - Complete Architecture

**Last Updated:** 2026-04-11  
**Version:** 1.0.0  
**Purpose:** Master map showing how ALL systems, projects, and automation interconnect across your entire computer

---

## 🗺️ System Levels

Your Claude system operates across 5 distinct but interconnected levels:

```
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 1: CLAUDE ENVIRONMENTS (Where you work)                  │
│ ├── CLI (Terminal)                                              │
│ ├── Desktop App                                                  │
│ └── Cowork Mode                                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓ (unified via)
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 2: GLOBAL MEMORY & CONFIG (Persistent context)           │
│ ├── PERSONAL.md (your working style)                            │
│ ├── GLOSSARY.md (your terminology)                              │
│ ├── DECISIONS.md (system decisions)                             │
│ ├── LEARNINGS.md (cross-project insights)                       │
│ └── CLAUDE.md (global autonomy policy - FULL)                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓ (reference)
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 3: PROJECT CONTEXTS (Per-project .claude directories)    │
│ ├── crypto-league-v2/.claude/ (trading system)                  │
│ ├── docker_projects/.claude/ (infrastructure)                   │
│ ├── NanoClaw_DockerManager/.claude/                             │
│ ├── Various sub-projects/.claude/                               │
│ └── [Each project's CLAUDE.md and memory]                       │
└─────────────────────────────────────────────────────────────────┘
                              ↓ (powered by)
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 4: AUTOMATION & MONITORING (Scheduled agents)             │
│ ├── tier1-meta-orchestrator (coordinator)                       │
│ ├── tier1-health-check (system monitoring)                      │
│ ├── tier1-pnl-verification (trading accuracy)                   │
│ ├── tier1-orchestration-report (synthesis)                      │
│ ├── tier1-hyperparameter-tuner (optimization)                   │
│ ├── tier1-config-audit (compliance)                             │
│ └── crypto-league-dev-sprint (development)                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓ (operate on)
┌─────────────────────────────────────────────────────────────────┐
│ LEVEL 5: PRODUCTION SYSTEMS (What actually trades/runs)         │
│ ├── crypto-league-v2 (11+ microservices)                        │
│ ├── Docker infrastructure (containers)                          │
│ ├── Database systems (Redis, TimescaleDB)                       │
│ ├── Research systems (TekAiBrain)                               │
│ └── Data pipelines (stock/crypto data)                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Information Flow

### Daily Workflow
```
YOU (in Claude CLI/Desktop)
    ↓
Reads: CLAUDE.md (autonomy rules) + project context
    ↓
Makes changes to: Project code/configs
    ↓
Auto-saves to: Project memory (.claude/projects/)
    ↓
Scheduled agents detect & react
    ↓
Updates memory with: Health/P&L/optimization reports
    ↓
Loop continues
```

### Monitoring & Optimization Loop
```
Production Systems (crypto-league-v2, etc.)
    ↓
Generate: Logs, P&L, performance data
    ↓
tier1-health-check: "Is system healthy?"
tier1-pnl-verification: "Are numbers correct?"
tier1-config-audit: "Are configs as expected?"
    ↓
Meta-orchestrator: Aggregates all checks
    ↓
Produces: Comprehensive report → Memory
    ↓
You review report
    ↓
IF issues found:
    → Make fixes
    → Commit to project memory
    → Agents apply fixes next cycle
```

---

## 📁 Complete File & Directory Map

### Global Config Layer
```
C:\Users\danch\.claude\
├── CLAUDE.md (★ GLOBAL CONFIG - full autonomy)
├── memory/
│   ├── PERSONAL.md (your preferences)
│   ├── GLOSSARY.md (terminology)
│   ├── DECISIONS.md (architectural decisions)
│   └── LEARNINGS.md (cross-project insights)
├── projects/ (100+ memory files across all projects)
│   ├── C--Users-danch-Documents-docker-projects-crypto-league-v2/
│   │   └── memory/ (50+ trading-specific memories)
│   ├── C--Users-danch-Documents-docker-projects/
│   ├── [other project memories...]
│   └── [... 8 more major projects ...]
├── scheduled-tasks/ (7 automated agents)
│   ├── tier1-meta-orchestrator-agent/
│   ├── tier1-health-check-agent/
│   ├── tier1-pnl-verification-agent/
│   ├── tier1-orchestration-report-agent/
│   ├── tier1-hyperparameter-tuner-agent/
│   ├── tier1-config-audit-agent/
│   └── crypto-league-dev-sprint/
├── skills/ (50+ reusable skills)
│   ├── qc-gate/
│   ├── simplify/
│   ├── GSD/
│   └── [many more...]
├── agents/ (core agents)
│   ├── truth-checker.md
│   ├── verification-checker.md
│   └── completion-auditor.md
└── plugins/ (marketplace & tools)
```

### Project Layer
```
C:\Users\danch\Documents\
├── claude_stuff/ (utilities)
│   └── .claude/ (project config)
├── docker_projects/ (main umbrella)
│   ├── .claude/ (shared config)
│   ├── crypto-league-v2/ (★ CRITICAL - LIVE TRADING)
│   │   ├── .claude/ (context storage)
│   │   ├── docker/ (11 services)
│   │   ├── src/ (trading code)
│   │   ├── docs/ (project documentation)
│   │   └── .git/ (version history)
│   ├── NanoClaw_DockerManager/ (orchestration)
│   ├── OpenClaw/ (dashboard)
│   ├── PicoClaw/ (UI)
│   ├── paperclip/ (document processing)
│   ├── crypto_arena/ (testing ground)
│   ├── Local_LLM/ (local inference)
│   └── [10+ other projects]
├── ReplitProjects/
│   └── tekai/TekAiBrain/ (★ AI RESEARCH)
│       ├── workspace/
│       │   ├── memory/ (core identity)
│       │   ├── blog/ (reflections)
│       │   └── readable_logs/ (100+ timestamped reflections)
│       └── docs/ (architecture)
└── Claude-Control-Plane/ (★ THIS VAULT)
    ├── 00-START-HERE.md
    ├── INDEX.md (navigation hub)
    ├── 01-Environment-Overview.md
    ├── 02-Claude-Directory-Registry.md
    ├── 03-Project-Inventory.md
    ├── 04-Unified-Memory-System.md
    ├── 05-Discovery-Process.md
    ├── 06-Configuration-Guide.md
    ├── 07-Discovery-Summary.md
    ├── 08-Session-Summary.md
    ├── 09-System-Wide-Project-Registry.md (NEW - all projects)
    ├── 10-Scheduled-Automation-Index.md (NEW - all agents)
    ├── 11-External-Projects-and-Research.md (NEW - research work)
    ├── 12-Global-Skills-Index.md (PLANNED)
    ├── 19-Global-System-Map.md (THIS FILE)
    ├── A-Glossary.md
    ├── B-Architecture.md
    └── C-Troubleshooting.md
```

### Data Science Layer
```
C:\Users\danch\PycharmProjects\
├── DA_test/ (data analysis testing)
│   └── .venv/ (isolated environment)
├── DataBase/ (financial data & TimescaleDB)
│   ├── hybrid_solution_project_plan.md (architecture planning)
│   └── timescale-stock-data/ (data pipeline)
└── [other experimental projects]
```

---

## 🔗 Key Interconnections

### **Primary Loop: crypto-league-v2 ← → Agents**
```
crypto-league-v2 (LIVE TRADING)
    ↓ [exports metrics/logs]
tier1-health-check-agent
    ↓ [reports health]
tier1-pnl-verification-agent
    ↓ [audits accuracy]
tier1-hyperparameter-tuner-agent
    ↓ [suggests improvements]
tier1-orchestration-report-agent
    ↓ [synthesizes findings]
tier1-meta-orchestrator-agent
    ↓ [produces master report]
    ↓ [stores in memory]
.claude/projects/.../memory/
    ↓ [YOU read & decide on changes]
crypto-league-v2
    ↓ [applies changes, loop repeats]
```

### **Supporting Infrastructure**
```
NanoClaw_DockerManager (orchestration)
    ↓ [manages containers]
crypto-league-v2 (11 services)
OpenClaw (dashboard view)
PicoClaw (lightweight UI)
Redis (state store)
Prometheus (metrics)
Grafana (visualization)
```

### **Research Pipeline** (Not yet integrated)
```
DataBase/TimescaleDB (historical data)
    ↓ [could feed]
crypto-league-v2 (trading system)
    ↓ [generates]
TekAiBrain (reflection/analysis)
    ↓ [produces insights]
Project Memory (LEARNINGS.md)
```

---

## 📊 Data Flows

### **Real-Time Data**
```
Kraken API
    ↓ [price feeds]
crypto-league-v2/live-trading
    ↓ [processes]
Redis (shared state)
    ↓ [feeds]
Prometheus (metrics scrape)
    ↓ [visualized in]
Grafana (live dashboard)
```

### **Historical Analysis**
```
Trade ledger (crypto-league-v2)
    ↓ [periodic export]
tier1-pnl-verification-agent
    ↓ [audits & analyzes]
Memory storage (.claude/projects/)
    ↓ [synthesized by]
tier1-orchestration-report-agent
    ↓ [produces]
Orchestration reports (MEMORY/orchestration-reports/)
```

### **Optimization Feedback**
```
Recent trade results
    ↓ [analyzed by]
tier1-hyperparameter-tuner-agent
    ↓ [proposes]
Parameter adjustments
    ↓ [tested in]
Backtester (before deployment)
    ↓ [if promising, pushed to]
.claude/projects/.../memory/
    ↓ [reviewed & approved by]
YOU
    ↓ [merged into]
crypto-league-v2 (next cycle)
```

---

## 🎯 System States & Transitions

### Current State (2026-04-11)
```
✅ LIVE SYSTEMS:
  └── crypto-league-v2: Trading LIVE on Kraken
      └── Status: Phase P164 (Quant Stack Integration)
      └── Capital: $57.44 deployed across 3 tiers
      └── Market: Bearish (system working as designed)
      └── All 11 services: Healthy & operational
      
✅ MONITORING ACTIVE:
  └── 7 scheduled agents running
  └── Health checks: Hourly
  └── P&L verification: Every 4 hours
  └── Optimization: Daily

🟡 RESEARCH UNDERWAY:
  └── TekAiBrain: Active (100+ daily reflections)
  └── DataBase: Planning phase
  └── Hybrid solution: Architecture design

🔲 CONTROL PLANE:
  └── Vault: Now with 12+ comprehensive docs
  └── Navigation: Unified across all environments
  └── Memory: Multi-tier (session/project/global)
```

### Typical Daily Lifecycle
```
00:00 - Meta-orchestrator runs daily summary
01:00 - Health check verifies all services
02:00 - Config audit checks compliance
03:00 - Hyperparameter tuner analyzes performance
04:00 - P&L verification audits accuracy
05:00 - Reports aggregated and stored
06:00 → YOU wake up, review reports
       → Read memory from previous cycle
       → Make decisions (no action / adjust / deploy)
       → If changes: commit to project memory
       → Next agents' cycle applies changes
...
20:00 → Evening trading hour
       → Active trades based on latest params
       → Real-time P&L updates
       → Logs generated for next cycle
```

---

## 💻 Access Points

### **For You (Human)**
| Entry Point | Use Case |
|-------------|----------|
| Claude Code CLI | Deep work, terminal integration |
| Claude Desktop | GUI, easier navigation |
| Cowork Mode | Project automation, CI/CD |
| Obsidian Vault | Navigation & documentation review |

### **For Agents**
| Entry Point | Use Case |
|-------------|----------|
| Scheduled tasks | Automated monitoring & reports |
| Project context | Access specific project memory |
| Global config | Shared rules & preferences |
| API endpoints | Read crypto-league-v2 state |

---

## 🔐 Authorization & Trust Model

```
✅ YOUR DECISIONS (you must approve)
  ├── Deploying code changes
  ├── Changing core parameters
  ├── Risk management updates
  └── System architecture decisions

🤖 AGENT DECISIONS (autonomous - pre-approved)
  ├── Suggesting optimizations
  ├── Monitoring and alerting
  ├── Health checking
  ├── Report generation
  └── Parameter tuning (within bounds)

⚠️ SAFETY CHECKS (always active)
  ├── Pre-commit hooks (code quality)
  ├── Risk gates (prevent catastrophic loss)
  ├── Credential protection
  ├── Rate limiting
  └── Manual approval for deployment
```

*See: [[C:\Users\danch\.claude\CLAUDE.md]] for full autonomy policy*

---

## 🚀 Growth Paths

### **Immediate Next Steps**
1. ✅ Created comprehensive project registry
2. ✅ Created automation index with all agents
3. ✅ Created research projects documentation
4. ⏳ **NEXT:** Create skills & plugins index
5. ⏳ **NEXT:** Build KPI dashboard
6. ⏳ **NEXT:** Set up maintenance schedule

### **Medium-Term (Weeks)**
1. **Integrate DataBase → crypto-league-v2** (data pipeline)
2. **Create unified data dictionary** (all systems)
3. **Build cross-system KPIs** (performance tracking)
4. **Document API contracts** (agent ↔ system)

### **Long-Term (Months)**
1. **Integrate TekAiBrain insights** into trading decisions
2. **Unified dashboard** across all systems
3. **Self-optimizing system** (agents autonomously improve parameters)
4. **Research-to-production pipeline** (experiments → live deployment)

---

## 📚 Document Navigation

**Quick Links for Different Needs:**

| I Want To... | Read This |
|-------------|-----------|
| See all projects | [[09-System-Wide-Project-Registry\|Project Registry]] |
| Check automation setup | [[10-Scheduled-Automation-Index\|Automation Index]] |
| Understand research work | [[11-External-Projects-and-Research\|Research Index]] |
| Configure something | [[06-Configuration-Guide\|Configuration Guide]] |
| Understand trading system | [[09-System-Wide-Project-Registry#1-crypto-league-v2\|crypto-league-v2 section]] |
| Learn about memory | [[04-Unified-Memory-System\|Memory System]] |
| Find specific project | [[03-Project-Inventory\|Project Inventory]] |
| Troubleshoot issue | [[C-Troubleshooting\|Troubleshooting]] |

---

## 🎯 System Health Indicators

**Monitor these to stay healthy:**

```
✅ GREEN INDICATORS
  └── All 11 crypto-league-v2 services running
  └── Scheduled agents completing successfully
  └── P&L accuracy verified (0.00 discrepancy)
  └── No config drift detected
  
⚠️ YELLOW INDICATORS
  └── High drawdown (>5%) - recovery mode active
  └── Low win rate (<45%) - tuning in progress
  └── Agents running slow - resource check needed
  
🔴 RED INDICATORS
  └── Service down >5 minutes
  └── P&L discrepancy detected
  └── Credential/security issues
  └── Catastrophic loss imminent
```

---

## 🔗 See Also

- [[INDEX|Main Index]] - Complete vault navigation
- [[02-Claude-Directory-Registry|.claude Directory Registry]] - Technical file structure
- [[07-Discovery-Summary|Discovery Summary]] - Original system survey
- [[B-Architecture|Architecture Guide]] - System design patterns

---

**System Last Audited:** 2026-04-11  
**Next Audit Recommended:** 2026-05-11  
**Documentation Version:** 1.0.0 (Comprehensive mapping complete)

