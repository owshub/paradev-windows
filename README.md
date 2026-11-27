# Paradev for Windows — Download (.exe)

**Download Paradev for Windows 10 / 11 (64-bit): the unofficial Windows build of Paradev, as a ready-to-run `.exe` installer.**

Paradev is the open-source workspace for running AI coding agents — Claude Code, Codex, OpenCode, Gemini CLI, Cursor Agent and more — in parallel, each in its own Git worktree, branch and terminal. The official Paradev releases ship **macOS and Linux only** ("Windows: not yet available"). This repository exists for one purpose: **Paradev for Windows, ready to download.**

![Paradev running live on Windows — real screenshot from a Windows PC: dashboard, project on the main branch, ready to run agents](assets/paradev-windows-live.png)

*The screenshot above is Paradev from this build, running live on a real Windows PC.*

## ⬇️ Direct download

### → [Download Paradev-2.0.12-x64.exe](https://github.com/owshub/paradev-windows/releases/download/v2.0.12/Paradev-2.0.12-x64.exe)

- **Version:** 2.0.12 · **Platform:** Windows 10/11, 64-bit (x64) · **Size:** 213 MB
- **Installer type:** NSIS setup (.exe) — choose your install folder, Start-menu shortcut included
- **SHA-256:** `4dff38a3a6a922412b7d8050854397dc03595255b512ab6c7e641520293e5ad1`
- All releases: [github.com/owshub/paradev-windows/releases](https://github.com/owshub/paradev-windows/releases)
- Web page: [owshub.github.io/paradev-windows](https://owshub.github.io/paradev-windows/)

## ⚡ Install with one command (PowerShell)

Open **PowerShell** and paste this — it downloads the installer and starts it:

```powershell
curl.exe -L -o "$env:USERPROFILE\Downloads\Paradev-2.0.12-x64.exe" https://github.com/owshub/paradev-windows/releases/download/v2.0.12/Paradev-2.0.12-x64.exe; & "$env:USERPROFILE\Downloads\Paradev-2.0.12-x64.exe"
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

### 1. "Git user is not configured"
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

### 4. My agent (Claude Code / Codex) is not found
Paradev is the *workspace*, not the agent — it does not include Claude Code, Codex, or any subscription. Install the agent CLI separately (e.g. Claude Code or Codex CLI), sign in to it in a terminal once, then Paradev can run it.

### 5. "Filename too long" when cloning or building from source
Paradev has very deeply nested source files that exceed Windows' classic 260-character path limit. Enable long paths once, then retry:

```powershell
git config --global core.longpaths true
```

### 6. The app doesn't auto-update
Correct — auto-update points at the official Paradev releases, which have no Windows build. Check this repo's [releases page](https://github.com/owshub/paradev-windows/releases) for newer Windows builds and install over the top.

### 7. Still stuck?
Open an issue on this repo with a screenshot of the error, or check upstream issues at [ParadevAI/Paradev/issues](https://github.com/ParadevAI/Paradev/issues) — Windows is untested upstream, so some rough edges are expected.

## About this Windows build

- Built from the official Paradev source (v2.0.12) on a GitHub Actions `windows-latest` runner, using upstream's own electron-builder Windows target (NSIS, x64), with the native modules `node-pty` and `better-sqlite3` compiled for Windows/Electron
- Build source and workflow: [owshub/Paradev](https://github.com/owshub/Paradev) · Successful build run: [#46055575767](https://github.com/owshub/Paradev/actions/runs/46055575767)
- **Unofficial** — not made or endorsed by the Paradev team. Screenshot above is the official Paradev dashboard image from paradev.com
- Paradev itself is MIT-licensed by its authors; this repo just packages a Windows build of it

## FAQ

**Is there an official Paradev for Windows?**
No. As of v2.0.12 the official releases are macOS (.dmg) and experimental Linux (AppImage/.deb) only. This repo provides the Windows build.

**Is this the full Paradev app?**
Yes — the complete desktop app, compiled for Windows from the official source, not a web wrapper.

**Does it work on Windows 11 ARM or 32-bit Windows?**
No, this build is x64 (Intel/AMD 64-bit) only, which covers almost all Windows 10/11 PCs.
