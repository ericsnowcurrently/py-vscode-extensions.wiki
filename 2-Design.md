In addition to an overall design, we further split it into phases:

1. core (AKA [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)) - supports the most important parts of the manifest and API, for key roles
2. intermediate - supports the most important parts of the manifest and API, for all roles
3. api complete - supports the full manifest and API
4. complete - supports language server and debug adapter
5. [extras](https://github.com/ericsnowcurrently/py-vscode-extensions/wiki/2.9-Extras) - more tooling to simplify creating extensions (e.g. generate .vsix)

| phase | roles | manifest | API | LS | DA |
|-------|-------|----------|-----|:--:|:--:|
| core | limited | essential-only | essential-only |  |  |
| intermediate | all | essential-only | essential-only |  |  |
| api complete | all | all | all |  |  |
| complete | all | all | all | X | X |

## Overall Design

objectives:
* make it easy to create VS Code extensions in Python
* no noticeable performance penalty
* hide as much inner details as possible (e.g. TS-specifics, TS<-->PY comms)
* do not inhibit later efforts to expand supported functionality (e.g. low coupling)
* maintain high test coverage (to give confidence about reliability)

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
   + TS wrapper around wire protocol via network (socket)
   + TS wrapper around wire protocol via stdio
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