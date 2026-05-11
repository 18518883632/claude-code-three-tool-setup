---
name: three-tool-setup
description: Karpathy Skills + claude-mem + claude-code-best-practice 三件套安装于 2026-05-11
type: project
originSessionId: 22b4dbb4-8625-498c-880d-68e44891da7c
---
Installed and configured the three-tool AI coding efficiency suite on 2026-05-11:

- **Karpathy Skills** (`andrej-karpathy-skills@karpathy-skills` v1.0.0): Behavior anchor — enforces Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution
- **claude-mem** (`claude-mem@claude-mem` v13.1.0): Memory system — 6 lifecycle hooks (Setup, SessionStart, UserPromptSubmit, PreToolUse/Read, PostToolUse, Stop) auto-capture and compress operations into SQLite at ~/.claude-mem/claude-mem.db. Worker on port 37700. Config at ~/.claude-mem/settings.json (80 max memories, 50 injected per session)
- **claude-code-best-practice** (cloned to ~/claude-code-best-practice): Blueprint repo — weather-orchestrator demo copied to project .claude/ as integration test

**Why:** Establish "behavior constraint + persistent memory + best practices" closed loop for AI programming. Without these, Claude Code defaults to overconfident code generation and loses context across sessions.

**How to apply:** When debugging issues, check if Karpathy guidelines are being violated. When context seems lacking, check claude-mem worker status on port 37700. Weather-orchestrator demo at `.claude/commands/weather-orchestrator.md` tests the synergy of Commands → Agents → Skills pattern.
