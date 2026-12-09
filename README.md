# Spyret

[![Build and tests](https://github.com/sidprasad/spyret/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/sidprasad/spyret/actions/workflows/test.yml)
[![npm version](https://img.shields.io/npm/v/spyret)](https://www.npmjs.com/package/spyret)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Spyret connects [Pyret](https://pyret.org/) values to
[Spytial](https://github.com/sidprasad/spytial-core) diagrams.
`toDataInstance(value, runtime)` turns a Pyret value into relational data for
Spytial; `await getSpytialSpec(value, runtime)` walks its reachable values and
collects one YAML string per distinct `_spytial` hook. Hooks can return typed
Pyret rules or raw YAML; values without hooks return `[]`. The JavaScript API
runs without an IDE, and the browser library lets Pyret programs display diagrams
in CPO through an import.

Spyret owns the Pyret integration. Spytial Core owns layout semantics, queries,
solving, and graph rendering. [Spyret-IDE](https://github.com/sidprasad/spyret-ide)
is a separate Pyret editor and host. See the [integration and version
history](docs/IDE_MIGRATION.md) for the two import forms.

## JavaScript

```sh
npm install spyret
```

```js
import { toDataInstance, getSpytialSpec } from 'spyret';

// Use the Pyret runtime that owns the value, while it is idle or paused.
const instance = toDataInstance(pyretValue, runtime);
const specs = await getSpytialSpec(pyretValue, runtime); // string[]
// Pass the data and layout specs to Spytial-Core.
```

`toDataInstance` returns an `IDataInstance` and never invokes hooks. The collector
handles cycles and calls each distinct hook once. See the
[hook contract and typed rules](docs/SPYTIAL_HOOKS.md) for composition, errors and
runtime requirements. For portable snapshots and reconstruction, see the
[capture API](docs/PYRET_CAPTURE.md).

## Pyret: import, describe, display

A maintainer runs `npm run release:drive` and follows the
[CPO-save and Drive publishing instructions](docs/RELEASING.md). The native
JavaScript file needs CPO per-file authorization; a public Drive upload alone
is insufficient. Verify access with a second account before distributing the
versioned wrapper, which combines typed rule constructors and diagram functions:

```pyret
# Use the import line supplied by the library maintainer.
import shared-gdrive("spyret-vVERSION.arr", "WRAPPER_DRIVE_FILE_ID") as S

data Tree:
  | leaf(value)
  | branch(left, right)
sharing:
  method _spytial(self):
    [list: S.orientation({selector: "left + right", directions: [list: S.below]})]
  end
end

S.diagram(branch(leaf(1), leaf(2)))
```

`diagram` collects the reachable types' rules, relationalizes the value and displays
a diagram. Compose rules with ordinary Pyret lists; constructors such as
`orientation`, `align` and `group` handle their constraint/directive category.
`S.diagram([list: 1, 2, 3])` also works without any hooks. To supply rules explicitly,
use `S.diagram-with-rules(value, rules)`, or `S.diagram(value, yaml)` for YAML.
See the [layout rule guide](docs/SPYTIAL_LANGUAGE.md) for examples and meaning,
and the [rule reference](docs/SPYTIAL_RULES_REFERENCE.md) for every constructor.
These examples use the upcoming 0.4.0 API. Published 0.3.0 wrappers use
positional rule arguments and separate `-with` constructors; 0.2.0 also uses
prefixed enum names such as `S.direction-below`. `release:drive` prints an
example matching the release it downloads. Every rule in 0.4.0 takes one record
containing required and optional fields, with typed constructors for nested
styles. Update existing calls and use the wrapper and native module from the
same release.

The import form depends on the host and file:

| Import | What it loads |
| --- | --- |
| `shared-gdrive("spyret-vVERSION.arr", "WRAPPER_DRIVE_FILE_ID")` | The versioned release wrapper in CPO: typed rules and diagram functions in one import. |
| `url("https://raw.githubusercontent.com/…/spyret-vVERSION.arr")` | A GitHub-hosted Pyret wrapper: typed rules and diagram functions in one import. It imports the native module from Drive internally. |
| `gdrive-js("spyret-vVERSION.js", "NATIVE_DRIVE_FILE_ID")` | The versioned native JavaScript module in CPO, providing diagram functions. |
| `js-file("path/to/spyret")` | The same native module in a browser host with a filesystem bridge. |

A plain `url(...)` import cannot load native JavaScript. The packaged renderer
supports CPO; other browser hosts need an adapter. No changes to CPO itself are
required, although the library uses private CPO display APIs. See the
[hosting and import guide](docs/BROWSER_LIBRARY.md) for details about published imports.

## Development

Requires Node 22 or later. The development dependency on released Core 6.5.1
provides its public interface types and tests layout/query compatibility. The
headless entry includes the types and runs without a Core runtime. Normal
development starts with this checkout and npm. The upstream-runtime tests
described below also need an official Pyret checkout.

```sh
npm ci
npm run typecheck
npm run build
npm test
```

To run against an unmodified `brownplt/pyret-lang` checkout, build its `lang/`
directory with `npm ci --ignore-scripts && make phaseA`, then run:

```sh
npm run test:upstream -- /path/to/pyret-lang/lang
npm run test:program -- /path/to/pyret-lang/lang
npm run test:spytial -- /path/to/pyret-lang/lang
REIFY_SEED=1 npm run test:pbt -- /path/to/pyret-lang/lang
REIFY_SEED=2 npm run test:pbt -- /path/to/pyret-lang/lang
```

CI pins upstream revision `6e62dcda5298606aa0abe66a372c4eb17a38db85`.
The unit suite includes 2,000 generated graphs across two seeds. Each upstream
PBT job compiles actual Pyret programs with fixed cases, 12 generated cases
per construct family, 100 mixed values, and 20 generated datatype declarations.
The decoder receives only JSON snapshots, and Pyret check blocks compare
inspection strings. See the [reification contract and test coverage](docs/PYRET_RELATIONALIZATION.md#reification-contract).

CommonJS and ES modules import `spyret`. The `spyret/global` export is the
headless API packaged as `dist/spyret.global.js` and exposed as `window.Spyret`.
Use `spyret/browser` for browser host integration or `spyret/pyret-module` for
the native module imported by Pyret.

## npm releases

The standalone browser module loads the release's pinned Core bundle on demand.
`npm run test:package` verifies the actual tarball in an isolated consumer.
Version tags trigger the unit/package suite and both upstream PBT seeds before
publishing to npm and GitHub. To prepare the latest release for Google Drive,
run `npm run release:drive` and follow the upload prompts.
See [manual release instructions](docs/RELEASING.md).

## Migration and provenance

The adapters and structural tests were extracted from
[Spytial-Core](https://github.com/sidprasad/spytial-core), including the capture
work in PR #618. Runtime fixture generators came from
[Spyret-IDE](https://github.com/sidprasad/spyret-ide). Both are maintained by
Siddhartha Prasad. Core retains its existing Pyret exports temporarily for
compatibility; new Pyret functionality belongs here.
