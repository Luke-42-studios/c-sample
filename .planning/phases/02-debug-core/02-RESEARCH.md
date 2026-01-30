# Phase 2: Debug Core - Research

**Researched:** 2026-01-30
**Domain:** Neovim debugging with nvim-dap and GDB for C
**Confidence:** HIGH

## Summary

This phase enables debugging the C application from within neovim using nvim-dap with GDB's native Debug Adapter Protocol (DAP) support. The project already has debug symbols (`-g` flag) in the compiled binary from Phase 1, which is the prerequisite for debugging.

The standard approach uses nvim-dap as the debugger client, GDB (version 14+) with native DAP support as the debug adapter, nvim-dap-ui for the visual debugging interface, and nvim-dap-virtual-text for inline variable display. GDB 17.1 is available in CachyOS repos which has mature DAP support via the `--interpreter=dap` flag.

The user already uses neovim 0.11.5 which fully supports nvim-dap. GDB is not currently installed but is available as version 17.1 in the package repository.

**Primary recommendation:** Install GDB, configure nvim-dap with GDB's native DAP adapter (no external debug adapter needed), add nvim-dap-ui and nvim-dap-virtual-text for a complete debugging experience. Use F5/F10/F11/F12 standard keybindings for muscle memory compatibility with other IDEs.

## Standard Stack

### Core

| Plugin | Purpose | Why Standard |
|--------|---------|--------------|
| nvim-dap | Debug Adapter Protocol client for neovim | Official DAP implementation, maintained by mfussenegger |
| GDB 14+ | GNU Debugger with native DAP support | Universal C debugger, native DAP eliminates adapter layer |
| nvim-dap-ui | Visual debugging interface | Standard UI, inspired by VSCode debug panels |
| nvim-dap-virtual-text | Inline variable display | Shows values at definition points, uses treesitter |

### Supporting

| Plugin | Purpose | When to Use |
|--------|---------|-------------|
| nvim-nio | Async IO library | Required dependency for nvim-dap-ui |
| nvim-treesitter | Syntax parsing | Required for nvim-dap-virtual-text (parser only on nvim 0.9+) |

### Why GDB Native DAP (Not vscode-cpptools or codelldb)

| Approach | Pros | Cons |
|----------|------|------|
| GDB native DAP | No external adapter needed, direct GDB communication, simpler setup | Requires GDB 14+ |
| vscode-cpptools | Well-tested, VSCode compatible | Extra binary download, more complex setup |
| codelldb | LLDB-based, good for Rust too | Overkill for simple C, LLDB not standard on Linux |

**Recommendation:** Use GDB native DAP. GDB 17.1 is available in repos, setup is simpler, and it uses the same GDB that command-line debugging would use.

### Installation

System package:
```bash
sudo pacman -S gdb
```

Neovim plugins (add to plugin manager):
```lua
-- lazy.nvim example
{
  "mfussenegger/nvim-dap",
  dependencies = {
    "rcarriga/nvim-dap-ui",
    "nvim-neotest/nvim-nio",
    "theHamsta/nvim-dap-virtual-text",
  },
}
```

## Architecture Patterns

### Configuration Structure

Debug configuration lives in neovim config, not the project. For this learning project, a minimal per-project `.vscode/launch.json` is optional but not required.

```
~/.config/nvim/
├── lua/
│   └── plugins/
│       └── dap.lua      # nvim-dap configuration
```

Project-specific (optional):
```
c-sample/
├── .vscode/
│   └── launch.json      # Optional: project-specific debug config
├── main.c
├── Makefile
└── hello                # Binary with -g debug symbols
```

### Pattern 1: GDB Native DAP Adapter Configuration

**What:** Configure nvim-dap to use GDB with its built-in DAP interpreter
**When to use:** Any C/C++ debugging on Linux with GDB 14+
**Example:**

```lua
-- Source: https://codeberg.org/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation
local dap = require("dap")

dap.adapters.gdb = {
  type = "executable",
  command = "gdb",
  args = { "--interpreter=dap", "--eval-command", "set print pretty on" }
}
```

### Pattern 2: C Debug Configuration

**What:** Define how to launch C programs for debugging
**When to use:** Every C project
**Example:**

```lua
-- Source: https://codeberg.org/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation
dap.configurations.c = {
  {
    name = "Launch",
    type = "gdb",
    request = "launch",
    program = function()
      return vim.fn.input('Path to executable: ', vim.fn.getcwd() .. '/', 'file')
    end,
    cwd = "${workspaceFolder}",
    stopAtBeginningOfMainSubprogram = false,
  },
}
```

### Pattern 3: Auto-Open/Close UI with Debug Sessions

**What:** Automatically show debug UI when debugging starts, hide when done
**When to use:** Standard setup for nvim-dap-ui
**Example:**

```lua
-- Source: https://github.com/rcarriga/nvim-dap-ui
local dap, dapui = require("dap"), require("dapui")

dapui.setup()

dap.listeners.before.attach.dapui_config = function()
  dapui.open()
end
dap.listeners.before.launch.dapui_config = function()
  dapui.open()
end
dap.listeners.before.event_terminated.dapui_config = function()
  dapui.close()
end
dap.listeners.before.event_exited.dapui_config = function()
  dapui.close()
end
```

### Pattern 4: Standard Debug Keybindings

**What:** Function key bindings matching IDE conventions
**When to use:** Every nvim-dap setup
**Example:**

```lua
-- Source: https://github.com/mfussenegger/nvim-dap README
vim.keymap.set('n', '<F5>', function() require('dap').continue() end)
vim.keymap.set('n', '<F10>', function() require('dap').step_over() end)
vim.keymap.set('n', '<F11>', function() require('dap').step_into() end)
vim.keymap.set('n', '<F12>', function() require('dap').step_out() end)
vim.keymap.set('n', '<Leader>b', function() require('dap').toggle_breakpoint() end)
vim.keymap.set('n', '<Leader>B', function() require('dap').set_breakpoint(vim.fn.input('Breakpoint condition: ')) end)
vim.keymap.set('n', '<Leader>dr', function() require('dap').repl.open() end)
```

### Anti-Patterns to Avoid

- **Using vscode-cpptools when GDB native works:** Adds unnecessary complexity and binary downloads
- **Hardcoding executable path:** Use function to prompt for path or read from project config
- **Skipping nvim-dap-ui:** The REPL alone is functional but the UI dramatically improves usability
- **Not setting up virtual text:** Inline variable values are essential for efficient debugging

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Debug UI | Custom floating windows | nvim-dap-ui | Handles scopes, stacks, watches, breakpoints, console |
| Variable display | Print statements | nvim-dap-virtual-text | Inline values at definition, highlights changes |
| Breakpoint management | Manual GDB commands | nvim-dap toggle_breakpoint | Visual signs, persistent across sessions |
| Debug adapter | Custom GDB script interface | GDB native DAP | Standardized protocol, well-tested |

**Key insight:** The DAP ecosystem provides complete tooling. Custom solutions fragment the debugging experience and miss features like variable highlighting, call stack visualization, and breakpoint persistence.

## Common Pitfalls

### Pitfall 1: Missing Debug Symbols

**What goes wrong:** Debugger shows memory addresses instead of variable names, can't set breakpoints
**Why it happens:** Binary compiled without `-g` flag
**How to avoid:** Already handled in Phase 1 - Makefile includes `-g` in CFLAGS
**Warning signs:** "No symbol table" error, variables show as hex addresses

### Pitfall 2: GDB Not Installed

**What goes wrong:** nvim-dap can't find the adapter, debugging fails to start
**Why it happens:** GDB isn't installed by default on all Linux systems
**How to avoid:** Explicitly install GDB before configuring nvim-dap
**Warning signs:** "gdb: command not found" or adapter connection errors

### Pitfall 3: Breakpoint Rejected (R Sign)

**What goes wrong:** Breakpoint shows "R" (rejected) instead of stopping execution
**Why it happens:** Source location doesn't match compiled code, or symbols resolved at compile time
**How to avoid:** Rebuild binary after code changes, set breakpoints on function entry lines
**Warning signs:** "R" sign in gutter, breakpoint never triggers

### Pitfall 4: Executable Path Confusion

**What goes wrong:** Debugging starts but runs wrong binary or fails to find file
**Why it happens:** Hardcoded path, wrong working directory, or stale binary
**How to avoid:** Use function to prompt for executable path, always rebuild before debug
**Warning signs:** Debug session starts but behavior doesn't match code

### Pitfall 5: ptrace Permission Denied (Linux Security)

**What goes wrong:** "Operation not permitted" when attaching to process
**Why it happens:** Linux Yama security module restricts ptrace by default
**How to avoid:** For launch mode (not attach), this is not an issue. For attach mode, adjust ptrace_scope
**Warning signs:** Permission denied errors mentioning ptrace

**Note for this project:** Since we're using "launch" mode (starting the debug session directly), ptrace_scope restrictions don't apply. This only matters for attaching to running processes.

### Pitfall 6: Forgetting to Rebuild

**What goes wrong:** Breakpoints hit wrong lines, variables show old values
**Why it happens:** Source code changed but binary wasn't rebuilt
**How to avoid:** Run `make` before starting debug session, or create a debug command that rebuilds first
**Warning signs:** Line numbers don't match, variable values are wrong

## Code Examples

### Complete Minimal nvim-dap Configuration for C

```lua
-- Source: Combined from nvim-dap wiki and official README
-- File: ~/.config/nvim/lua/plugins/dap.lua (or equivalent in your config)

return {
  "mfussenegger/nvim-dap",
  dependencies = {
    "rcarriga/nvim-dap-ui",
    "nvim-neotest/nvim-nio",
    "theHamsta/nvim-dap-virtual-text",
  },
  config = function()
    local dap = require("dap")
    local dapui = require("dapui")

    -- GDB native DAP adapter (GDB 14+)
    dap.adapters.gdb = {
      type = "executable",
      command = "gdb",
      args = { "--interpreter=dap", "--eval-command", "set print pretty on" }
    }

    -- C debug configuration
    dap.configurations.c = {
      {
        name = "Launch",
        type = "gdb",
        request = "launch",
        program = function()
          return vim.fn.input('Path to executable: ', vim.fn.getcwd() .. '/', 'file')
        end,
        cwd = "${workspaceFolder}",
        stopAtBeginningOfMainSubprogram = false,
      },
    }

    -- Setup UI
    dapui.setup()
    require("nvim-dap-virtual-text").setup()

    -- Auto open/close UI
    dap.listeners.before.attach.dapui_config = function()
      dapui.open()
    end
    dap.listeners.before.launch.dapui_config = function()
      dapui.open()
    end
    dap.listeners.before.event_terminated.dapui_config = function()
      dapui.close()
    end
    dap.listeners.before.event_exited.dapui_config = function()
      dapui.close()
    end

    -- Keybindings
    vim.keymap.set('n', '<F5>', dap.continue, { desc = "Debug: Start/Continue" })
    vim.keymap.set('n', '<F10>', dap.step_over, { desc = "Debug: Step Over" })
    vim.keymap.set('n', '<F11>', dap.step_into, { desc = "Debug: Step Into" })
    vim.keymap.set('n', '<F12>', dap.step_out, { desc = "Debug: Step Out" })
    vim.keymap.set('n', '<Leader>b', dap.toggle_breakpoint, { desc = "Debug: Toggle Breakpoint" })
    vim.keymap.set('n', '<Leader>B', function()
      dap.set_breakpoint(vim.fn.input('Breakpoint condition: '))
    end, { desc = "Debug: Conditional Breakpoint" })
    vim.keymap.set('n', '<Leader>dr', dap.repl.open, { desc = "Debug: Open REPL" })
  end,
}
```

### Optional: Project-Specific launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug hello",
      "type": "gdb",
      "request": "launch",
      "program": "${workspaceFolder}/hello",
      "cwd": "${workspaceFolder}",
      "stopAtBeginningOfMainSubprogram": false
    }
  ]
}
```

**Note:** launch.json is automatically loaded by nvim-dap when starting a debug session with `dap.continue()`. This is optional - the Lua configuration above works without it.

### Verify Debug Symbols in Binary

```bash
# Check if binary has debug symbols
file hello
# Expected: "hello: ELF 64-bit LSB pie executable... with debug_info, not stripped"

# Alternative: use readelf
readelf --debug-dump=info hello | head -20
# Should show debug info sections
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| vscode-cpptools adapter | GDB native DAP | GDB 14.1 (Dec 2023) | No external adapter needed |
| Manual GDB in terminal | nvim-dap integration | nvim-dap matured ~2022 | Full IDE-like debugging in neovim |
| Print debugging | Inline variable display | nvim-dap-virtual-text | See values without print statements |

**Current best practice:** Use GDB 14+ native DAP support directly. The GDB team has invested heavily in DAP support since 14.1, and versions 15+ have resolved most early issues.

## Open Questions

None for this phase. The nvim-dap + GDB native DAP stack is well-documented and the user's setup (neovim 0.11.5, CachyOS with GDB 17.1 available) is ideal.

## Sources

### Primary (HIGH confidence)
- [nvim-dap GitHub](https://github.com/mfussenegger/nvim-dap) - Official repository and README
- [nvim-dap Debug Adapter Installation Wiki](https://codeberg.org/mfussenegger/nvim-dap/wiki/Debug-Adapter-installation) - GDB native DAP configuration
- [nvim-dap-ui GitHub](https://github.com/rcarriga/nvim-dap-ui) - UI plugin documentation
- [nvim-dap-virtual-text GitHub](https://github.com/theHamsta/nvim-dap-virtual-text) - Virtual text plugin
- [GDB DAP Documentation](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Debugger-Adapter-Protocol.html) - Official GDB DAP docs

### Secondary (MEDIUM confidence)
- [nvim-dap Troubleshooting Wiki](https://codeberg.org/mfussenegger/nvim-dap/wiki/Troubleshooting) - Common issues and solutions
- [Phoronix GDB 14.1 DAP Announcement](https://www.phoronix.com/news/GNU-Debugger-GDB-14.1) - DAP feature introduction
- [neovim, dap and gdb 14.1 Blog Post](https://blog.cryptomilk.org/2024/01/02/neovim-dap-and-gdb-14-1/) - Real-world setup guide

### Tertiary (LOW confidence)
- Various community blog posts about nvim-dap keybindings - Verified against official docs

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - nvim-dap is the definitive neovim DAP client, GDB native DAP is official
- Architecture: HIGH - Configuration patterns from official wiki and README
- Pitfalls: HIGH - Documented in troubleshooting wiki and community experience

**Research date:** 2026-01-30
**Valid until:** 90 days (stable ecosystem, GDB DAP is mature)

**Environment verified:**
- Neovim: 0.11.5 (compatible)
- GDB available: 17.1 in repos (>= 14.0 required)
- Binary: compiled with `-g` flag (confirmed from Phase 1)
