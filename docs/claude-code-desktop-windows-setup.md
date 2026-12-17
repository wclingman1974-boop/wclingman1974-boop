# Claude Code Desktop — Windows Setup

A personal reference for installing and using the Claude Code desktop app on Windows.

---

## Prerequisites

- **Paid Anthropic plan** — Pro, Max, Team, or Enterprise. The free Claude.ai plan does **not** include Claude Code.
- **Git for Windows** — required for local sessions. Download: https://git-scm.com/downloads/win

## 1. Install the app

1. Download the Windows installer:
   - **x64:** https://claude.ai/api/desktop/win32/x64/setup/latest/redirect
   - **ARM64:** https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect
2. Run the installer (no Administrator needed).
3. The desktop app bundles Claude Code — you do **not** need Node.js or the CLI separately.

## 2. First launch

1. Open **Claude** from the Start menu.
2. Sign in with your Anthropic account.
3. Click the **Code** tab at the top center.
   - "Upgrade" prompt → your account isn't on a paid plan yet.
   - "Sign in online" prompt → complete it, then restart the app.
   - 403 error → see troubleshooting link at the bottom.

## 3. Open a real project

1. Start a new session in the **Code** tab.
2. Choose **Local** (uses the real files on your PC).
3. Click **Select folder** and pick your project directory.

To grab one of your public repos first, open a terminal and run:

```bash
git clone https://github.com/wclingman1974-boop/claude-api-proxy
# or
git clone https://github.com/wclingman1974-boop/ebay-oauth-manager
```

Then select that cloned folder in the app.

## 4. Run your first task

1. Pick a model from the dropdown next to the send button.
2. Type a small task to confirm it works, e.g.:
   - `Summarize what this project does`
   - `Create a CLAUDE.md with instructions for this codebase`
3. By default you're in **Manual mode** — Claude shows a diff with **Accept / Reject**. Nothing changes on disk until you accept.

## Handy shortcuts & tips

| Action | How |
|---|---|
| Pull a file into context | Type `@filename` in the prompt |
| Browse slash commands / skills | Type `/` or click **+** |
| Open integrated terminal | **Ctrl + `** |
| Interrupt Claude | Click the stop button |
| Review changes | Click the `+12 -1` indicator → diff view |

**Permission modes:**
- **Manual** — asks before editing files or running commands (default)
- **Accept edits** — auto-applies file edits for faster iteration
- **Plan** — proposes an approach without editing anything

## Am I on desktop or online?

- **Desktop** = a standalone app window, with a **Local / Select folder** option that opens your real files.
- **Online** = a browser tab at `claude.ai/code`, working on a cloned GitHub repo in a temporary cloud container (no direct access to your local files).

## Optional: the terminal CLI

The desktop app does **not** require this. If you want `claude` in a terminal too:

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Then `claude` in any project folder, or `claude doctor` to verify.

## Links

- Desktop quickstart: https://code.claude.com/docs/en/desktop-quickstart
- Full desktop reference: https://code.claude.com/docs/en/desktop
- Install / login troubleshooting: https://code.claude.com/docs/en/troubleshoot-install
