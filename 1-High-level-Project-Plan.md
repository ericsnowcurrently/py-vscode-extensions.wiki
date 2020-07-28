The goal is to get a minimal-but-functional tool/library out there first.  Then we will add more functionality.  To get there we will divide progress into phases:

1. core (AKA [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)) - support the most important parts of the manifest and API, for key roles
2. intermediate - support the most important parts of the manifest and API, for all roles
3. api complete - support the full manifest and API
4. complete - support language server and debug adapter
5. [extras](https://github.com/ericsnowcurrently/py-vscode-extensions/wiki/2.9-Extras) - more tooling to simplify creating extensions (e.g. generate .vsix)

| phase | roles | manifest | API | LS | DA |
|-------|-------|----------|-----|:--:|:--:|
| core | limited | essential-only | essential-only |  |  |
| intermediate | all | essential-only | essential-only |  |  |
| api complete | all | all | all |  |  |
| complete | all | all | all | X | X |

The [design page](https://github.com/ericsnowcurrently/py-vscode-extensions/wiki/2-Design) covers the specifics of what is included in each phase.
The [project page](https://github.com/ericsnowcurrently/py-vscode-extensions/projects/1) covers the specific tasks.

### Proof-of-Concept

The "core" phase will start with an effort to quickly deliver a proof-of-concept, followed by a second:

1. generate an installable extension with no code (effectively manifest-only)
   * tool to init a project
   * tool to generate the extension
2. generate an extension from Python code (basic Python API, basic Py-TS backend)
   1. `activate()`: generate "hello world" notification
   2. `activate()`: generate a warning if user settings.json does not match gist (from env var)
   3. stored value: show gist URL in status bar, cmd to set it, prompt if not set

## Open Questions

* architecture?
   * transpile to TypeScript/JavaScript?
   * TS hooks to wrap Python vs. direct Python daemon?
* use setup.py/setup.cfg to configure?