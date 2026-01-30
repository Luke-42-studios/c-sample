# Prerequisites

This document lists the required tools for C development with VS Code debugging support.

## Required Tools

### Build Tools

| Tool | Purpose | Typically Pre-installed |
|------|---------|------------------------|
| gcc (or clang) | C compiler | Yes (most Linux distros) |
| make | Build automation | Yes (most Linux distros) |

### Debugging

| Tool | Purpose | Typically Pre-installed |
|------|---------|------------------------|
| gdb | GNU Debugger (Linux) | No - requires installation |
| lldb | LLVM Debugger (macOS alternative) | Yes (macOS with Xcode tools) |

### Editor

| Tool | Purpose | Typically Pre-installed |
|------|---------|------------------------|
| VS Code | Editor/IDE | No - requires installation |
| C/C++ extension | IntelliSense and debugging | No - install from marketplace |

## Installation Commands

### Arch Linux / CachyOS

```bash
# Build tools (usually pre-installed)
sudo pacman -S gcc make

# Debugger
sudo pacman -S gdb

# VS Code (from AUR or official repo)
# If using yay:
yay -S visual-studio-code-bin

# C/C++ extension (run from terminal)
code --install-extension ms-vscode.cpptools
```

### Ubuntu / Debian

```bash
# Build tools
sudo apt update
sudo apt install build-essential

# Debugger
sudo apt install gdb

# VS Code (download .deb from https://code.visualstudio.com/)
# Then install:
sudo dpkg -i code_*.deb

# C/C++ extension (run from terminal)
code --install-extension ms-vscode.cpptools
```

### Fedora

```bash
# Build tools
sudo dnf install gcc make

# Debugger
sudo dnf install gdb

# VS Code (add Microsoft repo first)
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code

# C/C++ extension (run from terminal)
code --install-extension ms-vscode.cpptools
```

### macOS (Homebrew)

```bash
# Build tools (Xcode command line tools)
xcode-select --install

# Debugger (lldb comes with Xcode tools, or install gdb)
brew install gdb

# VS Code
brew install --cask visual-studio-code

# C/C++ extension (run from terminal)
code --install-extension ms-vscode.cpptools
```

**Note for macOS:** The default debugger is lldb (comes with Xcode tools). If using lldb, change `MIMode` in `.vscode/launch.json` to `"lldb"` instead of `"gdb"`.

## Verification

After installation, verify tools are available:

```bash
# Check compiler
gcc --version

# Check make
make --version

# Check debugger
gdb --version    # Linux
lldb --version   # macOS

# Check VS Code
code --version

# Check C/C++ extension
code --list-extensions | grep cpptools
```

## VS Code Extension

The Microsoft C/C++ extension (`ms-vscode.cpptools`) provides:

- IntelliSense (code completion, navigation)
- Debugging integration with GDB/LLDB
- Code formatting
- Symbol search

Install via:
- VS Code Extensions sidebar: search "C/C++"
- Command line: `code --install-extension ms-vscode.cpptools`
