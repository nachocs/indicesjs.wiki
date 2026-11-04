*[Español](Inicio)*

**Build a website out of HTML and text files.** You write ordinary HTML and
put markers in it where the data goes: `<<titulo>>` for a field,
`<<secuenciar:item.html,libros,12;>>` for "the twelve latest books".
IndicesJS fills them from records kept as plain text files. You don't need
JavaScript, a database or a build step: if you can write HTML, you can build
the site.

It suits content sites with many records of a few kinds: catalogues,
magazines, reviews, directories, product pages, forums. Edit a text file and
the page changes on the next request. The same templates also render in the
browser, with identical HTML.

IndicesJS is a port of **Indices**, a Perl template engine from 1998 that
still runs a real site. The
[README](https://github.com/nachocs/indicesjs#readme) covers a complete
example, how it compares with static site generators and CMSs, when it is
*not* the right tool, and how to try it in two minutes. This wiki is the
reference for what the engine offers.

## Pages

- **[[Template language|Template-language]]**: how a template is written.
  Covers `<<…>>` markers, the `0:` line rule, scopes, nested `(…)` captures
  and inline templates.
- **[[Examples]]**: worked examples with their real output, from a product
  card to a front page, a feed and your own instruction.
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
| `ronda` | a render round (see [JavaScript API](JavaScript-API)) |
| `sitio` | a site: what the deployment provides (environment, routines) |
| `store` | the data source the engine reads from |
