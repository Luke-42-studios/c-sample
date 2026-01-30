# Phase 1: Basic Build - Research

**Researched:** 2026-01-30
**Domain:** C99 compilation with GCC and Make
**Confidence:** HIGH

## Summary

This phase establishes the foundation: a C99 hello world application that compiles and runs. The standard approach uses GCC with explicit C99 flags and a minimal Makefile for reproducible builds.

C99 is well-supported by GCC (`-std=c99` flag). A simple Makefile handles compilation, and debug symbols (`-g`) should be included from the start since Phase 2 adds debugging. Warning flags (`-Wall -Wextra`) catch issues early during learning.

**Primary recommendation:** Use a 15-line Makefile with explicit C99 standard, debug symbols, and warning flags. Keep main.c as simple as possible - just stdio.h and printf.

## Standard Stack

### Core

| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| GCC | System default | C compiler | Universal, excellent C99 support |
| GNU Make | System default | Build automation | Standard for C projects, available everywhere |

### Compilation Flags

| Flag | Purpose | Required |
|------|---------|----------|
| `-std=c99` | Enforce C99 standard | Yes - per project requirements |
| `-g` | Include debug symbols | Yes - needed for Phase 2 debugging |
| `-Wall` | Enable common warnings | Yes - catches mistakes during learning |
| `-Wextra` | Enable additional warnings | Recommended - more thorough checking |
| `-o` | Specify output filename | Yes - controls binary name |

**Compilation command:**
```bash
gcc -std=c99 -g -Wall -Wextra -o hello main.c
```

## Architecture Patterns

### Project Structure
```
c-sample/
├── main.c          # Single source file
├── Makefile        # Build configuration
└── .gitignore      # Exclude binary from git
```

### Hello World Pattern

The canonical C99 hello world:

```c
// Source: Standard C practice
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

**Key points:**
- `int main(void)` - explicit void parameter list is proper C99 style
- `return 0` - explicit success return, required in C99
- `\n` at end of output - ensures proper terminal flushing

### Makefile Pattern

Minimal Makefile for single-file project:

```makefile
# Source: GCC documentation, Make tutorial
CC = gcc
CFLAGS = -std=c99 -g -Wall -Wextra

TARGET = hello

$(TARGET): main.c
	$(CC) $(CFLAGS) -o $(TARGET) main.c

.PHONY: clean run
clean:
	rm -f $(TARGET)

run: $(TARGET)
	./$(TARGET)
```

**Key points:**
- `CC` and `CFLAGS` are standard Make variables
- Tab indentation required (not spaces)
- `.PHONY` prevents confusion with files named `clean` or `run`
- `run` target depends on build being complete

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Build automation | Shell scripts | Makefile | Make tracks dependencies, rebuilds only what changed |
| Compiler selection | Hardcode `gcc` in commands | `$(CC)` variable | Portability, easy to switch compilers |

## Common Pitfalls

### Pitfall 1: Spaces Instead of Tabs in Makefile
**What goes wrong:** Make fails with "missing separator" error
**Why it happens:** Make requires actual tab characters for recipe lines
**How to avoid:** Configure editor to use tabs in Makefiles, or use `cat -A Makefile` to verify
**Warning signs:** Error message mentions "missing separator"

### Pitfall 2: Missing Newline at End of Output
**What goes wrong:** Terminal prompt appears on same line as output
**Why it happens:** printf without `\n` doesn't flush in terminal
**How to avoid:** Always end printf strings with `\n`
**Warning signs:** Output looks garbled with prompt

### Pitfall 3: Forgetting Debug Symbols
**What goes wrong:** Phase 2 debugging won't work properly
**Why it happens:** Debug builds need `-g` flag, often forgotten initially
**How to avoid:** Include `-g` in CFLAGS from day one
**Warning signs:** Debugger shows memory addresses instead of variable names

### Pitfall 4: Binary in Git
**What goes wrong:** Repository bloat, conflicts on rebuild
**Why it happens:** Forgot to add binary name to .gitignore
**How to avoid:** Add binary name to .gitignore before first compile
**Warning signs:** Git status shows compiled binary as untracked

## Code Examples

### Complete main.c

```c
// C99 Hello World
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");
    return 0;
}
```

### Complete Makefile

```makefile
# C99 Hello World Build
# Compiler configuration
CC = gcc
CFLAGS = -std=c99 -g -Wall -Wextra

# Output binary name
TARGET = hello

# Default target: build the binary
$(TARGET): main.c
	$(CC) $(CFLAGS) -o $(TARGET) main.c

# Run the program
.PHONY: run
run: $(TARGET)
	./$(TARGET)

# Clean build artifacts
.PHONY: clean
clean:
	rm -f $(TARGET)
```

### .gitignore Entry

```
# Compiled binary
hello
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| K&R C style `main()` | C99 `int main(void)` | C99 (1999) | Explicit return type and params required |
| Implicit int return | Explicit `return 0` | C99 (1999) | Must explicitly return from main |

**Note:** C99 is a stable standard. No recent changes affect this simple use case. The GCC documentation confirms `-std=c99` is fully supported.

## Open Questions

None for this phase. C99 hello world is well-established territory.

## Sources

### Primary (HIGH confidence)
- [GCC C Dialect Options](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html) - C99 standard flag verification
- [GCC Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) - Wall and Wextra flag details
- [Makefile Tutorial](https://makefiletutorial.com/) - Makefile structure and .PHONY usage

### Secondary (MEDIUM confidence)
- [Stanford CS107 Make Guide](https://web.stanford.edu/class/archive/cs/cs107/cs107.1202/resources/make) - Educational Makefile patterns

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH - GCC and Make are definitive for C
- Architecture: HIGH - Single-file hello world is canonical
- Pitfalls: HIGH - Well-documented beginner issues

**Research date:** 2026-01-30
**Valid until:** Indefinite (stable domain, no expected changes)
