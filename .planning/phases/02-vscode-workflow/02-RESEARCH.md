# Phase 2: VS Code Workflow - Research

**Researched:** 2026-01-30
**Domain:** VS Code C development with GDB debugging
**Confidence:** HIGH

## Summary

This phase configures VS Code for C development including compiling, running, and debugging. The standard approach uses the Microsoft C/C++ extension (ms-vscode.cpptools) with GDB as the debugger backend. Configuration requires three JSON files in `.vscode/`: `tasks.json` for build tasks, `launch.json` for debug configuration, and optionally `c_cpp_properties.json` for IntelliSense.

The existing project already has the `-g` debug flag in the Makefile, which is a prerequisite for debugging. GDB needs to be installed on the system (not currently present). The C/C++ extension handles all debugging UI: breakpoints, stepping, variable inspection, and the debug console.

**Primary recommendation:** Install GDB via pacman, install the C/C++ extension, create `.vscode/tasks.json` to run `make`, and create `.vscode/launch.json` with `cppdbg` type and `gdb` MIMode pointing to the compiled binary.

## Standard Stack

### Core

| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| VS Code | 1.108+ | Editor/IDE | Already installed, standard for cross-platform development |
| C/C++ extension | Latest | IntelliSense + debugging | Official Microsoft extension, required for GDB integration |
| GDB | 17.1+ | Debugger backend | Standard GNU debugger, works with -g compiled binaries |

### Supporting

| Tool | Purpose | When to Use |
|------|---------|-------------|
| c_cpp_properties.json | IntelliSense configuration | Optional - for C99 standard hints and include paths |

### Configuration Files

| File | Purpose | Required |
|------|---------|----------|
| `.vscode/tasks.json` | Build task (runs make) | Yes - for compile from VS Code |
| `.vscode/launch.json` | Debug configuration | Yes - for debugging |
| `.vscode/c_cpp_properties.json` | IntelliSense settings | Optional - improves editor experience |

**Installation:**
```bash
# Install GDB (CachyOS/Arch Linux)
sudo pacman -S gdb

# Install VS Code extension (from terminal)
code --install-extension ms-vscode.cpptools
```

## Architecture Patterns

### Project Structure
```
c-sample/
├── main.c              # Source code
├── Makefile            # Build configuration (existing)
├── hello               # Compiled binary (existing)
├── .gitignore          # Excludes binary
└── .vscode/
    ├── tasks.json      # Build tasks
    ├── launch.json     # Debug configuration
    └── c_cpp_properties.json  # (optional) IntelliSense
```

### Pattern 1: Makefile Build Task

**What:** Use tasks.json to invoke existing Makefile
**When to use:** Projects with existing Makefile (like this one)
**Example:**
```json
// Source: VS Code official documentation
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build with Make",
            "type": "shell",
            "command": "make",
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"],
            "detail": "Compile using Makefile"
        }
    ]
}
```

### Pattern 2: GDB Debug Configuration

**What:** launch.json configuration for GDB debugging
**When to use:** All C debugging on Linux
**Example:**
```json
// Source: VS Code C/C++ documentation
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug C Program",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/hello",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "Build with Make"
        }
    ]
}
```

### Pattern 3: C99 IntelliSense Configuration

**What:** c_cpp_properties.json for proper C99 IntelliSense
**When to use:** Optional, improves editor experience
**Example:**
```json
// Source: VS Code C/C++ extension documentation
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": ["${workspaceFolder}/**"],
            "defines": [],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "c99",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-x64"
        }
    ],
    "version": 4
}
```

### Anti-Patterns to Avoid

- **Hardcoding absolute paths:** Use VS Code variables like `${workspaceFolder}` instead of `/home/user/project`
- **Skipping preLaunchTask:** Always link launch.json to build task so debugging uses fresh binary
- **Using external console without need:** Set `externalConsole: false` for simpler integrated terminal output

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Build integration | Shell scripts with keybindings | tasks.json | VS Code tracks errors, integrates with Problems panel |
| Debug UI | GDB commands in terminal | launch.json + C/C++ extension | Full GUI: breakpoints, variables, call stack |
| Error parsing | Manual error reading | `$gcc` problemMatcher | Automatic error highlighting in editor |

**Key insight:** The C/C++ extension provides a complete debugging GUI that wraps GDB. Never use GDB directly in terminal when VS Code debugging is available.

## Common Pitfalls

### Pitfall 1: GDB Not Installed
**What goes wrong:** Debug session fails to start with "Unable to start debugging"
**Why it happens:** C/C++ extension requires GDB as backend, not bundled
**How to avoid:** Install GDB before attempting to debug: `sudo pacman -S gdb`
**Warning signs:** Error message mentions debugger path or GDB

### Pitfall 2: Binary Not Compiled with Debug Symbols
**What goes wrong:** Breakpoints don't work, variables show as "optimized out" or memory addresses
**Why it happens:** GDB needs DWARF debug info from `-g` flag
**How to avoid:** Already handled - Makefile has `-g` in CFLAGS
**Warning signs:** Debugger shows assembly instead of source, variable values unavailable

### Pitfall 3: Wrong Program Path in launch.json
**What goes wrong:** "Unable to launch program" or debugs wrong binary
**Why it happens:** Hardcoded path doesn't match actual binary location
**How to avoid:** Use `${workspaceFolder}/hello` to match Makefile TARGET
**Warning signs:** Debug starts but nothing happens, or wrong program runs

### Pitfall 4: preLaunchTask Label Mismatch
**What goes wrong:** "Task not found" error when starting debug
**Why it happens:** preLaunchTask in launch.json doesn't match label in tasks.json exactly
**How to avoid:** Copy-paste the exact label string between files
**Warning signs:** VS Code prompts to configure task when debugging

### Pitfall 5: Old Binary After Code Changes
**What goes wrong:** Debug session shows old behavior, breakpoints hit wrong lines
**Why it happens:** preLaunchTask not configured, debugging stale binary
**How to avoid:** Always set preLaunchTask to ensure rebuild before debug
**Warning signs:** Code changes don't affect debug behavior

### Pitfall 6: Extension Not Installed
**What goes wrong:** No debug options appear, "cppdbg" type not recognized
**Why it happens:** C/C++ extension provides the debugger adapter
**How to avoid:** Install ms-vscode.cpptools extension first
**Warning signs:** launch.json shows errors about unknown type

## Code Examples

### Complete tasks.json for Makefile Project

```json
// Source: VS Code Tasks documentation
// Location: .vscode/tasks.json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build with Make",
            "type": "shell",
            "command": "make",
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"],
            "detail": "Compile C code using Makefile"
        },
        {
            "label": "Clean",
            "type": "shell",
            "command": "make",
            "args": ["clean"],
            "problemMatcher": [],
            "detail": "Remove compiled binary"
        },
        {
            "label": "Run",
            "type": "shell",
            "command": "make",
            "args": ["run"],
            "dependsOn": "Build with Make",
            "problemMatcher": [],
            "detail": "Build and run the program"
        }
    ]
}
```

### Complete launch.json for GDB Debugging

```json
// Source: VS Code C/C++ launch.json reference
// Location: .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug C Program",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/hello",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "Build with Make"
        }
    ]
}
```

### Complete c_cpp_properties.json (Optional)

```json
// Source: VS Code C/C++ extension documentation
// Location: .vscode/c_cpp_properties.json
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "c99",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-x64"
        }
    ],
    "version": 4
}
```

## Debugging Workflow Reference

### Keyboard Shortcuts

| Action | Shortcut | Description |
|--------|----------|-------------|
| Toggle Breakpoint | F9 | Add/remove breakpoint on current line |
| Start/Continue | F5 | Start debugging or continue execution |
| Stop | Shift+F5 | End debug session |
| Step Over | F10 | Execute line, skip into functions |
| Step Into | F11 | Execute line, enter functions |
| Step Out | Shift+F11 | Run until current function returns |

### Breakpoint Types

| Type | How to Set | Use Case |
|------|------------|----------|
| Line breakpoint | Click gutter or F9 | Stop at specific line |
| Conditional | Right-click breakpoint > Edit | Stop only when condition true |
| Function | Run view > Breakpoints > Add Function | Stop at function entry |

### Variable Inspection Methods

| Method | Location | Use Case |
|--------|----------|----------|
| Variables panel | Debug sidebar | View all local/global variables |
| Watch | Debug sidebar | Monitor specific expressions |
| Hover | Editor | Quick look at variable value |
| Debug Console | Bottom panel | Evaluate expressions on demand |

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Manual GDB in terminal | VS Code integrated debugging | VS Code 1.0+ (2016) | Full GUI, easier workflow |
| Code Runner extension | Native debug play button | C/C++ extension 1.9+ (2023) | One-click run/debug without config |
| Separate compile step | preLaunchTask | VS Code tasks 2.0 | Auto-rebuild before debug |

**Note:** VS Code 1.9+ includes a "play button" for quick run/debug without full configuration, but explicit launch.json provides more control and is recommended for learning.

## Open Questions

None for this phase. VS Code C debugging is well-documented and the configuration is straightforward.

## Sources

### Primary (HIGH confidence)
- [VS Code C++ on Linux](https://code.visualstudio.com/docs/cpp/config-linux) - Official setup guide
- [VS Code launch.json Reference](https://code.visualstudio.com/docs/cpp/launch-json-reference) - Complete configuration options
- [VS Code C++ Debugging](https://code.visualstudio.com/docs/cpp/cpp-debug) - Breakpoints, stepping, variables
- [VS Code Tasks](https://code.visualstudio.com/docs/debugtest/tasks) - tasks.json configuration

### Secondary (MEDIUM confidence)
- [C/C++ Extension Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) - Extension details
- [VS Code Keyboard Shortcuts](https://code.visualstudio.com/docs/configure/keybindings) - Debug shortcuts

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - Official VS Code documentation confirms approach
- Architecture: HIGH - JSON configurations are well-documented
- Pitfalls: HIGH - Common issues documented in official troubleshooting

**Research date:** 2026-01-30
**Valid until:** 6 months (VS Code updates regularly but core debugging is stable)

**System state noted:**
- VS Code installed: Yes (version 1.108.2)
- GDB installed: No (requires `sudo pacman -S gdb`)
- C/C++ extension: Unknown (requires check/install)
