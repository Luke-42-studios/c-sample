# Roadmap: C Development Setup

**Created:** 2026-01-30
**Depth:** Quick
**Phases:** 2

## Overview

This roadmap builds a complete C development workflow using VS Code. We start with a basic C99 hello world application that compiles and runs, then add VS Code integration for compiling, running, and debugging with breakpoints, step-through, and variable inspection.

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

### Phase 2 - VS Code Workflow

**Goal:** User can compile, run, and debug C applications from within VS Code.

**Dependencies:** Phase 1 (must have working binary)

**Requirements:**
- VSCODE-01: Compile C code from VS Code
- VSCODE-02: Run the compiled binary from VS Code
- DEBUG-01: Set breakpoints in source code
- DEBUG-02: Step through code (step over, step into, step out)
- DEBUG-03: Inspect variables during debug session

**Success Criteria:**
1. User can compile from VS Code (build task or terminal)
2. User can run the application from VS Code
3. User can set a breakpoint and execution stops at that line
4. User can step through code using step over, step into, and step out
5. User can view variable values while paused in the debugger

**Plans:** 2 plans

Plans:
- [ ] 02-01-PLAN.md — Install GDB, C/C++ extension, and create VS Code config files
- [ ] 02-02-PLAN.md — Verify complete workflow (compile, run, debug)

---

## Progress

| Phase | Status | Progress |
|-------|--------|----------|
| 1 - Basic Build | Complete | ██████████ 100% |
| 2 - VS Code Workflow | Not Started | ░░░░░░░░░░ 0% |

---

**Last updated:** 2026-01-30
