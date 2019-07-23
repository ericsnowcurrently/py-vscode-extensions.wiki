
## General Notes

* [Building extensions for VS Code](https://code.visualstudio.com/docs/extensions/overview)
* [Visual Studio Code User Interface](https://code.visualstudio.com/docs/getstarted/userinterface)
* [Visual Studio Code API Reference](https://code.visualstudio.com/docs/extensionAPI/vscode-api)

## Extension Roles

| role | UI | contrib | hooks | other |
|------|:--:|---------|:-----:|-------|
| theme provider | X | themes, colors |  |  |
| menu provider | X | menus |  |  |
| keybinding provider | X | keybindings |  |  |
| view provider | X | views, viewsContainers | 2 |  |
| command provider |  | commands | 2 |  |
| task provider |  | taskDefinitions | 1 |  |
| problem matcher provider |  | problemMatchers, problemPatterns |  |  |
| language provider | X | languages, configurationDefaults, grammars, (jsonValidation) |  | language server |
| debugger provider |  | debuggers, breakpoints | 3 | debug adapter |
| snippet provider |  | snippets |  |  |
| resource provider | X | resourceLabelFormatters | 3 |  |
| extension pack |  |  |  |  |

An extension may also provide configuration, but configuration on its own is meaningless.  So the configuration "role" is implied by any other role that requires configuration.

## Intersection of Interaction with Extensions

* manifest (package.json)
* API (called by extensions)
* API (hooks called by VS Code)
* Language Server
* Debugger