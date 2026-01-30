# C Neovim Development Setup

## What This Is

A simple C99 hello world terminal application with full neovim integration for the development workflow - compiling, running, and debugging.

## Core Value

Learn C development with a complete neovim-based development environment that supports compiling, running, and debugging with breakpoints and step-through capabilities.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] C99 hello world application compiles
- [ ] Compile from neovim using :make
- [ ] Run the application from neovim
- [ ] Debug from neovim with breakpoints
- [ ] Debug from neovim with step-through
- [ ] Debug from neovim with variable inspection

### Out of Scope

- Complex build systems — simple Makefile is sufficient for learning
- Multiple source files — hello world should be single file
- Advanced debugging features — core debugging is enough for learning

## Context

This is a learning project for C development. The user already uses neovim as their editor and wants to understand how to set up a complete development workflow within neovim for C programming, including compilation, execution, and debugging.

## Constraints

- **Standard**: C99 — Chosen for learning purposes, well-established features
- **Tooling**: Must work within neovim — nvim-dap for debugging, :make for compilation
- **Simplicity**: Keep it minimal — this is for learning, not production

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| C99 standard | Well-established, stable, good for learning | — Pending |
| Single file hello world | Minimal complexity for learning workflow | — Pending |
| neovim-dap for debugging | Neovim-native debugging integration | — Pending |

---
*Last updated: 2026-01-30 after initialization*
