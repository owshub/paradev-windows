# Paradev for Windows — Download (.exe)

**Download Paradev for Windows 10 / 11 (64-bit): the unofficial Windows build of Paradev, as a ready-to-run `.exe` installer.**

Paradev is the open-source workspace for running AI coding agents — Claude Code, Codex, OpenCode, Gemini CLI, Cursor Agent and more — in parallel, each in its own Git worktree, branch and terminal. The official Paradev releases ship **macOS and Linux only** ("Windows: not yet available"). This repository exists for one purpose: **Paradev for Windows, ready to download.**

![Paradev running live on Windows — real screenshot from a Windows PC: dashboard, project on the main branch, ready to run agents](assets/paradev-windows-live.png)

*The screenshot above is Paradev from this build, running live on a real Windows PC.*

## ⬇️ Direct download

### → [Download Paradev-2.0.15-x64.exe](https://github.com/owshub/paradev-windows/releases/download/v2.0.15/Paradev-2.0.15-x64.exe)

- **Version:** 2.0.15 · **Platform:** Windows 10/11, 64-bit (x64) · **Size:** 213 MB
- **Installer type:** NSIS setup (.exe) — choose your install folder, Start-menu shortcut included
- **SHA-256:** `046d3cdfecc1b1d78cfad595612a87b37b11a021db1c0e1689b25f684cc9ceb3`
- All releases: [github.com/owshub/paradev-windows/releases](https://github.com/owshub/paradev-windows/releases)
- Web page: [owshub.github.io/paradev-windows](https://owshub.github.io/paradev-windows/)

## ⚡ Install with one command (PowerShell)

Open **PowerShell** and paste this — it downloads the installer and starts it:

```powershell
curl.exe -L -o "$env:USERPROFILE\Downloads\Paradev-2.0.15-x64.exe" https://github.com/owshub/paradev-windows/releases/download/v2.0.15/Paradev-2.0.15-x64.exe; & "$env:USERPROFILE\Downloads\Paradev-2.0.15-x64.exe"
```

Prefer to do it by hand? Download the .exe from the link above, run it, and finish the setup. Then open **Paradev** from your Start menu.

> If Windows SmartScreen warns, click **More info → Run anyway** (this is an unsigned community build — see Troubleshooting below).

## What is Paradev?

Paradev (formerly Superset) is an open-source desktop app and Codex App / Conductor alternative for orchestrating many coding agents at once with your own subscriptions:

- Run Claude Code, Codex, OpenCode, Gemini, Cursor Agent, or any CLI agent in parallel
- Every task gets its own Git worktree, branch, and terminals — no juggling tabs or branches by hand
- Built-in code review, diffs, and browser previews in one workspace

Upstream project: [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) · Website: [paradev.com](https://paradev.com)

## 🛠 Troubleshooting — common issues & fixes

### 1. "Git user is not configured" — ✅ fixed in v2.0.13 for project creation (the app now supplies its own identity for its first commit when yours is unset). For your *own* commits, set your identity once as below:
Paradev shows: *Git user is not configured. Run: git config --global user.name "Your Name" && git config --global user.email "you@example.com"*

**Why:** Git stamps every commit with a name + email, and a fresh Git install doesn't know yours yet. Your Paradev *login* doesn't fill this in — Paradev's account and your local Git program are separate things, and Git only reads its own config file.

**Fix** — run once in PowerShell, with your own name and your GitHub noreply email (`YOUR-ID+YOUR-USERNAME@users.noreply.github.com`, shown on GitHub → Settings → Emails):

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list   # verify both lines are there
```

Then retry in Paradev — it never asks again on that PC.

### 2. "Windows protected your PC" (SmartScreen)
This build is **unsigned** (no paid code-signing certificate), so Windows warns on first run. Click **More info → Run anyway**. Verify your download first with the SHA-256 above if you want to be sure it's the real file.

### 3. "git is not recognized" / Git not found
Paradev needs Git installed. Get it from [git-scm.com/download/win](https://git-scm.com/download/win), or run:

```powershell
winget install --id Git.Git -e
```

Restart Paradev afterwards.

### 4. "Agent not found" / "IDE not found" after selecting one
You pick Claude Code, Codex (or "Open in VS Code") and Paradev says **not found** for every agent/IDE.

**Why:** Paradev is only the *workspace* — it does not include any agent or IDE. It looks for programs that are already installed on your PC (it searches your Windows `PATH` for `claude`, `codex`, etc.). Nothing installed = nothing found. This is the most common first-run issue on Windows.

**Fix — in v2.0.15+, just select the agent: Paradev installs Claude/Codex/Gemini/OpenCode automatically when missing, then launches it.** To install one yourself instead, then restart Paradev:

Claude Code (PowerShell):
```powershell
irm https://claude.ai/install.ps1 | iex
```
Codex (needs [Node.js](https://nodejs.org) installed first):
```powershell
npm install -g @openai/codex
```
Gemini CLI (also via Node.js):
```powershell
npm install -g @google/gemini-cli
```

Then:
1. In PowerShell run `claude --version` (or `codex --version`) — it should print a version, and `where.exe claude` should show a path
2. Run the agent once in the terminal and sign in with your own subscription (Paradev uses *your* plan, it doesn't provide one)
3. **Fully close Paradev and reopen it** — apps started from the Start menu don't see PATH changes until restarted
4. Select the agent again — it will now be found

Same story for IDEs: "Open in VS Code / Cursor" only works if that editor is actually installed on the PC.

### 5. "Filename too long" when cloning or building from source
Paradev has very deeply nested source files that exceed Windows' classic 260-character path limit. Enable long paths once, then retry:

```powershell
git config --global core.longpaths true
```

### 6. The app doesn't auto-update
Correct — auto-update points at the official Paradev releases, which have no Windows build. Check this repo's [releases page](https://github.com/owshub/paradev-windows/releases) for newer Windows builds and install over the top.

## ⚠️ Known Windows issues (found by auditing the Paradev source)

Paradev was built Mac-first; its Windows code paths are unfinished. These are real issues in the app code itself — not your PC:

1. **"Open in VS Code / Cursor" says not installed, even when it is** — the open-in-editor code has a macOS branch and a Linux branch, but *no Windows branch*. Windows is treated like Linux and the editor's `.cmd` launcher is started the Unix way, which Windows can't run, so Paradev reports it as missing.
2. **"Agent not found" for installed agents** — the helper that turns `claude` / `codex` into a full path on Mac/Linux explicitly does nothing on Windows (`if win32, return name unchanged`), and it doesn't know about `.exe` / `.cmd` extensions at all. npm-installed agents are `.cmd` files, so they get missed.
3. **Newly installed tools invisible until restart** — Paradev learns your PATH from a Unix login shell (`.zshrc`/`.bashrc` style). Windows has no such shell, so it falls back to whatever Windows Explorer knew when the app started. Install an agent → fully quit and reopen Paradev.
4. **Killing agents/terminals can leave orphan processes** — cleanup uses Unix signals (SIGTERM/SIGKILL) and doesn't kill Windows process trees (`taskkill /T`), so agent child processes can keep running after you close them.
5. **No working auto-update** — the updater points at the official Paradev releases, which contain no Windows installer. Get new Windows builds from this repo's releases page.
6. **Very long paths can break cloning/worktrees** — the repo has paths over Windows' classic 260-character limit. Run `git config --global core.longpaths true` once (fix #5 above).
7. **Notification sounds may not play** — the sound code is built around macOS `afplay`; expect silent notifications on Windows.
8. **Weaker file-permission protection** — auth tokens and the local database are protected with POSIX file modes (`0o600`), which don't restrict access on Windows the way they do on Mac/Linux.

**✅ Fixed in v2.0.15** (this repo's current build): #1 (Open-in-IDE), #2 (agent not found), the "Git user is not configured" block on project creation, #3 (environment/PATH loads fresh from the Windows registry) — plus the chat version gate falsely reporting npm-installed agents as "not found / install a newer version", automatic installation of a selected agent that isn't installed yet, PowerShell as the default terminal instead of cmd.exe, and PowerShell-correct quoting for prompts. The rest are documented so you know they're app issues, not your setup.

### 7. Settings → Environments says "Could not load environments"
This is **not** about environment variables on your PC. "Environments" in Paradev Settings is a **cloud feature** — remote workspace templates stored on Paradev's servers, tied to your Paradev account and organization. The page loads them from Paradev's cloud API, so it fails when you're not fully signed in, your session expired, your account has no organization/plan for cloud workspaces, or the network blocks the API.

**Good news:** it does not affect local work at all. Local projects, terminals and agents on your own PC don't use cloud Environments — you can safely ignore this page unless you specifically want Paradev's paid cloud workspaces. If you do want them: sign out and back into Paradev, check your plan includes cloud environments, and try again on a network without a strict firewall/VPN.

### 8. Still stuck?
Open an issue on this repo with a screenshot of the error, or check upstream issues at [ParadevAI/Paradev/issues](https://github.com/ParadevAI/Paradev/issues) — Windows is untested upstream, so some rough edges are expected.

## About this Windows build

- Built from the official Paradev source (v2.0.15) on a GitHub Actions `windows-latest` runner, using upstream's own electron-builder Windows target (NSIS, x64), with the native modules `node-pty` and `better-sqlite3` compiled for Windows/Electron
- Build source and workflow: [owshub/Paradev](https://github.com/owshub/Paradev) · Successful build run: [#46055575767](https://github.com/owshub/Paradev/actions/runs/46055575767)
- **Unofficial** — not made or endorsed by the Paradev team. Screenshot above is the official Paradev dashboard image from paradev.com
- Paradev itself is MIT-licensed by its authors; this repo just packages a Windows build of it

## FAQ

**Is there an official Paradev for Windows?**
No. As of v2.0.12 the official releases are macOS (.dmg) and experimental Linux (AppImage/.deb) only. This repo provides the Windows build.

**Why didn't the installer ask for administrator permission? Is it really installed, or does it only run?**
It really installed. This build uses a *per-user* install: it puts Paradev in your own account folder (`%LOCALAPPDATA%\Programs\Paradev`), which Windows doesn't protect, so no admin prompt is needed. That's why it appears in your Start menu and remembers your projects between launches — a portable "run-only" app wouldn't. It also means Paradev is installed for your Windows account only, not for other users of the same PC.

**Is this the full Paradev app?**
Yes — the complete desktop app, compiled for Windows from the official source, not a web wrapper.

**Does it work on Windows 11 ARM or 32-bit Windows?**
No, this build is x64 (Intel/AMD 64-bit) only, which covers almost all Windows 10/11 PCs.
