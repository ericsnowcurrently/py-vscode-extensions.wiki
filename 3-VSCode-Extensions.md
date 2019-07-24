
## General Notes

* [Building extensions for VS Code](https://code.visualstudio.com/docs/extensions/overview)
* [Visual Studio Code User Interface](https://code.visualstudio.com/docs/getstarted/userinterface)
* [Visual Studio Code API Reference](https://code.visualstudio.com/docs/extensionAPI/vscode-api)

## Extension Roles

| role (provides) | UI | contrib | hooks | other |
|-----------------|:--:|---------|:-----:|-------|
| themes | X | themes, colors |  |  |
| menus | X | menus |  |  |
| keybindings | X | keybindings |  |  |
| views | X | views, viewsContainers | 2 |  |
| commands |  | commands | 2 |  |
| tasks |  | taskDefinitions | 1 |  |
| problem matchers |  | problemMatchers, problemPatterns |  |  |
| languages | X | languages, configurationDefaults, grammars, (jsonValidation) |  | language server |
| debuggers |  | debuggers, breakpoints | 3 | debug adapter |
| snippets |  | snippets |  |  |
| resources | X | resourceLabelFormatters | 3 |  |
| extension pack |  |  |  |  |

An extension may also provide configuration, but configuration on its own is meaningless.  So the configuration "role" is implied by any other role that requires configuration.

## Intersection of Interaction with Extensions

* manifest (package.json)
* API (called by extensions)
* API (hooks called by VS Code)
* Language Server
* Debugger