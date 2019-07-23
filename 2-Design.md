In addition to an overall design, we further split it into phases:

1. core (AKA [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product)) - supports the most important parts of the manifest and API, for key roles
2. intermediate - supports the most important parts of the manifest and API, for all roles
3. api complete - supports the full manifest and API
4. complete - supports language server and debug adapter

| phase | roles | manifest | API | LS | DA |
|-------|-------|----------|-----|:--:|:--:|
| core | limited | essential-only | essential-only |  |  |
| intermediate | all | essential-only | essential-only |  |  |
| api complete | all | all | all |  |  |
| complete | all | all | all | X | X |

## Overall Design

...

## Phases

### Core

...

### Intermediate

...

### API Complete

...

### Complete

...