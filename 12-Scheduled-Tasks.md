# Scheduled Tasks Registry

**Status:** 🟢 Complete  
**Last Updated:** 2026-04-11  
**Purpose:** Catalog of all automated tasks running on schedule

---

## Overview

**Scheduled Tasks** are automation routines that run on a recurring basis, typically via Windows Task Scheduler. Your system has **6 specialized scheduled tasks** all focused on trading system monitoring and optimization.

**All located in:** `C:\Users\danch\.claude\scheduled-tasks\`

---

## Active Scheduled Tasks (6)

### 1. Crypto-League Development Sprint

**File:** `C:\Users\danch\.claude\scheduled-tasks\crypto-league-dev-sprint\SKILL.md`

**Purpose:** Development iteration for trading system  
**Frequency:** Weekly or as-needed  
**Type:** Development workflow

**What It Does:**
- Iterates on crypto-league-v2 features
- Runs feature development cycles
- Executes test suites
- Deploys changes to live system
- Logs results and metrics

**Tier 2 Integration:**
- Project context: `C:\Users\danch\Documents\crypto-league-v2\.claude\CLAUDE.md`
- Memory files: Phase-specific documentation (p31-p164)

**Related Documentation:**
- [[13-Project-Specific-Docs|Project Memory (13)]] - Phase history
- [[16-Cowork-Environment-Map|Cowork Environment (16)]] - Project access

---

### 2. Tier-1 Config Audit Agent

**File:** `C:\Users\danch\.claude\scheduled-tasks\tier1-config-audit-agent\SKILL.md`

**Purpose:** Configuration verification and compliance  
**Frequency:** Daily  
**Type:** Validation/Audit

**What It Does:**
- Audits all .claude configuration files
- Verifies CLAUDE.md files exist
- Checks for compliance with standards
- Identifies missing or stale configs
- Generates audit report

**Related Agent:**
- Invokes: [[10-Agent-Registry|Completion-Auditor (10)]]

**Related Tier 3 Memory:**
- See [[DECISIONS|../../../.claude/memory/DECISIONS.md]] for config standards
- See [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] for terminology

**Related Documentation:**
- [[14-CLI-Environment-Map|CLI Environment (14)]]
- [[09-Integration-Guide|Integration Guide (09)]]

---

### 3. Tier-1 Health Check Agent

**File:** `C:\Users\danch\.claude\scheduled-tasks\tier1-health-check-agent\SKILL.md`

**Purpose:** System health monitoring  
**Frequency:** Hourly  
**Type:** Monitoring/Health

**What It Does:**
- Monitors Claude environment health
- Checks service availability
- Verifies memory systems are functional
- Tests integration points
- Generates health report
- Triggers alerts if issues found

**Health Checks:**
- ✅ CLI environment accessible
- ✅ Desktop environment functional
- ✅ Cowork mode operational
- ✅ Tier 3 memory readable/writable
- ✅ All .claude directories accessible
- ✅ Configuration files valid

**Outputs:**
- Health status summary
- Performance metrics
- Alert list (if any)

**Related Documentation:**
- [[14-CLI-Environment-Map|CLI (14)]]
- [[15-Desktop-Environment-Map|Desktop (15)]]
- [[16-Cowork-Environment-Map|Cowork (16)]]

---

### 4. Tier-1 Hyperparameter Tuner Agent

**File:** `C:\Users\danch\.claude\scheduled-tasks\tier1-hyperparameter-tuner-agent\SKILL.md`

**Purpose:** Trading system parameter optimization  
**Frequency:** Daily or on-demand  
**Type:** Optimization/Learning

**What It Does:**
- Analyzes trading performance
- Identifies underperforming parameters
- Tests parameter variations
- Evaluates effectiveness of changes
- Recommends optimizations
- Logs learnings and results

**Tuning Areas:**
- Risk parameters (position limits, drawdown caps)
- Strategy weights (allocation across meta/market strategists)
- Timing parameters (check frequencies, batch sizes)
- Fee handling (slippage multipliers, threshold adjustments)

**Outputs:**
- Optimization recommendations
- Backtesting results
- Performance comparisons
- Updated parameter sets

**Related Project Memory:**
- See `crypto-league-v2/.claude/memory/` phase-specific files
- Examples: `p142_three_tier_trading_activation.md`, `p144_fee_multiplier_fix.md`

**Related Documentation:**
- [[13-Project-Specific-Docs|Project Memory (13)]]

---

### 5. Tier-1 Orchestration Report Agent

**File:** `C:\Users\danch\.claude\scheduled-tasks\tier1-orchestration-report-agent\SKILL.md`

**Purpose:** System orchestration status reporting  
**Frequency:** Daily  
**Type:** Reporting/Status

**What It Does:**
- Generates comprehensive system status
- Reports on all running services
- Documents trading activity
- Summarizes key metrics
- Identifies operational issues
- Provides actionable next steps

**Report Contents:**
- System uptime/availability
- Active services (Docker containers)
- Trade executions and fills
- Performance metrics (Sharpe ratio, P&L, win rate)
- API usage and limits
- Error logs and warnings
- Recommended actions

**Outputs:**
- Markdown report (daily)
- Stored in: `crypto-league-v2/.claude/memory/orchestration-reports/`
- Example: `orchestration-2026-04-11.md`

**Related Project Memory:**
- Orchestration reports directory has historical reports
- See ARCHITECTURE_OVERVIEW for system layout

**Related Documentation:**
- [[13-Project-Specific-Docs|Project Memory (13)]]
- [[16-Cowork-Environment-Map|Cowork Environment (16)]]

---

### 6. Tier-1 P&L Verification Agent

**File:** `C:\Users\danch\.claude\scheduled-tasks\tier1-pnl-verification-agent\SKILL.md`

**Purpose:** Profit & Loss accuracy verification  
**Frequency:** Daily after market close  
**Type:** Validation/Audit

**What It Does:**
- Verifies P&L calculations
- Cross-checks fills against actual trades
- Validates position valuations
- Ensures fee calculations correct
- Reconciles with exchange data
- Flags discrepancies
- Generates verification report

**Verification Checks:**
- ✅ All trade fills recorded
- ✅ Position sizes match reality
- ✅ Fee calculations accurate
- ✅ Realized P&L correct
- ✅ Unrealized P&L accurate
- ✅ No orphaned positions
- ✅ Account balance consistent

**Outputs:**
- P&L verification report
- Discrepancy list (if any)
- Corrections applied (if needed)
- Archive of verified results

**Related Agent:**
- Often chains to: [[10-Agent-Registry|Truth-Checker (10)]]

**Related Project Memory:**
- P&L tracking files in `crypto-league-v2/.claude/memory/`
- See phase-specific files for historical data

**Related Documentation:**
- [[13-Project-Specific-Docs|Project Memory (13)]]

---

## Execution Schedule

### Daily Schedule

```
12:00 AM (Midnight)
├── Tier-1 Config Audit Agent ✅
├── Tier-1 Health Check Agent ✅
└── Tier-1 Orchestration Report Agent ✅

4:00 AM
└── Tier-1 Hyperparameter Tuner Agent ✅

5:00 PM (Market Close)
└── Tier-1 P&L Verification Agent ✅

Every Hour
└── Tier-1 Health Check Agent (continuous monitoring)
```

### As-Needed
```
Crypto-League Development Sprint
└── Runs on-demand or weekly
```

---

## Task Automation Architecture

```
Windows Task Scheduler
        │
        ├── Daily Trigger (Config Audit)
        │       ↓
        │   Load SKILL.md
        │       ↓
        │   Access Tier 3 Memory (DECISIONS, GLOSSARY)
        │       ↓
        │   Execute Task Logic
        │       ↓
        │   Generate Report/Update Tier 2 Memory
        │
        ├── Hourly Trigger (Health Check)
        │       ↓
        │   [Same pattern]
        │
        ├── Scheduled Trigger (Hyperparameter)
        │       ↓
        │   [Same pattern]
        │
        └── Event Trigger (Development Sprint)
                ↓
            [Same pattern]
```

---

## Integration Points

### With Agents
- **Config Audit** → Invokes [[10-Agent-Registry|Completion-Auditor]]
- **P&L Verification** → Invokes [[10-Agent-Registry|Truth-Checker]] and [[10-Agent-Registry|Verification-Checker]]
- **Health Check** → Standalone, reports via agents if issues found

### With Skills
All tasks invoke relevant [[11-Skills-Library|skills (11)]] as needed:
- QC Gate (validation)
- Skill Creator (if generating new capabilities)
- MCP Builder (for service health)

### With Memory
- **Read from Tier 3:** GLOSSARY (terminology), DECISIONS (policies)
- **Write to Tier 2:** Project memory updates in `crypto-league-v2/.claude/memory/`
- **Update Tier 3:** Add patterns to LEARNINGS if discovered

### With Environments
- **Run from:** CLI environment (`~/.claude/`)
- **Access:** All three environments' shared Tier 3 memory
- **Report:** Results stored in project Tier 2 directories

---

## Monitoring Task Execution

### View Task Results

Check output in:
- `crypto-league-v2/.claude/memory/orchestration-reports/` — Daily reports
- `crypto-league-v2/.claude/memory/` — Task-specific logs
- Windows Task Scheduler → View task history

### Review Task Logs

```powershell
# View Windows Task Scheduler history
Get-ScheduledTaskInfo -TaskName "tier1-health-check-agent"

# View latest orchestration report
Get-ChildItem "C:\Users\danch\Documents\crypto-league-v2\.claude\memory\orchestration-reports\" -Latest 1
```

### Track Performance

See [[13-Project-Specific-Docs|Project Memory (13)]] for performance tracking files and phase history.

---

## Creating New Scheduled Tasks

### Process

1. Create task SKILL.md file in `.claude/scheduled-tasks/TASK-NAME/`
2. Define schedule (cron, Windows scheduler, etc.)
3. Register in Windows Task Scheduler or Cowork scheduler
4. Document in this registry
5. Test execution
6. Monitor first runs

### Template

See actual SKILL.md files in `C:\Users\danch\.claude\scheduled-tasks\` for examples.

---

## Related Documentation

### In This Vault
- [[09-Integration-Guide|Integration Guide]] - Tasks in the system
- [[10-Agent-Registry|Agent Registry]] - Agents invoked by tasks
- [[11-Skills-Library|Skills Library]] - Skills used by tasks
- [[14-CLI-Environment-Map|CLI Environment]] - Where tasks run
- [[16-Cowork-Environment-Map|Cowork Environment]] - Project task integration

### In .claude Directories
- Task definitions: `C:\Users\danch\.claude\scheduled-tasks\`
- Reports: `C:\Users\danch\Documents\crypto-league-v2\.claude\memory\orchestration-reports\`

### Tier 3 Global Memory
- [[DECISIONS|../../../.claude/memory/DECISIONS.md]] - Task scheduling policies
- [[GLOSSARY|../../../.claude/memory/GLOSSARY.md]] - Task terminology
- [[LEARNINGS|../../../.claude/memory/LEARNINGS.md]] - Patterns from task execution

---

## Next Steps

1. ✅ **Tasks Catalogued** — All 6 scheduled tasks documented
2. ⏳ **Add New Scheduled Tasks** — Create additional automation as needed
3. ⏳ **Optimize Schedule** — Adjust frequencies based on performance
4. ⏳ **Build Task Chains** — Link tasks together for complex workflows

---

**Created:** 2026-04-11  
**Total Tasks:** 6 active  
**Execution:** Fully autonomous (Windows Task Scheduler)  
**Framework:** [[09-Integration-Guide|Integration Guide (09-Integration-Guide.md)]]

