# Hyprcompat

**Hyprcompat** is a compatibility and translation layer for Hyprland configuration files.

The project is currently under active development.

> **Status:** Experimental / WIP

## What is Hyprcompat?

Hyprcompat aims to provide a structured way to process Hyprland configuration files and translate configuration constructs into other representations.

The project is built in C with CMake and currently focuses on developing the underlying lexer and configuration-processing infrastructure.

## Getting Started

### Requirements

* Linux
* C compiler
* CMake
* Git

### Building

Clone the repository:

```bash
git clone https://github.com/maximzero0910/hyprcompat.git
cd hyprcompat
```

Configure the project:

```bash
cmake -B build
```

Build:

```bash
cmake --build build
```

The resulting executable is placed in:

```text
build/hyprcompat
```

## Architecture

Hyprcompat is being developed around a pipeline for processing configuration files:

```text
Hyprland configuration
        │
        ▼
      Lexer
        │
        ▼
      Tokens
        │
        ▼
      Parser
        │
        ▼
 Configuration representation
        │
        ▼
     Translation
```

The architecture is still evolving, so some components shown above are planned rather than fully implemented.

## Lexer

The lexer is responsible for reading the configuration file and converting its contents into a sequence of tokens.

Lexer state includes information such as:

* Current file position
* Current character
* Line number
* Column number

The lexer also provides position-management functionality intended to keep the underlying file position and logical lexer position synchronized.

See:

* [[Lexer]]
* [[Lexer State]]
* [[File Seeking]]

## Development

The project uses:

* **C** for implementation
* **CMake** for the build system
* **Git** for version control
* **GitHub Actions** for continuous integration

Every push and pull request is currently built on a Linux runner using CMake.

## Project Status

Hyprcompat is currently in the early development stage.

Current work includes:

* Lexer implementation
* Variable recognition
* Lexer position tracking
* Configuration parsing infrastructure
* Build automation

Features and internal APIs may change significantly during development.

## Contributing

Contributions are welcome.

Before making substantial changes, familiarize yourself with the existing architecture and lexer design. Keep changes focused and avoid introducing unnecessary dependencies.

For development information, see [[Development Setup]] and [[Architecture Overview]].

## License

See the project's [`[LICENSE](https://github.com/maximzero0910/hyprcompat/blob/main/LICENSE)`](https://github.com/maximzero0910/hyprcompat/blob/main/LICENSE) file for licensing information.
