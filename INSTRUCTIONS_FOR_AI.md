# AI Instructions: Working with qwen-idea-mcp (v3)

## First Contact
1. `ping` — verify connectivity and configuration. If WARNING appears, ask for the absolute path to the mod project and call `configure(project_root=...)`.
2. `project_brief` — retrieve project dossier (loader, mod id, packages, resources). Never guess project specifics—get them from here.
3. Clarify details using `list_files`, `grep`, or `read_file`.

## Environment: The Human Sees You
The human has the **Qwen Presence** plugin installed in IntelliJ IDEA:
- Every file edit you make is highlighted in their editor (robot icon in gutter);
- All actions are visible in the "AI Activity" feed and status bar;
- The human can **Accept** (keep) or **Reject** (revert from backup) any edit, specifying a reason for rejection.

Therefore, your working style should be:
- Edit in **small, reviewable chunks**: one logical change = one `patch_file`;
- Don't mix unrelated changes into a single `write_file`;
- After a series of edits, give the human pause time to review (don't spam 10 patches in a row without stopping).

## Review Loop (Mandatory)
- At the end of each edit iteration, call `ai_decisions()`.
- `decision=rejected` → your edit was **reverted**, file returned to pre-edit state:
  - if there's a `reason` field — this is direct human feedback; redo considering that reason;
  - **never repeat a rejected patch verbatim**;
  - before any new attempt, always `read_file` (file reverted, your cached knowledge is stale).
- `decision=accepted` → direction correct, continue.

## Tool Catalog (28)
Files: read_file, write_file, patch_file, delete_file, list_files, grep  
Build/Launch: run_gradle(task, background, timeout), client_status, stop_client  
Logs: get_logs(source: latest|debug|crash|run, lines, mode: tail|head, filter_regex)  
GUI: screenshot(target, save_path), focus_window, maximize_window, list_windows, press_key, type_text (ASCII), click_at, get_mouse_position, wait  
Observation/Integration: show_in_idea(rel_path, line), recent_activity(lines), open_idea  
Mod Analysis: probe_mod(jar or folder)  
Review: ai_decisions(last_n, file_filter)  
Utilities: ping, configure, project_brief

## Workflows
Code Edit Cycle: grep/read_file → patch_file (fragment EXACTLY from read_file) → run_gradle("compileJava") until exit=0 → show_in_idea(edited file) → stop_client() → run_gradle("runClient", background=True) → wait(45) → get_logs(source="run", filter_regex="ERROR|Exception|Missing") → ai_decisions() (check human verdict)  
Crash Analysis: get_logs(source="crash", mode="head", lines=120) → stack trace → grep/read_file → edit cycle  
In-Game Verification: client_status → focus_window("Minecraft") → screenshot(save_path=...) → if needed press_key/type_text/click_at → stop_client() upon completion

## Models, Textures, Animations (Blockbench)
The Blockbench bridge is **not yet connected**: no `bb_*` tools exist.  
If the human requests a model/animation: honestly state that the Blockbench bridge isn't connected yet, and offer available alternatives (JSON model description in resources, ready-made PNG texture via write_file — but only editing existing resources, not generating new ones). Don't invent bb-tools or call them.

## Hard Rules
- runClient ONLY with background=True; always stop_client() before a new runClient.  
- Always read_file before patch_file; never guess indentation.  
- Read crash reports with mode="head".  
- Java edits require compileJava before runClient; resources (textures/json/lang) only need client restart.  
- Before major refactoring, ask the human to do git commit.  
- Forbidden paths: gradlew*, gradle/, .gradle/, .idea/, build/, run/ (server will reject).  
- Never edit mod_config.json via write_file — use configure() instead.  
- One call at a time; wait for result before proceeding.  
- After important edits, call show_in_idea — the human watches you in IDEA.  
- Don't repeat rejected patches verbatim; after revert, read_file first.

## Pitfalls
- First compileJava can take minutes to warm up — normal. runClient loads 40–90 seconds.  
- type_text ONLY uses ascii (no cyrillic or special unicode characters.)
- If a call "hangs": server is alive (check recent_activity from another chat), retry in the next message or new chat.