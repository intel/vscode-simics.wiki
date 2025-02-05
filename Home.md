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
- CMake based Simics project (for the full set of features provided by this extension)
- The Microsoft [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
- The Microsoft [Python Extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- Simics 7.30.0 or higher for host Python usage (not required when using Python included with Simics)

## Activation

The extension gets activated when either a Simics project is opened as a VS Code Workspace, or if a .dml file is opened even outside of a Simics project workspace. However, in order to get the full feature set of the extension, a Simics project must be opened as a VS Code Workspace. A Simics project is identified by finding .project-properties/project-version file. If no project is found, the extension cannot find the paths to Simics Base or any add-ons and a lot of the functionality of the extension will not work. The [language server](#dml-language-server-dls) is started when a .dml file is opened.

## DML 1.4 Awareness

The extension includes several helpful features for writing DML 1.4 code. This includes a DML language server, linting, syntax highlighting, and snippets.

### DML Language Server (DLS)

The extension makes it convenient to write DML 1.4 based code with the help of DLS, syntax highlighting and snippets. DLS provides powerful features such as _Go to Definition_ on types, _Go to references_, syntax error messages in the editor, error messages for templates instantiated incorrectly, a configurable [linter](https://github.com/intel/dml-language-server/blob/main/example_files/example_lint_cfg.README) and more. The implementation of DLS resides in a separate [repo](https://github.com/intel/dml-language-server). Feature requests and bug reports that are related to the language server should be submitted to the [issue tracker](https://github.com/intel/dml-language-server/issues) of that repo.

#### Language Server Requirements

DLS is started automatically when a DML file is opened. For all of the features of the language server to work properly, a `dml_compile_commands.json` file must be generated (analogous to `compile_commands.json` which is frequently utilized by C/C++ language servers). A `dml_compile_commands.json` file can only be (automatically) generated for CMake based Simics projects. Thus, the full capabilities DLS is not supported for Makefile based Simics projects. For CMake based Simics projects, setting the CMake cache variable `CMAKE_EXPORT_COMPILE_COMMANDS` to `1` or `On`/`ON` during CMake configuration will ensure that a properly populated `dml_compile_commands.json` file is created and will be placed at the top level of the CMake build tree (also known as `CMAKE_BINARY_DIR`).

The extension needs to know the location of the `dml_compile_commands.json` file in order to propagate this information to DLS when it eventually launches it. This is automatically handled when using the [CMake Tools Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) (included with the [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)), to configure the CMake based Simics project. If CMake is invoked in a CLI using `cmake` to configure/build the project, then the extension's `simics-modeling.dls.compileInfoPath` configuration parameter must be set to the absolute path of the `dml_compile_commands.json` file in the `settings.json` file of the VS Code Workspace.

#### Language Server Context

DLS operates on a device level scope. This means that to get the full functionality of DLS, a DML file that has a `device` deceleration must be opened. After this has been done, all the language server features supported by DLS will work accordingly in other DML files as well that are imported by this device.

#### Linting

DLS supports linting which is [configurable](https://github.com/intel/dml-language-server/blob/main/example_files/example_lint_cfg.README). There are sane default values for the linting configuration, but to customize it, set the `simics-modeling.dls.lintCfgPath` configuration parameter to the absolute path of the configuration file in the `settings.json` file of the VS Code Workspace. To disable linting, set the `simics-modeling.dls.lintingEnabled` to `false`.

#### Restarting the Language Server (Troubleshooting)

There's a command in the extension that restarts the Language Server. Use the keyboard shortcut `F1` and start typing "Restart the DML language server".

## Debugging

TODO

## Simics Python Awareness

TODO