# 🎮 qwen-idea-mcp

**MCP Server for AI-powered Minecraft Mod Development via IntelliJ IDEA**
[![M8ven Verified](https://m8ven.ai/badge/mcp/vladminemoddev/qwen-idea-mcp?variant=verified)](https://m8ven.ai/mcp/vladminemoddev/qwen-idea-mcp?s=readme)
[![Release](https://img.shields.io/badge/release-v1.5.0-blue)](https://github.com/VladMineModDev/qwen-idea-mcp/releases)
![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-brightgreen)
![NeoForge](https://img.shields.io/badge/NeoForge-21.1.248-orange)
![Fabric](https://img.shields.io/badge/Fabric-ready-yellow)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

Enables AI assistants (Qwen, Claude, GPT, Cherry Studio, Cline, etc.) to **fully interact with a mod project**: read and edit code, run builds and the Minecraft client, analyze logs and crash reports, capture game screenshots, and manage windows — all through a unified MCP protocol.

Developed during vibe-coding of the Sculk Echo mod using Qwen AI.

---

## ✨ Features

### 📁 File System (6 tools)
- Read, create, delete files with **automatic backups**
- Precise code patching (search & replace with validation: not found / ambiguous matches)
- Code search (grep with regex support)
- Protection against accidental edits to system directories (`.gradle`, `.idea`, `build`, `run`, `gradlew*`)

### 🔨 Build and Launch (4 tools)
- Execute Gradle tasks (`build`, `compileJava`, `runClient`, etc.)
- Background Minecraft client launch with output logging to file
- Monitor running client status
- Clean process termination (including child processes)

### 📊 Logs and Debugging (1 tool, 4 sources)
- Read `latest.log`, `debug.log`, recent crash reports, background run logs
- Regex filtering (`ERROR|Exception|Missing`)
- `tail`/`head` modes (crash reports from the top)

### 🖥️ GUI Automation (9 tools)
- Screenshots of Minecraft windows, IDEA, and full screen
- Window management (focus, maximize, list)
- Key presses and combinations (`f3`, `ctrl+s`, `enter`)
- Coordinate clicks, ASCII text input, delays

### 👀 Observation and Integration (3 tools)
- `show_in_idea` — open a file in the running IDEA instance (humans see edits live)
- `recent_activity` — server call journal (who called what and when)
- `project_brief` — dynamic project dossier (loader, modId, packages)

### 🧪 Mod Analysis (2 tools)
- `probe_mod` — detect mod format (NeoForge/Forge/Fabric/Quilt, modId, versions)
- `ping` — connectivity check + configuration status

### ⚙️ Configuration (1 tool)
- `configure(project_root=...)` — first-time setup via chat, no manual config editing required

---

## 🚀 Quick Start

### 1. Installation

```bash
git clone https://github.com/VladMineModDev/qwen-idea-mcp.git
cd qwen-idea-mcp
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

### 2. Start the Daemon

```bash
python server.py sse
```

The server will start on `http://127.0.0.1:8765`. **Do not close this window** — this is your server room.

### 3. Connect to MCP Client

#### Option A: SSE (Recommended)

In your client settings, add the SSE server:
- **URL:** `http://127.0.0.1:8765/sse`

Example JSON config (Cherry Studio, Qwen Desktop):

```json
{
  "mcpServers": {
    "qwen-idea": {
      "type": "sse",
      "url": "http://127.0.0.1:8765/sse"
    }
  }
}
```

#### Option B: stdio via uvx (if client doesn't support SSE)

```json
{
  "mcpServers": {
    "qwen-idea": {
      "command": "uvx",
      "args": [
        "--from", "mcp[cli]<2",
        "mcp", "run",
        "C:\\path\\to\\qwen-idea-mcp\\server.py"
      ]
    }
  }
}
```

---

## 🎯 Quickstart for Mod Developers (3 minutes)

1. Start the daemon (`python server.py sse`) and connect your MCP client (URL: `http://127.0.0.1:8765/sse`)
2. In your first message, tell the AI:

   ```
   Configure MCP, mod project path: C:\path\to\your\mod
   ```

3. The AI will call `configure()`, then `project_brief()` and begin working:
   - Reading mod code and resources
   - Making precise edits via `patch_file`
   - Running builds and Minecraft
   - Analyzing logs and crashes
   - Capturing game window screenshots

**Example prompts:**
- "Read the main mod class and explain what it does"
- "Run runClient and check for errors in the logs"
- "Take a screenshot of the Minecraft window"
- "Find all files mentioning MyItem"
- "Fix the compilation error shown by run_gradle compileJava"

The AI works autonomously; you observe via IDEA (files sync to disk automatically) or through `show_in_idea` (AI opens edited files directly in your editor).

---

## ⚙️ Configuration

### `mod_config.json`

Copy `mod_config.example.json` to `mod_config.json` and edit:

```json
{
  "loader": "neoforge",
  "project_root": "C:\\path\\to\\your\\mod",
  "java_home": "",
  "idea_path": "",
  "host": "127.0.0.1",
  "port": 8765,
  "logs": {
    "client_latest": "run/client/logs/latest.log",
    "client_debug": "run/client/logs/debug.log",
    "crash_dirs": ["run/client/crash-reports", "run/crash-reports"]
  }
}
```

**Fields:**

| Field | Required | Description |
|-------|:--------:|-------------|
| `loader` | ✅ | `neoforge` / `fabric` / `forge` / `quilt` |
| `project_root` | ✅ | Absolute path to the mod project root |
| `java_home` | ❌ | Path to JDK 21. Empty = auto-detect (`~/.gradle/jdks`) |
| `idea_path` | ❌ | Path to `idea64.exe`. Empty = auto-detect |
| `host` / `port` | ❌ | SSE daemon address (default: `127.0.0.1:8765`) |
| `logs.*` | ❌ | Paths to client logs (loader-dependent) |

**Auto-Detection:** If `java_home` or `idea_path` are empty, the server will locate them in standard locations (`~/.gradle/jdks`, `C:\Program Files\JetBrains`, JetBrains Toolbox).

---

## 🛠️ Tool Catalog (26 tools)

<details>
<summary>📁 Files (6)</summary>

| Tool | Description |
|------|-------------|
| `read_file(rel_path, max_bytes)` | Read a file |
| `write_file(rel_path, content)` | Create/overwrite (with backup) |
| `patch_file(rel_path, old_text, new_text, replace_all)` | Precise edit |
| `delete_file(rel_path)` | Delete (with backup) |
| `list_files(rel_dir, pattern)` | List files |
| `grep(pattern, rel_dir, file_glob, case_sensitive, max_results)` | Code search |

</details>

<details>
<summary>🔨 Build and Launch (4)</summary>

| Tool | Description |
|------|-------------|
| `run_gradle(task, background, timeout, java_home)` | Run Gradle task |
| `client_status()` | Background client status |
| `stop_client()` | Stop background client |
| `open_idea(project)` | Open project in IDEA |

</details>

<details>
<summary>📊 Logs (1)</summary>

| Tool | Description |
|------|-------------|
| `get_logs(source, lines, mode, filter_regex)` | Read logs (`latest` / `debug` / `crash` / `run`) |

</details>

<details>
<summary>🖥️ GUI Automation (9)</summary>

| Tool | Description |
|------|-------------|
| `screenshot(target, save_path)` | Window screenshot (`minecraft` / `idea` / `screen` / title) |
| `focus_window(title)` | Bring window to foreground |
| `maximize_window(title)` | Maximize window |
| `list_windows(filter)` | List windows |
| `press_key(keys, interval)` | Press key (`f3`, `ctrl+s`) |
| `type_text(text, interval)` | Type ASCII text |
| `click_at(x, y, button, clicks)` | Click at coordinates |
| `get_mouse_position()` | Mouse position |
| `wait(seconds)` | Delay (up to 120s) |

</details>

<details>
<summary>👀 Observation and Integration (3)</summary>

| Tool | Description |
|------|-------------|
| `show_in_idea(rel_path, line)` | Open file in running IDEA |
| `recent_activity(lines)` | Server call journal |
| `project_brief()` | Project dossier (loader, modId, packages) |

</details>

<details>
<summary>🧪 Analysis and Configuration (3)</summary>

| Tool | Description |
|------|-------------|
| `probe_mod(target)` | Detect mod format (.jar or folder) |
| `configure(project_root, java_home, idea_path, loader)` | Initial setup via chat |
| `ping()` | Connectivity check + config status |

</details>

---

## 🔄 Typical Workflows

### Code Edit Cycle

```
grep / read_file → patch_file (fragment EXACTLY from read_file) →
run_gradle("compileJava") until exit=0 → show_in_idea(edited file) →
stop_client() → run_gradle("runClient", background=True) →
wait(45) → get_logs(source="run", filter_regex="ERROR|Exception")
```

### Crash Analysis

```
get_logs(source="crash", mode="head", lines=120) → stack trace →
grep / read_file → code edit cycle
```

### Visual Verification

```
client_status → focus_window("Minecraft") →
screenshot(save_path=...) → press_key / type_text / click_at →
stop_client()
```

---

## ⚠️ Hard Rules

- `runClient` **only** with `background=True` (otherwise blocks until timeout)
- Before each new `runClient`, always call `stop_client()` first
- Before `patch_file`, always do `read_file` — fragment must match source exactly, character-for-character (including indentation)
- Read crash reports with `mode="head"` (stack trace is at the top of the file)
- Java code changes require `compileJava` **before** `runClient`
- Resource changes (textures / JSON / lang) only need client restart
- Never edit `mod_config.json` via `write_file` — use `configure()` instead
- Before major refactoring, ask a human to do `git commit` (backups exist in `backups/`, but git is more reliable)

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: No module named 'mcp'` | Run `pip install "mcp[cli]<2"` (v2 broke backward compatibility) |
| Client can't see tools (HTTP) | Use SSE transport (URL `/sse`), not `streamable-http` (`/mcp`) |
| `JAVA_HOME not set` | Set `java_home` in `mod_config.json` or environment variable `JAVA_HOME` |
| `gradlew.bat not found` | Check `project_root` in `mod_config.json` — this must be the mod project root |
| Duplicate messages on second chat call (stdio) | Switch to SSE daemon |
| Gradle "hangs" until timeout | This is normal: output goes to file (`logs/`), wait for completion. First `compileJava` can take minutes |
| Black screenshot | Add `time.sleep(0.1)` before `sct.grab()` in `screenshot()` |
| `list_windows` returns empty list | Windows with empty titles are filtered; this is normal |
| `type_text` doesn't type Cyrillic | `pyautogui` limitation; ASCII is usually sufficient for game commands |
| AI says "tools hung" | Server is likely alive. Check `recent_activity` from another chat or open a new one |

---

## 📂 Project Structure

```
qwen-idea-mcp/
├── server.py                       # Main server (26 tools)
├── requirements.txt                # Dependencies
├── README.md                       # This documentation
├── INSTRUCTIONS_FOR_AI.md          # Instructions for AI (v2)
├── mod_config.example.json         # Config template (public)
├── mod_config.json                 # Local config (git-ignored)
├── test_all_tools.py               # Auto-test all 26 tools
├── backups/                        # File backups before edits (git-ignored)
├── logs/                           # gradle/runClient output (git-ignored)
├── state.json                      # Background client PID (git-ignored)
└── server_debug.log                # Call black box log (git-ignored)
```

---

## 🧪 Auto-Test

```bash
# In one window — daemon
python server.py sse

# In another — auto-test
python test_all_tools.py
```

The test bypasses the Qwen client and connects directly to the SSE daemon via the `mcp` library. It verifies all 26 tools, outputs results to console and `server_debug.log`.

**Expected result v1.5:** all 26 ✅, no EXC in logs.

---

## 🗺️ Roadmap

Current tasks — see [Issues](https://github.com/VladMineModDev/qwen-idea-mcp/issues):

- [ ] **Fabric loader support** — separate `mod_config.fabric.example.json`, adapt `run_gradle` and `get_logs` by `loader` field
- [ ] **Forge (legacy) support** — support Forge 1.20.1 and below
- [ ] **Linux / macOS** — replace `tasklist`/`taskkill` with `psutil`, cross-platform auto-detection
- [ ] **ModRun brick 2: `resolve_environment`** — automatic download of correct client/loader version via Mojang piston-meta and Fabric meta API
- [ ] **ModRun brick 3: `provision_instance`** — clean test instance for any jar mod
- [ ] **ModRun brick 4: `launch_mod`** — unified launch regardless of loader
- [ ] **IntelliJ plugin bridge** — IntelliJ Platform plugin with REST/API bridge (edit highlighting, inspections, run configs from MCP)
- [ ] **Research: true universal loader** — wrapper around Sinytra Connector / Patchwork to run Fabric mods inside NeoForge and vice versa

---

## 🤝 Contributing

Pull requests welcome! Before a major PR:

1. Ensure `python test_all_tools.py` passes completely (26 ✅)
2. No `EXC` in `server_debug.log`
3. New tools must use `@traced` and `@mcp.tool()` decorators
4. Update this README and `INSTRUCTIONS_FOR_AI.md`

### Architectural Principles

- **No hardcoded paths in code** — everything via `mod_config.json` and auto-detection
- **Automatic backups** — every edit saved to `backups/`
- **Black box logging** — every call logged to `server_debug.log` (START / END / EXC)
- **Dynamic dossier** — project specifics derived from `project_brief()`, not hardcoded in instructions

---

## 📄 License

MIT License — use as you wish. Details in the `LICENSE` file.

---

## 🙏 Acknowledgments

- [Model Context Protocol](https://modelcontextprotocol.io/) — the protocol powering everything
- [FastMCP](https://github.com/jlowin/fastmcp) — convenient Python SDK
- [pyautogui](https://pyautogui.readthedocs.io/) / [mss](https://python-mss.readthedocs.io/) / [pygetwindow](https://github.com/asweigart/pygetwindow) — GUI automation
- [NeoForge](https://neoforged.net/) / [Fabric](https://fabricmc.net/) — mod loaders
- Qwen AI — for collaborative development during Sculk Echo vibe-coding

---

**Made with ❤️ for Minecraft modders**

> If you liked this project, give it a ⭐ on [GitHub](https://github.com/VladMineModDev/qwen-idea-mcp). It helps other mod developers find the tool.