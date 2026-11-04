IndicesJS is a port of **Indices**, a Perl template engine from 1998, to
JavaScript. The same engine renders in Node against files on disk and in the
browser against an HTTP store. Both produce the same HTML.

This wiki documents what the engine offers. For installation and the design
rationale, see the [README](https://github.com/nachocs/indicesjs#readme).

## Pages

- **[[Template language|Template-language]]**: how a template is written.
  Covers `<<…>>` markers, the `0:` line rule, scopes, nested `(…)` captures
  and inline templates.
- **[[Instructions]]**: every instruction the engine understands, with its
  arguments.
- **[[Especial routines|Especial-routines]]**: the text routines behind
  `<<especial:…>>` and how a site provides its own.
- **[[JavaScript API|JavaScript-API]]**: `renderizar`, `contextoDePagina`,
  `Contexto`, routes, budgets and live regions.
- **[[Stores]]**: where data comes from, the contract a store fulfils, and how
  to write one.

## Vocabulary

The code and its comments are in Spanish, like the original engine. These
words come up everywhere:

| Spanish | Meaning |
|---|---|
| `índice` | an index: a collection of records, stored as a directory (`peliculas`, `foros/cine`) |
| `entrada` | an entry: one record in an index, identified by a number |
| `subíndice` | a sub-index: a field indexed for lookups (`peliculas/genero.db`), value → entries |
| `plantilla` | a template |
| `instrucción` | an instruction: what goes inside `<<…>>` |
| `ronda` | a render round (see [[JavaScript API|JavaScript-API]]) |
| `sitio` | a site: what the deployment provides (environment, routines) |
| `store` | the data source the engine reads from |
