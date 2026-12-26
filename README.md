# Alontas AgentGuard v1.2

**270 KB Zero-Dependency Native AI Coding Agent Firewall, Secret Scrubber & Token Slimmer**
Built in **100% Pure ALTRON v36.0** (`0% Node.js`, `0% Docker`, `0% msvcrt.dll`, `0% cloud`).

### Why Alontas AgentGuard?
- **Stops AI Coding-Agent Secret Leaks:** Automatically audits & blocks leaked API keys (`sk-`, `sk-ant-`, `ghp_`, `AKIA`, `AIza`, `xoxb-`) and dangerous unprompted allowlists (`vsce publish`, `npm publish`, `rm -rf`) in `.claude/settings.local.json`, `.codex/`, `.cursor/`, `.specstory/`, `.vscode/tasks.json`, and `.aider.chat.history.md` on every `git commit`.
- **Strips Hidden Prompt Injections:** Removes hidden `<!-- ... -->` HTML comments before content reaches your AI or review agent.
- **Universal Windows Auto-Clipboard Guardian:** Works automatically inside **ChatGPT Desktop App, Chrome, Edge, Claude Desktop, Cursor & VS Code** via native Win32 `user32.dll` clipboard hooks — copy (`Ctrl+C`) any leaky log and press `Ctrl+V` directly in chat to paste **redacted, injection-free, ~80%-slimmer** text.

### Live Verified Results (Windows 11 + Real ChatGPT Desktop)
| Scenario | Native `alontas_guard.exe` Result |
| :--- | :--- |
| Poisoned `.claude/settings.local.json` (`git commit`) | **BLOCKED** (`[CRIT-SECRET]` + `[CRIT-ALLOWLIST]`) |
| Poisoned `README.md` (`<!-- ... -->` + `../../.env`) | **BLOCKED** (`[HIGH-INJECTION]` + `[MED-TRAVERSAL]`) |
| Clean Python service | **PASS** (`0` false positives) |
| Leaky CI log -> ChatGPT Desktop (`Ctrl+C` -> `Ctrl+V`) | API key replaced with `[REDACTED_BY_ALONTAS_GUARD]`, HTML injection stripped, **-80% size**, ChatGPT diagnosed exact `src/billing/refund.py:118` bug |

### 1-Click Full-Auto Setup (Windows)
1. Download **`Alontas_AgentGuard_v1_2_Win64.zip`** from **Releases** and extract it.
2. Double-click **`INSTALL_AGENTGUARD_FULL_AUTO.bat`**.
3. Done! Global Git pre-commit protection, Windows `PATH` (`alontas_guard.exe`), and the Win32 Auto-Clipboard Guardian are all live immediately.
4. To cleanly remove everything anytime, double-click **`UNINSTALL_AGENTGUARD.bat`**.

### Try Online (No Install)
Open the live interactive playground (`index.html` on GitHub Pages) to test auditing and sanitizing right in your browser.

MIT License — Alok Bhardwaj / Alontas AI (`@alontas_ai`)
