# Environment Overview: Three Claude Systems

**Status:** 📝 Active Documentation  
**Last Updated:** 2026-04-11

---

## The Three Claude Environments

Your computer runs three distinct Claude AI systems that have different purposes, configurations, and interaction models. Understanding which to use for which task is critical for efficiency.

---

## 1️⃣ Claude Code (Terminal/CLI)

### What It Is
A command-line tool for running Claude directly from your terminal. Pure, scriptable interface with minimal overhead.

### Location
```
Config: C:\Users\danch\.claude
CLI Command: claude [command]
```

### Best For
- ✅ Scripting and automation
- ✅ Server-side operations
- ✅ Quick, non-interactive tasks
- ✅ Piping and shell integration
- ✅ Headless operations
- ✅ Running in CI/CD pipelines

### Configuration
- Settings stored in `~/.claude` directory
- Command-line flags for per-invocation config
- Profile-based configuration possible

### Characteristics
- **No GUI** - Pure CLI interface
- **Fast startup** - Minimal initialization
- **Scriptable** - Full automation support
- **Headless** - Can run without user interaction
- **Lightweight** - Low resource overhead

### Access Pattern
```bash
# Direct invocation
claude analyze --file mycode.py

# Piped input
cat file.txt | claude summarize

# Interactive mode (if supported)
claude chat
```

---

## 2️⃣ Claude Code (Desktop/GUI)

### What It Is
A native desktop application providing a full GUI for Claude interactions. IDE-like experience with project management.

### Location
```
Config: C:\Users\danch\AppData\Roaming\Claude\...
Installation: Program Files\Claude
Workspace: C:\Users\danch\Documents\Claude\Projects\MyClaude
```

### Best For
- ✅ Interactive development
- ✅ Visual project management
- ✅ Long-form conversations
- ✅ File browsing and management
- ✅ Settings configuration via UI
- ✅ Casual exploration
- ✅ Learning and experimentation

### Configuration
- Settings in `AppData\Roaming\Claude`
- GUI-based settings management
- Project configurations
- Theme and appearance settings

### Characteristics
- **Full GUI** - Rich visual interface
- **Project-aware** - Workspace management
- **Interactive** - Real-time feedback
- **Resource-intensive** - Full application overhead
- **User-friendly** - Designed for humans

### Access Pattern
- Launch application from Start menu
- Open project folder
- Browse files and run commands
- See output in GUI

---

## 3️⃣ Cowork Mode

### What It Is
An integration layer that connects Claude with your desktop files, applications, and system. Acts as a bridge between AI and your computer.

### Location
```
Config: C:\Users\danch\AppData\Roaming\Claude\...
Sessions: C:\Users\danch\AppData\Roaming\Claude\local-agent-mode-sessions\...
Output: Various locations (workspace configurable)
```

### Best For
- ✅ File management and organization
- ✅ Desktop automation
- ✅ Cross-application workflows
- ✅ Complex multi-step tasks
- ✅ System integration
- ✅ Knowledge base building
- ✅ Managing projects at scale

### Configuration
- Session configuration in AppData
- Workspace folders
- MCP server connections
- Plugin management

### Characteristics
- **Desktop-aware** - Sees your file system
- **Application-integrated** - Can control other apps
- **Task-oriented** - Builds complex workflows
- **Stateful** - Maintains session context
- **Extensible** - Plugins and MCPs

### Access Pattern
- Via desktop app integration
- File folder mounting
- Task/workflow execution
- Session management

---

## Comparison Matrix

| Aspect | CLI | Desktop | Cowork |
|---|---|---|---|
| **GUI** | ❌ No | ✅ Full | ✅ Full |
| **File Access** | Limited | Full | Full |
| **Automation** | ✅ Yes | ⚠️ Partial | ✅ Yes |
| **Interactive** | Limited | ✅ Yes | ✅ Yes |
| **Overhead** | 🟢 Low | 🟡 Medium | 🟡 Medium |
| **Learning Curve** | 🟡 Medium | 🟢 Easy | 🔴 High |
| **Project Management** | ❌ No | ✅ Good | ✅ Excellent |
| **Scripting** | ✅ Yes | ❌ No | ✅ Yes |
| **Desktop Control** | Limited | Limited | ✅ Full |
| **Best for Beginners** | ❌ No | ✅ Yes | ⚠️ Advanced |

---

## Decision Tree: Which to Use?

```
Do I need to see a GUI?
├─ YES → Use Desktop App
└─ NO → Do I need file/desktop control?
    ├─ YES → Use Cowork Mode
    └─ NO → Do I need to automate/script?
        ├─ YES → Use CLI
        └─ NO → Use Desktop App (it's most flexible)
```

### Practical Examples

**Task:** Analyze a Python file I'm looking at  
→ **Use:** Desktop App (quick, visual)

**Task:** Batch process 100 files and log results  
→ **Use:** CLI (scriptable, efficient)

**Task:** Organize my entire Documents folder structure  
→ **Use:** Cowork (file system aware, visual feedback)

**Task:** Build a knowledge base from scattered notes  
→ **Use:** Cowork (manages complexity)

**Task:** Run daily automated reports  
→ **Use:** CLI (scheduled, headless)

**Task:** Refactor code while seeing the IDE  
→ **Use:** Desktop App (interactive development)

---

## Configuration Isolation

Each environment maintains its own configuration:

- **CLI (`~/.claude`)** - Command-line tool settings
- **Desktop (`AppData\Roaming\Claude`)** - Application settings, extensions, themes
- **Cowork** - Session configs, MCP connections, plugin settings

⚠️ **Important:** These are NOT automatically synchronized. Changes in one don't affect the others.

**See:** [[04-Unified-Memory-System|Unified Memory System]] for how to keep contexts synchronized across environments.

---

## Related Documents

- [[INDEX|Back to Index]]
- [[02-Claude-Directory-Registry|Directory Registry]] - Find all configs
- [[04-Unified-Memory-System|Unified Memory]] - Keep contexts synchronized
- [[06-Configuration-Guide|Configuration Guide]] - How to configure each
