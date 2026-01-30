# Roadmap: C Neovim Development Setup

**Created:** 2026-01-30
**Depth:** Quick
**Phases:** 3

## Overview

This roadmap builds a complete C development workflow within neovim. We start with a basic C99 hello world application that compiles and runs, then add debugging capabilities (breakpoints, step-through, variable inspection), and finally integrate everything into neovim with :make, quick run bindings, and nvim-dap plugin.

---

## Phases

### Phase 1 - Basic Build

**Goal:** C99 hello world application compiles and runs successfully.

**Dependencies:** None

**Requirements:**
- BUILD-01: Compile C99 hello world application
- BUILD-02: Run the compiled binary and see output

**Success Criteria:**
1. User can compile `main.c` and get a working binary
2. User can run the binary and see "Hello, World!" output
3. Compilation and execution work consistently across rebuilds

**Plans:** 1 plan

Plans:
- [x] 01-01-PLAN.md — Create C99 hello world with Makefile and verify build/run

---

### Phase 2 - Debug Core

**Goal:** User can debug the application with breakpoints, step-through, and variable inspection.

**Dependencies:** Phase 1 (must have working binary)

**Requirements:**
- DEBUG-01: Set breakpoints in source code
- DEBUG-02: Step through code (step over, step into, step out)
- DEBUG-03: Inspect variables during debug session

**Success Criteria:**
1. User can set a breakpoint and execution stops at that line
2. User can step through code using step over, step into, and step out commands
3. User can view variable values while paused in the debugger

**Plans:** 1 plan

Plans:
- [ ] 02-01-PLAN.md — Enable LazyVim DAP extras for C debugging

---

### Phase 3 - Neovim Workflow

**Goal:** All compile, run, and debug actions are available within neovim.

**Dependencies:** Phase 1 (for compile/run), Phase 2 (for debugging)

**Requirements:**
- NEOV-01: Compile with `:make` command in neovim
- NEOV-02: Quick run binding to execute application
- NEOV-03: nvim-dap plugin integration for debugging

**Success Criteria:**
1. User can compile by running `:make` in neovim
2. User can run the application with a quick key binding from neovim
3. User can set breakpoints and debug from within neovim using nvim-dap

---

## Progress

| Phase | Status | Progress |
|-------|--------|----------|
| 1 - Basic Build | Complete | ██████████ 100% |
| 2 - Debug Core | Planned | ░░░░░░░░░░ 0% |
| 3 - Neovim Workflow | Not Started | ░░░░░░░░░░ 0% |

---

**Last updated:** 2026-01-30
