# C Development Setup

## What This Is

A C99 hello world terminal application with full VS Code integration for the development workflow - compiling, running, and debugging with breakpoints, step-through, and variable inspection.

## Core Value

Learn C development with a complete VS Code-based development environment that supports compiling, running, and debugging with breakpoints and step-through capabilities.

## Requirements

### Validated

- Compile C99 hello world application — v1.0
- Run the compiled binary and see output — v1.0
- Compile C code from VS Code — v1.0
- Run the compiled binary from VS Code — v1.0
- Set breakpoints in source code — v1.0
- Step through code (step over, step into, step out) — v1.0
- Inspect variables during debug session — v1.0

### Active

(None — milestone complete)

### Out of Scope

- Complex build systems — Simple Makefile is sufficient for learning
- Multiple source files — Hello world should be single file
- Advanced debugging features — Core debugging is enough for learning
- Neovim integration — Switched to VS Code (simpler setup)

## Context

Shipped v1.0 with 7 LOC C, full VS Code configuration.
Tech stack: GCC, Make, VS Code, GDB, ms-vscode.cpptools extension.
Complete development workflow verified by user testing.

## Constraints

- **Standard**: C99 — Chosen for learning purposes, well-established features
- **Tooling**: Must work within VS Code — tasks.json for build/run, launch.json for debug
- **Simplicity**: Keep it minimal — this is for learning, not production

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| C99 standard | Well-established, stable, good for learning | Good |
| Single file hello world | Minimal complexity for learning workflow | Good |
| VS Code instead of Neovim | Simpler setup, lower learning curve | Good |
| GDB as default debugger | Linux standard, well-documented | Good |
| preLaunchTask chain | Ensures rebuilt binary before debug | Good |
| Debug symbols in all builds | -g flag enables Phase 2 debugging | Good |
| Strict warnings (-Wall -Wextra) | Catch issues early | Good |

---
*Last updated: 2026-01-30 after v1.0 milestone*
