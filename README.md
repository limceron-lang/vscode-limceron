# Limceron for VS Code

VS Code extension for the Limceron programming language.

## Features

- Diagnostics (errors and warnings inline)
- Autocompletion (keywords, builtins, identifiers)
- Hover information (function signatures, type info)
- Go to definition (functions, structs, agents)

## Architecture

Uses the built-in LSP server in the Limceron compiler:

```bash
limceron lsp
```

The extension connects to this LSP server over stdin/stdout.

## Status

Skeleton — LSP server is implemented in the compiler, extension packaging pending.

## Quick links

- [Main repository](https://github.com/limceron/limceron)
