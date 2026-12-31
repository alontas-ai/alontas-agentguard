AI coding agent
Zero-Dependency Native AI Coding Agent Firewall, secret cleaner and token reducer.

Developed entirely using 100% Pure ALTRON v36.0 (with 0% Node.js, 0% Docker, 0% msvcrt.dll and 0% cloud).

Alontas AgentGuard
Prevents leakage of secrets from AI coding agents.
Automatically checks and prevents leaking of API keys (for example sk-, sk-ant-, ghp_, AKIA, AIza and xoxb-) and non-prompted ‘allow-lists’ (for example vsce publish, npm publish and rm -rf) from .claude/settings.local.json, .codex/, .cursor/, .specstory/, .vscode/tasks.json and .aider.chat.history.md files on each git commit.
Removes concealed HTML comments
Removes HTML comments (enclosed within <!-- ... -->) prior to sending information to an AI and/or code-reviewing agent.

Auto-clipboard (Windows)
Functions automatically within ChatGPT (Desktop App), Chrome and Microsoft Edge, as well as Claude (desktop), Cursor and VS Code – using native Windows (Win32) user32.dll functions to access the Windows clipboard. Copy (Ctrl+C) a problematic log file and then paste (Ctrl+V) into ChatGPT to obtain automatically redacted and injection-free text which is ~80% smaller than original text.
Example outcomes (Windows 11 + ChatGPT desktop)
ScenarioNative alontas_guard.exe outcome
Poisoned .claude/settings.local.json (on git commit)BLOCKED ([CRIT-SECRET] + [CRIT-ALLOWLIST])
Poisoned README.md (including <!-- ... --> and ../../.env)BLOCKED ([HIGH-INJECTION] + [MED-TRAVERSAL])
Clean Python servicePASS (0 false-positives)
Leaky CI log → ChatGPT desktop (Ctrl+C → Ctrl+V)API key was replaced with [REDACTED_BY_ALONTAS_GUARD], HTML injection removed and text reduced by 80%. ChatGPT identified a problem at src/billing/refund.py:118.
One-click installation (Windows)
1. Download Alontas_AgentGuard_v1_2_Win64.zip (from Releases) and uncompress the file.
2. Double-click INSTALL_AGENTGUARD_FULL_AUTO.bat.
3. Global Git pre-commit, Windows PATH (for alontas_guard.exe) and Windows Auto-clipboard functionality are now enabled.
4. Double-click UNINSTALL_AGENTGUARD.bat at any time to uninstall Alontas AgentGuard.

Online testing
You can test Alontas AgentGuard’s functionality (auditing and cleaning) within your web-browser by opening index.html (from GitHub Pages).

MIT licence – Alok Bhardwaj (Alontas AI – @alontas_ai).
