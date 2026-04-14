# Scheduled Automation & Agents Index

**Last Updated:** 2026-04-11  
**Version:** 1.0.0  
**Purpose:** Complete catalog of all scheduled agents, automated tasks, and their configurations

---

## 📊 Overview

- **Total Scheduled Agents:** 7
- **Storage Location:** `C:\Users\danch\.claude\scheduled-tasks\`
- **Execution Environment:** Windows Task Scheduler (with Claude Code)
- **Default Model:** Haiku 4.5 (cost-efficient)
- **Authorization:** Full autonomous (no approval required)

---

## 🤖 Tier-1 Orchestration System

The "Tier1" agents form a coordinated monitoring and optimization system for crypto-league-v2.

### **1. tier1-meta-orchestrator-agent** ⭐ Master Coordinator
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-meta-orchestrator-agent\`
- **Purpose:** Master orchestration coordinator for all Tier1 agents
- **Role:** 
  - Coordinates execution across all tier1 agents
  - Manages workflow sequencing
  - Aggregates results and produces summary reports
  - Detects issues requiring escalation
- **Skill File:** `SKILL.md`
- **Status Log:** `20260325_103139.md` (latest execution)
- **Typical Execution:** Periodic (coordinates other agents)

---

### **2. tier1-health-check-agent**
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-health-check-agent\`
- **Purpose:** System health monitoring and diagnostics
- **Role:**
  - Monitors all 11 services in crypto-league-v2
  - Checks Redis connectivity and data integrity
  - Verifies Docker container health
  - Reports on system resource usage
  - Detects and alerts on anomalies
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active
- **Frequency:** Hourly (recommended)
- **Output:** Health reports → `/memory/health-reports/`

---

### **3. tier1-pnl-verification-agent**
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-pnl-verification-agent\`
- **Purpose:** P&L accuracy and ledger verification
- **Role:**
  - Verifies trade exit P&L calculations
  - Checks portfolio balance vs. recorded positions
  - Audits transaction ledger accuracy
  - Detects calculation errors (like the P40/P41 bugs)
  - Produces verification reports
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active
- **Frequency:** Every 2-4 hours (during trading hours)
- **Critical For:** Detecting portfolio bugs before they compound losses
- **Last Known Issue Fixed:** P40.0 (+$1000 offset), P41.0 (exit price mismatch)

---

### **4. tier1-orchestration-report-agent**
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-orchestration-report-agent\`
- **Purpose:** Aggregated reporting and metrics synthesis
- **Role:**
  - Collects metrics from all sources
  - Synthesizes health, P&L, and performance data
  - Produces human-readable reports
  - Stores reports in memory structure
  - Tracks trends over time
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active
- **Frequency:** Daily summary (can run more often)
- **Output:** Orchestration reports → `/memory/orchestration-reports/`

---

### **5. tier1-hyperparameter-tuner-agent**
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-hyperparameter-tuner-agent\`
- **Purpose:** Automated trading parameter optimization
- **Role:**
  - Analyzes recent trading performance
  - Identifies underperforming parameters
  - Proposes optimizations (fee gates, readiness thresholds, etc.)
  - Tests changes in simulator before deployment
  - Updates Q-learning weights based on outcomes
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active
- **Frequency:** Daily (end-of-day analysis)
- **Integration:** Works with backtester for safe testing
- **Related Memory:** `p164_quant_stack.md`, `feedback_multi_timeframe.md`

---

### **6. tier1-config-audit-agent**
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\tier1-config-audit-agent\`
- **Purpose:** Configuration integrity and compliance checking
- **Role:**
  - Verifies all service configurations match expected state
  - Checks for deprecated or unsafe settings
  - Validates API keys and credentials (secure audit)
  - Detects drift from golden config
  - Recommends corrections
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active
- **Frequency:** Daily
- **Safety:** Never exposes sensitive data in logs

---

## 🚀 Specialized Sprint Agents

### **7. crypto-league-dev-sprint** 🎯 Development Sprint Controller
- **Location:** `C:\Users\danch\.claude\scheduled-tasks\crypto-league-dev-sprint\`
- **Purpose:** Development and experimentation sprint controller
- **Role:**
  - Runs development tasks and experiments
  - Coordinates feature implementation
  - Manages backlog of improvements
  - Can be invoked manually: `claude run --skill crypto-league-dev-sprint`
- **Skill File:** `SKILL.md`
- **Status:** ✅ Active (on-demand)
- **Frequency:** Manual trigger or scheduled for nightly development
- **Output:** Results logged to `sprint_results.jsonl`
- **Related Projects:** crypto-league-v2 (primary), supporting infrastructure

---

## 🔄 Execution Flow

```
Meta-Orchestrator (Coordinator)
├── Health Check Agent
│   └── Service status → /memory/health-reports/
├── P&L Verification Agent
│   └── Ledger audit → /memory/  
├── Config Audit Agent
│   └── Config compliance → logs
├── Hyperparameter Tuner Agent
│   └── Optimization proposals → analysis
└── Orchestration Report Agent
    └── Summary report → /memory/orchestration-reports/
```

**Coordination:** Meta-orchestrator waits for all agents, aggregates results, produces final summary

---

## 📊 Memory Output Locations

All agents store results in project memory structure:

**Health Reports:**
```
C:\Users\danch\.claude\projects\C--Users-danch-Documents-docker-projects-crypto-league-v2\memory\
├── health-reports\
│   ├── health-check-2026-03-25T04-11-38Z.md
│   └── [latest-report]
```

**Orchestration Reports:**
```
C:\Users\danch\.claude\projects\C--Users-danch-Documents-docker-projects-crypto-league-v2\memory\
├── orchestration-reports\
│   ├── orchestration-2026-03-25T04-16-30Z.md
│   ├── orchestration-2026-03-25T05-30-18Z.md
│   └── [latest-reports]
```

---

## ⚙️ Configuration Details

### Global Settings (apply to all agents)
```
CLAUDE_AUTONOMY=full
CLAUDE_APPROVE_PROMPTS=false
CLAUDE_SKIP_CONFIRMATIONS=true
CLAUDE_REQUIRE_APPROVAL=false
```

**Source:** `C:\Users\danch\.claude\CLAUDE.md` (global config)

### Per-Agent Customization
Each agent can be configured via its `SKILL.md`:
- Execution frequency
- Model selection (Haiku/Sonnet/Opus)
- Resource limits
- Notification triggers
- Output formats

---

## 🎯 Integration with Systems

### crypto-league-v2 Integration
- **Monitoring:** Health checks every hour
- **Verification:** P&L checks every 4 hours during trading
- **Optimization:** Hyperparameters tuned daily
- **Reporting:** Summary reports daily
- **Config:** Audit runs daily

### Docker Integration
- **Orchestration:** NanoClaw_DockerManager coordinates container health
- **Restart Policy:** Auto-restart on failure (configured in docker-compose)
- **Health Checks:** Built into service definitions

---

## 📈 Typical Execution Timeline

| Time | Agent | Task |
|------|-------|------|
| 00:00 | Orchestration Report | Daily summary |
| 01:00 | Health Check | System status |
| 02:00 | Config Audit | Compliance check |
| 03:00 | Hyperparameter Tuner | Optimization analysis |
| 04:00 | P&L Verification | Ledger audit |
| 05:00 | Meta-Orchestrator | Aggregate all, produce master report |
| Throughout | crypto-league-dev-sprint | On-demand (manual) |

*(Actual schedule can be customized)*

---

## 🚨 Alert Thresholds

Agents trigger escalation alerts when:

**Health Check:**
- Any service down > 5 minutes
- Redis connection failures
- CPU > 80% sustained
- Disk space < 10%

**P&L Verification:**
- Portfolio balance discrepancy > $0.01
- Exit P&L calculation mismatch
- Trade ledger inconsistency
- Fee calculation errors

**Config Audit:**
- Drift from golden configuration
- Deprecated settings detected
- Missing required configs

**Hyperparameter Tuner:**
- Significant performance degradation detected
- Win rate < threshold
- Drawdown > maximum allowed

---

## 🔗 Related Documentation

- [[13-Project-Specific-Docs|Project Memory Index]] - Where agent outputs are stored
- [[06-Configuration-Guide|Configuration Guide]] - How to customize agents
- [[09-System-Wide-Project-Registry|Project Registry]] - Projects these agents monitor
- `C:\Users\danch\.claude\CLAUDE.md` - Global autonomy policy

---

## ⚡ Quick Commands

```bash
# Run meta-orchestrator immediately
claude run --skill tier1-meta-orchestrator-agent

# Run health check
claude run --skill tier1-health-check-agent

# Run dev sprint
claude run --skill crypto-league-dev-sprint

# Check latest reports
ls C:\Users\danch\.claude\projects\C--Users-danch-Documents-docker-projects-crypto-league-v2\memory\orchestration-reports\
```

---

*Next Step: [[20-Maintenance-Schedule|Set up maintenance schedule]] for these agents*
