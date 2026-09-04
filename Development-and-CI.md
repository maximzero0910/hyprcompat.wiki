

## Build System

Hyprcompat uses CMake.

A local build can be created with:

```bash
cmake -B build
cmake --build build
```

The build output is generated in the `build/` directory.

## Continuous Integration

Hyprcompat uses GitHub Actions to verify that the project can be configured and compiled on Linux.

The CI pipeline currently performs:

1. Repository checkout
2. CMake configuration
3. Project compilation

Conceptually:

```text
Push / Pull Request
        │
        ▼
 GitHub Actions
        │
        ▼
 Checkout repository
        │
        ▼
  CMake configure
        │
        ▼
     Compile
        │
        ▼
   Build succeeds
```

A successful CI run confirms that the current source tree can be configured and compiled in the CI environment.

## Testing

Automated behavioral tests are planned as the project develops.

Compilation success alone does not verify lexer correctness. Future CI should include tests for:

* Token recognition
* Variable recognition
* Line tracking
* Column tracking
* File seeking
* Invalid configuration input
* Parser behavior

## Development Philosophy

Hyprcompat is being developed incrementally.

Internal components should have clear responsibilities and interfaces. In particular, state that belongs to the lexer should be managed by the lexer rather than duplicated across callers.

Avoid optimizing components before their behavior is well-defined and tested.
