# Simics Modeling Extension

The Simics modeling extension is a collection of capabilities helping model developers to become more effective in implementing, debugging and testing Simics device models. It contains/will contain the following high level features:

* Simics project awareness
* DML-1.4 awareness (language server, linting, syntax highlighting and snippets)
* Mixed language debug sessions (debug Python and DML/C/C++ simultaneously)
* Simics Python awareness (Pylance has knowledge of Simics Python libraries)

This document gives an overview of the main features and functionality of the extension.

## Requirements

There are a few requirements for running the Simics Modeling Extension.

- VS Code 1.85 or higher
- The Microsoft [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
- The Microsoft [Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- Simics 7.30.0 or higher for host Python usage

## Activation

The extension gets activated when either a Simics project is opened as a VS Code Workspace, or if a .dml file is opened even outside of a Simics project workspace. A Simics project is identified by finding .project-properties/project-version file. If no project is found, the extension cannot find the paths to Simics Base or any add-ons and a lot of the functionality of the extension will not work. When a .dml file is opened, the [language server](#language-server) is started.

## DML 1.4 Awareness

The extension includes several helpful features for writing DML 1.4 code. This includes a DML language server, linting, syntax highlighting, and snippets.

### Language Server

The extension makes it convenient to write DML 1.4 based code with the help of a DML language server, syntax highlighting and snippets. The DML language server provides powerful features such as _Go to Definition_ on types, _Go to references_, syntax error messages in the editor, error messages for templates instantiated incorrectly, a configurable [linter](https://github.com/intel/dml-language-server/blob/main/example_files/example_lint_cfg.README) and more. The implementation of the DML language server resides in a separate [repo](https://github.com/intel/dml-language-server). Feature requests and bug reports that are related to the language server should be submitted to the [issue tracker](https://github.com/intel/dml-language-server/issues) of that repo.

#### Language Server Requirements

The language server is started automatically when a DML file is opened. For all of the features of the language server to work properly, a `dml_compile_commands.json` file must be generated (analogous to `compile_commands.json` which is frequently utilized by C/C++ language servers). A `dml_compile_commands.json` file can only be (automatically) generated for CMake based Simics projects. Thus, the full capabilities of the DML language server is not supported for Makefile based Simics projects. For CMake based Simics projects, setting the CMake cache variable `CMAKE_EXPORT_COMPILE_COMMANDS` to `1` or `On`/`ON` during CMake configuration will ensure that a properly populated `dml_compile_commands.json` file is created and will be placed at the top level of the CMake build tree (also known as `CMAKE_BINARY_DIR`).

The extension needs to know the location of the `dml_compile_commands.json` file so that it can propagate this information to the DML language server when it eventually launches it.

#### Language Server Context

TODO