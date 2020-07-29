
objectives:
* make it easy to create VS Code extensions in Python
* no noticeable performance penalty
* hide as much inner details as possible (e.g. TS-specifics, TS<-->PY comms)
* do not inhibit later efforts to expand supported functionality (e.g. low coupling)
* maintain high test coverage (to give confidence about reliability)
* minimize (ideally zero) manual customization required in generated extension code (AKA `.build`)

workflow:
1. initialize project (using tool, e.g. `python -m vscode.extension init`)
2. update setup.cfg as needed
3. add hooks (register using e.g. `vscode.extension.hooks.register()`)
4. implement hooks (with API calls e.g. `vscode.api....()`)
5. generate the extension (using tool, e.g. `python -m vscode.extension generate`)
6. build/test/deploy the extension (for now using normal tooling)

dependencies:
* a Python binary where the extension is installed (bundled with the extension?)
* Python 3.7?

Python-TypeScript interop:
* options:
   + backend: Python "daemon" + TS wrapper around wire protocol
      - via network (socket)
      - via stdio
   + transpile Python to TypeScript/JavaScript
* initial: TS wrapper via network

## Phases

### Core

roles:
* ...

supported:
* manifest:
   + ...
* hooks (handlers & events):
   + ...
* API:
   + ...

### Intermediate

supported (on top of core):
* manifest:
   + ...
* hooks (handlers & events):
   + ...
* API:
   + ...

### API Complete

...

### Complete

...