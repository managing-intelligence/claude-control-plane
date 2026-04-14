# Complete Agents & Automation Index

**Purpose:** Index EVERY agent and scheduled task to show automation in Obsidian graph  
**Updated:** 2026-04-11  
**How it works:** Links to all agent files to make them discoverable in graph

---

## 🤖 Tier-1 Orchestration System (7 Agents)

All located in: `C:\Users\danch\.claude\scheduled-tasks\`

### **1. tier1-meta-orchestrator-agent** ⭐ Master Coordinator
- **Location:** `tier1-meta-orchestrator-agent/`
- **Skill File:** `SKILL.md`
- **Status Log:** `20260325_103139.md`
- **Role:** Master coordination for all Tier1 agents
- **Coordinates:** Health, P&L, Config, Hyperparameter, Report agents
- **Produces:** Master summary report

**Related Memory:**
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/orchestration-reports/|Orchestration Reports]]

---

### **2. tier1-health-check-agent**
- **Location:** `tier1-health-check-agent/`
- **Skill File:** `SKILL.md`
- **Purpose:** Monitor all 11 services in crypto-league-v2
- **Frequency:** Hourly (recommended)
- **Checks:**
  - Redis connectivity
  - Docker container health
  - System resources (CPU, memory, disk)
  - Service dependencies
  - Network connectivity

**Reports To:**
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/health-reports/|Health Reports Directory]]

---

### **3. tier1-pnl-verification-agent**
- **Location:** `tier1-pnl-verification-agent/`
- **Skill File:** `SKILL.md`
- **Purpose:** Verify P&L accuracy and trading correctness
- **Frequency:** Every 4 hours (during trading)
- **Verifies:**
  - Trade exit P&L calculations
  - Portfolio balance accuracy
  - Transaction ledger consistency
  - Fee calculations
  - Position sizing

**Critical Issues Detected:**
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/p40_critical_portfolio_bug.md|P40: Portfolio offset bug (FIXED)]]
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/p41_critical_exit_pnl_bug.md|P41: Exit P&L bug (FIXED)]]

---

### **4. tier1-orchestration-report-agent**
- **Location:** `tier1-orchestration-report-agent/`
- **Skill File:** `SKILL.md`
- **Purpose:** Synthesize all metrics into human-readable reports
- **Frequency:** Daily summary (can run more often)
- **Includes:**
  - Health status
  - P&L summary
  - Performance metrics
  - Recommendations
  - Trend analysis

**Output:**
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/orchestration-reports/|Orchestration Reports]]

---

### **5. tier1-hyperparameter-tuner-agent**
- **Location:** `tier1-hyperparameter-tuner-agent/`
- **Skill File:** `SKILL.md`
- **Purpose:** Optimize trading parameters automatically
- **Frequency:** Daily (end-of-day analysis)
- **Optimizes:**
  - Fee gates (P143.0)
  - Readiness thresholds (P142.0)
  - Q-learning weights (P145.0)
  - Flow gates (P146.0)
  - Symbol discovery settings

**Related Memory:**
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/p164_quant_stack.md|P164: Quant Stack Integration]]
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/p145_learning_aware_gates.md|P145: Learning Gates]]
- [[.claude/projects/C--Users-danch-Documents-docker-projects-crypto-league-v2/memory/p143_aggressive_growth_strategy.md|P143: Growth Strategy]]

---

### **6. tier1-config-audit-agent**
- **Location:** `tier1-config-audit-agent/`
- **Skill File:** `SKILL.md`
- **Purpose:** Verify configuration integrity and compliance
- **Frequency:** Daily
- **Checks:**
  - Configuration matches golden standard
  - No deprecated settings
  - All required values present
  - Security compliance
  - API credentials (secure audit)

---

### **7. crypto-league-dev-sprint** 🎯 Development Controller
- **Location:** `crypto-league-dev-sprint/`
- **Skill File:** `SKILL.md`
- **Purpose:** Development and experimentation tasks
- **Trigger:** Manual (`claude run --skill crypto-league-dev-sprint`)
- **Or:** Scheduled for nightly development
- **Typical Tasks:**
  - Feature implementation
  - Backlog processing
  - Experimentation
  - Performance optimization

**Output:** `sprint_results.jsonl` (logged results)

---

## 📋 Agent Orchestration Flow

```
Meta-Orchestrator (Coordinator)
│
├─→ Health Check
│   └─→ Reports: Health status
│
├─→ P&L Verification
│   └─→ Reports: Accuracy audit
│
├─→ Config Audit
│   └─→ Reports: Compliance status
│
├─→ Hyperparameter Tuner
│   └─→ Reports: Optimization proposals
│
├─→ Orchestration Report
│   └─→ Reports: Synthesis
│
└─→ Produces Master Report
    └─→ Stored in: orchestration-reports/
```

---

## 🗂️ Agent File Structure

### Each Agent Contains:

```
agent-name/
├── SKILL.md              ← Skill definition & config
├── [logs]/               ← Execution logs (if captured)
├── [reports]/            ← Generated reports (if any)
└── [data]/               ← Data files (if needed)
```

### Example: tier1-health-check-agent
```
tier1-health-check-agent/
├── SKILL.md
├── [execution logs if captured]
└── → outputs to: health-reports/ (in memory)
```

---

## 🔗 Related Documentation

**In this Vault:**
- [[10-Scheduled-Automation-Index|Main Automation Index]] - Overview & execution timeline
- [[09-System-Wide-Project-Registry|Project Registry]] - What systems are being monitored
- [[19-Global-System-Map|Global System Map]] - How agents fit into architecture

**Agent Skill Files:**
Located at: `C:\Users\danch\.claude\scheduled-tasks\[agent-name]\SKILL.md`

---

## 🎯 Key Points About Agents

### Authorization
- ✅ **Full Autonomy:** All agents run without approval
- ✅ **Pre-approved:** Based on global CLAUDE.md config
- ✅ **No Blocking:** Can make autonomous decisions
- ⚠️ **Safety Guardrails:** Pre-commit hooks & risk gates still apply

**See:** [[../../.claude/CLAUDE.md|Global Autonomy Config]]

### Memory Integration
- All agents store results in project memory
- Results persist for analysis and trend detection
- You can review and use findings for decisions

### Execution Model
- **Scheduled:** Windows Task Scheduler + Claude Code
- **Haiku Model:** Cost-efficient (fastest + cheapest)
- **Full Autonomy:** No user interaction needed
- **Logging:** All results captured in memory

---

## 📊 Typical Daily Timeline

| Time | Agent | Task |
|------|-------|------|
| 00:00 | Orchestration Report | Daily summary |
| 01:00 | Health Check | Service status |
| 02:00 | Config Audit | Compliance check |
| 03:00 | Hyperparameter Tuner | Optimization analysis |
| 04:00 | P&L Verification | Ledger audit |
| 05:00 | Meta-Orchestrator | Aggregate & produce master report |
| Throughout day | crypto-league-dev-sprint | On-demand/nightly |

---

## 🚀 Quick Commands

```bash
# Run any agent immediately
claude run --skill tier1-meta-orchestrator-agent
claude run --skill tier1-health-check-agent
claude run --skill tier1-pnl-verification-agent
claude run --skill crypto-league-dev-sprint

# Check latest reports
ls C:\Users\danch\.claude\projects\C--Users-danch-Documents-docker-projects-crypto-league-v2\memory\health-reports\

ls C:\Users\danch\.claude\projects\C--Users-danch-Documents-docker-projects-crypto-league-v2\memory\orchestration-reports\
```

---

## 🎓 How Agents Improve Your System

### Monitoring
- **What:** Agents watch system 24/7
- **Why:** Catch issues before they become problems
- **Result:** System stays healthy and running

### Verification
- **What:** P&L accuracy checked automatically
- **Why:** Prevent calculation errors from compounding losses
- **Result:** You trust your numbers (like P40/P41 fixes)

### Optimization
- **What:** Parameters tuned based on recent performance
- **Why:** Continuous improvement without manual work
- **Result:** System gets better over time

### Reporting
- **What:** Findings synthesized into human-readable reports
- **Why:** You can review and make informed decisions
- **Result:** Data-driven decision making

---

## 💡 Extending Agents

To add new agents:

1. Create new directory: `C:\Users\danch\.claude\scheduled-tasks\new-agent-name\`
2. Create `SKILL.md` with configuration
3. Follow existing agent patterns
4. Add to meta-orchestrator coordination
5. Document in [[10-Scheduled-Automation-Index]]

---

**Last Updated:** 2026-04-11  
**Agent Count:** 7  
**Total Monitoring Coverage:** 11+ services + trading + config  
**Uptime:** 24/7 (Windows Task Scheduler)
