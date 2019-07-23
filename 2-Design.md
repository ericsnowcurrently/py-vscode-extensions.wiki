In addition to an overall design, we further split it into phases:

1. core (AKA [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)) - supports the most important parts of the manifest and API, for key roles
2. intermediate - supports the most important parts of the manifest and API, for all roles
3. api complete - supports the full manifest and API
4. complete - supports language server and debug adapter
5. extras - more tooling to simplify creating extensions (e.g. generate .vsix)

| phase | roles | manifest | API | LS | DA |
|-------|-------|----------|-----|:--:|:--:|
| core | limited | essential-only | essential-only |  |  |
| intermediate | all | essential-only | essential-only |  |  |
| api complete | all | all | all |  |  |
| complete | all | all | all | X | X |
| extras | all | all | all | X | X |

## Overall Design

objectives:
* ...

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


## Phases

### Core

...

### Intermediate

...

### API Complete

...

### Complete

...