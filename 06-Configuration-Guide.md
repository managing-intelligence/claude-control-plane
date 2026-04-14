# Configuration Guide

**Status:** 📝 Foundation Guide  
**Last Updated:** 2026-04-11  
**Purpose:** How to configure each Claude environment for optimal performance

---

## Quick Reference

| Setting | CLI | Desktop | Cowork |
|---|---|---|---|
| **Config Location** | `~/.claude` | `AppData\Roaming\Claude` | Sessions folder |
| **Config Type** | YAML/JSON | GUI + JSON | YAML + UI |
| **Edit Method** | Text editor | Settings UI | UI + text |
| **Reload** | Automatic | On restart | On session start |

---

## 1. Claude Code (CLI) Configuration

### Location
```
C:\Users\danch\.claude\
```

### File Structure
```
.claude/
├── config.yaml          [Main configuration]
├── credentials.json     [API keys, tokens]
├── cache/               [Cache files]
├── history/             [Command history]
└── memory/              [Global memory - see Tier 3]
```

### Key Settings (config.yaml)

```yaml
# Model configuration
model: "claude-opus-4-6"  # Default model to use
max_tokens: 2000          # Default token limit

# Output settings
format: "text"            # Output format: text, json, markdown
colors: true              # Use color in output
verbose: false            # Verbose logging

# Memory & context
use_memory: true          # Use unified memory system
memory_path: "~/.claude/memory"
context_size: "large"     # small, medium, large

# Performance
cache_enabled: true       # Cache responses
timeout: 300              # Request timeout (seconds)
retries: 3                # Retry failed requests

# Behavior
auto_save: true           # Auto-save sessions
history_size: 1000        # Keep last N commands
```

### Environment Variables

```bash
# Set these in your shell profile or system variables

CLAUDE_API_KEY=your_key_here
CLAUDE_MODEL=claude-opus-4-6
CLAUDE_TIMEOUT=300
CLAUDE_CACHE_DIR=~/.claude/cache
```

### Usage Tips

```bash
# View current config
claude config show

# Override per-call
claude --model claude-sonnet-4-6 --max-tokens 1000

# Use config profiles
claude --profile work analyze file.py
claude --profile personal chat

# Enable debugging
claude --verbose --debug
```

---

## 2. Claude Code (Desktop) Configuration

### Location
```
C:\Users\danch\AppData\Roaming\Claude\
```

### Accessing Settings

1. Open Claude Desktop app
2. Click menu (hamburger icon) → Settings
3. Or: keyboard shortcut `Ctrl+,`

### Configuration Categories

#### General
- **Default Model** - Choose which Claude model to use by default
- **Theme** - Light/Dark mode
- **Font Size** - Text size preferences
- **Auto-save** - Enable/disable automatic saving

#### Editor
- **Line Numbers** - Show/hide line numbers
- **Word Wrap** - Enable text wrapping
- **Tab Size** - Spaces per tab
- **Syntax Highlighting** - Code coloring

#### Project Settings
- **Default Project Folder** - Where to create new projects
- **Auto-load Previous** - Open last-used project on startup
- **Workspace Layout** - How to arrange panels

#### Advanced
- **Memory Management** - RAM usage limits
- **Network** - Proxy settings, timeouts
- **Cache** - Cache location and size limits
- **Telemetry** - Data sharing preferences

### Project-Level Configuration

Create `.claude-project` in project root:

```yaml
name: "My Project"
model: "claude-opus-4-6"
max_context: 100000

workspace:
  primary_folders:
    - src/
    - tests/
  exclude:
    - node_modules/
    - .git/
    - __pycache__/

integrations:
  - type: git
    auto_commit: false
  - type: linter
    on_change: true
```

### Keyboard Shortcuts

- `Ctrl+K` - Open command palette
- `Ctrl+P` - Quick file open
- `Ctrl+,` - Open settings
- `Ctrl+\` - Toggle sidebar
- `Ctrl+Alt+R` - Run session

---

## 3. Cowork Mode Configuration

### Location
```
C:\Users\danch\AppData\Roaming\Claude\local-agent-mode-sessions\
Session folder contains session-specific config
```

### Session Configuration

Each Cowork session has a config folder:

```
session-[id]/
├── SKILL.md             [Skill definition]
├── config.yaml          [Session settings]
├── .environ             [Environment variables]
├── mcp-config.json      [MCP server config]
└── mounted-folders.json [Accessible folders]
```

### MCP Server Configuration

Edit `mcp-config.json` to add/configure MCPs:

```json
{
  "servers": {
    "filesystem": {
      "enabled": true,
      "allowed_directories": [
        "/Users/danch/Documents",
        "/Users/danch/Projects"
      ]
    },
    "slack": {
      "enabled": true,
      "token": "${SLACK_TOKEN}",
      "workspace": "company"
    },
    "github": {
      "enabled": true,
      "token": "${GITHUB_TOKEN}",
      "org": "my-org"
    }
  }
}
```

### Environment Setup

Create `.environ` file for session-specific variables:

```bash
# Database connection
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=${VAULT_SECRET:db_password}

# API keys
SLACK_TOKEN=${VAULT_SECRET:slack_token}
GITHUB_TOKEN=${VAULT_SECRET:github_token}

# Paths
PROJECT_ROOT=/Users/danch/Documents/my-project
LOG_DIR=${PROJECT_ROOT}/logs
```

### Plugin Configuration

Edit plugins through UI or config files:

```yaml
# plugins.yaml
enabled_plugins:
  - name: "database-connector"
    version: "1.0.0"
    config:
      connection_pool_size: 10
      timeout: 30
  
  - name: "api-logger"
    version: "2.0.0"
    config:
      log_level: "debug"
      output_format: "json"
```

---

## Best Practices Across Environments

### 1. Use Consistent Models

```yaml
# Set across all environments to same default

CLI:         claude-opus-4-6
Desktop:     claude-opus-4-6
Cowork:      claude-opus-4-6
```

This ensures consistent behavior and context understanding.

### 2. Organize Your Workspaces

**CLI:**
```bash
export CLAUDE_WORKSPACE=~/.claude
export CLAUDE_PROJECTS=~/Documents/Claude_projects
```

**Desktop:**
- Set default project folder to `~/Documents`
- Create subfolders per project type

**Cowork:**
- Mount consistent folder structure
- Use same path names across sessions

### 3. Memory Synchronization

All three environments should reference:
```
C:\Users\danch\.claude\memory\
```

Configure in each:
```yaml
# CLI: .claude/config.yaml
memory_path: "C:\\Users\\danch\\.claude\\memory"

# Desktop: Settings → Memory
Memory Location: C:\Users\danch\.claude\memory

# Cowork: mcp-config.json
"memory_server": {
  "path": "C:\\Users\\danch\\.claude\\memory"
}
```

### 4. Cache Management

Set cache limits appropriate to your disk space:

```yaml
# CLI
cache_max_size: "5GB"
cache_auto_clean: true
cache_clean_interval: "weekly"

# Desktop
Cache Size Limit: 5 GB
Auto-clean: Enabled
Clean on: Weekly startup
```

### 5. Security Configuration

#### API Keys
```bash
# CLI: Never commit to git
export CLAUDE_API_KEY="your-key"  # In shell profile only

# Desktop: Use OS credential manager
Settings → Security → Store credentials encrypted

# Cowork: Use secrets vault
.environ with ${VAULT_SECRET:key_name}
```

#### Access Controls
```yaml
# Limit which directories each session can access
filesystem_access:
  allowed: ["/Users/danch/Documents/project"]
  denied: ["/Users/danch/sensitive"]
```

---

## Configuration Templates

### For Active Projects

Save as: `project/.claude/config-template.yaml`

```yaml
project_name: "My Project"
claude_version: "claude-opus-4-6"

context:
  max_tokens: 100000
  include_files:
    - "src/**/*.py"
    - "README.md"
  exclude_patterns:
    - "**/test_*"
    - "**/__pycache__"

workspace:
  root: "."
  dependencies:
    - "requirements.txt"
    - "package.json"
```

### For Utility Projects

Save as: `project/.claude/config-utility.yaml`

```yaml
type: "utility"
purpose: "Quick scripts and helpers"
retention: "temporary"

memory:
  enabled: true
  scope: "project"
  sync_to_global: true
```

---

## Troubleshooting Configuration

| Issue | Solution |
|---|---|
| Settings not saving | Check file permissions in config directory |
| Models not loading | Verify API key is set and valid |
| Memory not syncing | Ensure memory path is accessible from all environments |
| Slow performance | Reduce cache size, increase timeout |
| Projects not found | Update project folder path in settings |

---

## Next Steps

1. ✅ Create this configuration guide
2. ⏳ Apply to your actual environments
3. ⏳ Test consistency across three systems
4. ⏳ Document your specific settings
5. ⏳ Create [[08-Maintenance-Schedule|maintenance reminders]]

---

## Related Documents

- [[INDEX|Back to Index]]
- [[01-Environment-Overview|Environment Overview]]
- [[04-Unified-Memory-System|Unified Memory System]]
- [[06-Maintenance-Schedule|Maintenance Schedule]]
