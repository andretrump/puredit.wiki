The entire project resides in a monorepo consisting of the three main sections described in the following. Each "leaf-folder" corresponds to one npm package.

## `apps/`: Executable applications and demos
- **`example/`:** An example of two projectional editors for the TypeScript and Python programming languages
- **`generator/`:** An application for generating code pattern templates and projection components from samples
- **`parser-playground/`:** An experimentation playground used for debugging our pattern matching algorithm
- **`python-dsl/`:** An example of a projectional data manipulation DSL based on the Python programming language

## `packages/`: Reusable packages that together are used to create a projectional editor
- **`codemirror-typescript/`:** A client-side language server for the TypeScript programming language integrated into [CodeMirror 6](https://codemirror.net/), based on [prisma/text-editors](https://github.com/prisma/text-editors)
- **`declarative-projections/`:** A library to parse textual projections defined as YAML or JSON code
- **`language-config/`:** A shared package that contains programming language-specific configurations required during the pattern matching process
- **`parser/`:** A library for defining syntax tree patterns through code templates and finding nodes matching these patterns in a program's syntax tree
- **`projection-libs/`:** contains multiple packages of reusable projections
- **`projection-parser/`:** A lezer parser to process projection samples required by the `generator` app
- **`projections/`:** An extension for the [CodeMirror 6](https://codemirror.net/) editor for detecting syntax tree patterns in a document and replacing them with interactive projection widgets implemented as Svelte components
- **`tsconfig/`:** A common basis configuration for the TypeScript compiler
- **`utils-browser/`:** common utility functions for code running in the browser or VS Code webview
- **`utils-node/`:** Common utility functions for code running in Node.js
- **`utils-shared/`:** Common utility functions for both environments
## `vscode-extension/`: A Visual Studio Code extension to run the projectional editor
- **`editors/`:** The custom editors the extension integrates in VS Code
- **`extension/`:** The implementation of the actual VS Code extension as described in the documentation of the [VS Code Extension API](https://code.visualstudio.com/api)
- **`editor-utils/`:** Utility functions to create projectional editors for VS Code
- **`webview-interface/`:** Type definitions for for messages exchanged between the projectional editors and the VS Code extension.