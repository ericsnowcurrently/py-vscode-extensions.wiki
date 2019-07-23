
## General Notes

* [Building extensions for VS Code](https://code.visualstudio.com/docs/extensions/overview)
* [Visual Studio Code User Interface](https://code.visualstudio.com/docs/getstarted/userinterface)
* [Visual Studio Code API Reference](https://code.visualstudio.com/docs/extensionAPI/vscode-api)

## Extension Roles

| role | contrib | hooks | other |
|------|---------|:-----:|-------|
| theme provider | themes, colors |  |  |
| menu provider | menus |  |  |
| keybinding provider | keybindings |  |  |
| view provider | views, viewsContainers | X |  |
| command provider | commands | X |  |
| task provider | taskDefinitions | X |  |
| problem matcher provider | problemMatchers, problemPatterns |  |  |
| language provider | languages, configurationDefaults, grammars, (jsonValidation) |  | language server |
| debugger provider | debuggers, breakpoints | X | debug adapter |
| snippet provider | snippets |  |  |
| resource provider | resourceLabelFormatters | X |  |

An extension may also provide configuration, but configuration on its own is meaningless.  So the configuration "role" is implied by any other role that requires configuration.

## Intersection of Interaction with Extensions

* manifest (package.json)
* API (called by extensions)
* API (hooks called by VS Code)
* Language Server
* Debugger