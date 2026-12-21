# Spyret

Spyret draws diagrams of [Pyret](https://pyret.org/) values with
[Spytial](https://github.com/sidprasad/spytial-core).

## Pyret

[Import Spyret as `S`](docs/BROWSER_LIBRARY.md#import-a-published-version-in-cpo)
in [code.pyret.org](https://code.pyret.org/editor).

```pyret
S.diagram([list: 1, 2, 3])
```

To control the layout, add an [`_spytial` method](docs/SPYTIAL_LANGUAGE.md#a-first-diagram)
to your datatype.

## JavaScript

Install with `npm install spyret`. To get a Pyret value's
[data](docs/PYRET_RELATIONALIZATION.md) and [layout rules](docs/SPYTIAL_HOOKS.md),
call these functions while its runtime is idle or paused.

```js
import { toDataInstance, getSpytialSpec } from 'spyret';

const data = toDataInstance(value, runtime);
const specs = await getSpytialSpec(value, runtime);
```

## Development

Requires Node.js 22 or later.

```sh
npm ci
npm run typecheck
npm run build
npm test
```

[Upstream tests](docs/PYRET_CAPTURE.md#verified-runtime-and-reproducible-checks) · [Drive releases](docs/RELEASING.md)
