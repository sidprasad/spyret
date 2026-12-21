# Spyret library and IDE ownership

The standalone Spyret library runs in CPO through Pyret's import machinery.
Spyret-IDE owns the editor, its upstream Pyret compiler pin, and deployment.
See [library setup](BROWSER_LIBRARY.md).

| Functionality | Owner |
| --- | --- |
| Value capture, relationalization, reconstruction, `_spytial` collection | Spyret |
| Generated Pyret rule types, YAML section composition | Spyret |
| Pyret-facing diagram functions and runtime suspension/Stop handling | Spyret |
| Evaluator/layout setup, opaque handles, source preview and views | Spyret browser entry |
| CPO renderer compatibility code | Spyret, isolated in `registerCpoOutput` |
| Layout semantics, parsing, solving, graph controls and diagnostics | Core |
| Editor, compiler packaging, output pane and deployment | Spyret-IDE |

## IDE with the standalone library

The import-based IDE starts with upstream Pyret and loads visualization when a
program imports Spyret. A Pyret program uses the same published wrapper that a
maintainer distributes for CPO. The wrapper bundles the typed Pyret rules and
imports the matching native JavaScript module from Drive. That module registers
its renderer with CPO and loads the pinned Core browser asset on demand.

## IDE with the earlier builtin

The [IDE revision that shipped the builtin](https://github.com/sidprasad/spyret-ide/blob/b34b914efc3ad6682abe289fadf7bc52ab1b31a6/README.md#spytial-diagrams)
provides `import spytial` through its own `src/web/js/trove/spytial.js`. The
compiler bundles that file into `cpo-main.jarr.js`. The IDE also copies
`spyret/global` from the locked npm package `spyret@0.1.1` to
`spytial-pyret-capture.js` for Pyret value conversion and loads Core 6.3.2 from
a CDN. The IDE's display code and YAML editor belong to that release of the IDE.

To move a program to the import-based IDE, replace `import spytial as SP` with
the maintainer's versioned Spyret import using the same alias. An explicit
`SP.diagram(value, yaml)` still accepts a YAML string. The standalone library
also supports `SP.diagram(value)` and typed rules. Edit explicit YAML in
the Pyret source.

The IDE uses its own pinned upstream Pyret submodule. The standalone package
and the IDE build can each be developed without checking out the other repo
or Spytial Core.
