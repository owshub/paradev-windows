# Paradev for Windows — Download (.exe)

**Download Paradev for Windows 10 / 11 (64-bit): the unofficial Windows build of Paradev, as a ready-to-run `.exe` installer.**

Paradev is the open-source workspace for running AI coding agents — Claude Code, Codex, OpenCode, Gemini CLI, Cursor Agent and more — in parallel, each in its own Git worktree, branch and terminal. The official Paradev releases ship **macOS and Linux only** ("Windows: not yet available"). This repository exists for one purpose: **Paradev for Windows, ready to download.**

## ⬇️ Download Paradev for Windows

### → [Download Paradev-2.0.12-x64.exe](https://github.com/owshub/paradev-windows/releases/download/v2.0.12/Paradev-2.0.12-x64.exe)

- **Version:** 2.0.12 · **Platform:** Windows 10/11, 64-bit (x64) · **Size:** 213 MB
- **Installer type:** NSIS setup (.exe) — choose your install folder, Start-menu shortcut included
- **SHA-256:** `4dff38a3a6a922412b7d8050854397dc03595255b512ab6c7e641520293e5ad1`
- All releases: [github.com/owshub/paradev-windows/releases](https://github.com/owshub/paradev-windows/releases)

## Install

1. Download `Paradev-2.0.12-x64.exe` from the link above
2. Run it. If Windows SmartScreen warns, click **More info → Run anyway** (this is an unsigned community build)
3. Finish the setup, then open **Paradev** from your Start menu
4. Add a repository, or clone one, and run your coding agents in parallel

All you need on your PC is [Git](https://git-scm.com/download/win). The `gh` CLI is optional and enables pull-request workflows.

## What is Paradev?

Paradev (formerly Superset) is an open-source desktop app and Codex App / Conductor alternative for orchestrating many coding agents at once with your own subscriptions:

- Run Claude Code, Codex, OpenCode, Gemini, Cursor Agent, or any CLI agent in parallel
- Every task gets its own Git worktree, branch, and terminals — no juggling tabs or branches by hand
- Built-in code review, diffs, and browser previews in one workspace

Upstream project: [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) · Website: [paradev.com](https://paradev.com)

## About this Windows build

- Built from the official Paradev source (v2.0.12) on a GitHub Actions `windows-latest` runner, using upstream's own electron-builder Windows target (NSIS, x64), with the native modules `node-pty` and `better-sqlite3` compiled for Windows/Electron
- Build source and workflow: [owshub/Paradev](https://github.com/owshub/Paradev) · Successful build run: [#46055575767](https://github.com/owshub/Paradev/actions/runs/46055575767)
- **Unofficial** — not made or endorsed by the Paradev team. Windows is untested upstream, so expect some rough edges. Auto-update is not wired to this build; check the [releases page](https://github.com/owshub/paradev-windows/releases) for newer versions
- Paradev itself is MIT-licensed by its authors; this repo just packages a Windows build of it

## FAQ

**Is there an official Paradev for Windows?**
No. As of v2.0.12 the official releases are macOS (.dmg) and experimental Linux (AppImage/.deb) only. This repo provides the Windows build.

**Is this the full Paradev app?**
Yes — the complete desktop app, compiled for Windows from the official source, not a web wrapper.

**Does it work on Windows 11 ARM or 32-bit Windows?**
No, this build is x64 (Intel/AMD 64-bit) only, which covers almost all Windows 10/11 PCs.
