

Hyprcompat is designed as a processing pipeline that separates reading configuration data from interpreting and translating it.

## Processing Pipeline

```text
Input file
    │
    ▼
┌──────────┐
│  Lexer   │
└────┬─────┘
     │
     ▼
┌──────────┐
│  Tokens  │
└────┬─────┘
     │
     ▼
┌──────────┐
│  Parser  │
└────┬─────┘
     │
     ▼
┌────────────────────┐
│ Configuration AST  │
│ / representation   │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│    Translator      │
└────────────────────┘
          │
          ▼
     Output format
```

## Lexer

The lexer operates directly on the configuration file and maintains its own state.

Conceptually, the lexer tracks:

```c
file position
current character
line
column
```

The file position represents the physical position in the input stream, while line and column represent the logical source location.

This distinction is important because parser errors and diagnostics need to be able to refer to the original configuration source.

## Position Synchronization

The lexer provides a seek operation similar to the standard C `fseek()` function.

Unlike a raw `fseek()`, the lexer seek operation is responsible for keeping the lexer's metadata synchronized with the new file position.

For example:

```text
Before:

file position → 120
line          → 8
column        → 14

             lexer_seek(...)

After:

file position → target
line          → reconstructed line
column        → reconstructed column
current       → character at target
```

This prevents callers from having to manually update lexer state whenever the input stream is repositioned.

## Error Locations

Because the lexer tracks line and column information, later stages of the parser can report errors against the original source location.

For example:

```text
Unexpected token at line 12, column 7
```

rather than only reporting a byte offset.

## Current Development

The architecture is not considered final.

The lexer and token system are currently being developed before the parser and translation layers are finalized. Design decisions made in these components should therefore favor clear interfaces and predictable state management over premature optimization.
