
## General Notes

* [Building extensions for VS Code](https://code.visualstudio.com/docs/extensions/overview)
* [Visual Studio Code User Interface](https://code.visualstudio.com/docs/getstarted/userinterface)
* [Visual Studio Code API Reference](https://code.visualstudio.com/docs/extensionAPI/vscode-api)

## Extension Roles

* configuration provider (meaningless without other provider)
* theme provider (themes, colors)
* menu provider
* keybinding provider
* view provider
* command provider
* task provider
* problem matching provider
* language provider
   * language config provider
   * config defaults provider
   * grammar provider
   * langauge server provider
* debugger provider (debuggers, breakpoints)
* snippet provider

## Intersection of Interaction with extensions

* manifest (package.json)
* API (called by extensions)
* API (hooks called by VS Code)
* Language Server
* Debugger