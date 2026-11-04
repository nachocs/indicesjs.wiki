*[Español](Rutinas-de-especial)*

`<<especial:rutinas,variable,auxiliar;>>` passes a value through one or more
named routines, chained with `|`:

```
<<especial:BBCode|enlaces,comments;>>
```

In the original, `especial` called **any** Perl sub by name. Here it looks the
name up in a table that the **site** provides (`sitio.especial`, see
[[JavaScript API|JavaScript-API]]). A name not in the table is recorded as not
implemented and substitutes nothing. Without a `sitio`, no routine exists.

## The routines in `src/datos/especial.js`

`RUTINAS` exports the routines of the original's `rutinasdb.pl` and
`comun.pl`, which any page may use:

| Routine | What it does |
|---|---|
| `BBCode` | `[b]`, `[i]`, `[u]`, `[url]`, `[url=…]`, `[img]`, `[quote]`, `[code]`, `[color=…]`, `[size=…]`, lists, `[video]`/`[youtube]` (as a privacy-friendly YouTube `<iframe>`) and `[IMAGENn]` placeholders filled from the record. It runs in linear time even on hostile input. |
| `enlaces` | Turns e-mail addresses, URLs and `www.` into links, adds the record's `url*` fields, and links words from the `enlaces` glossary. |
| `previewclean` | Normalises line breaks to `<BR>` and applies the spoiler markup. |
| `minidreamys` | Replaces `-:name:-` codes with images from the `minidreamys` glossary. |
| `publicat` | Turns `@alias` and `#forum` mentions listed in the record's `publicados` field into links, using `sitio.enlaceForo(destino)`. Without `enlaceForo` it leaves the text alone. |
| `titular` | Capitalises a title: `EL MUNDO SIGUE GIRANDO` → `El Mundo Sigue Girando`. |
| `pies` | Adds a caption and `alt` to images in an article body from the record's `IMAGENn_PIE` fields. |
| `acentos` | Latin-1 accented letters to HTML entities. |
| `webi`, `Webify` | Escape for HTML (`webi` keeps existing HTML). |

## A routine's signature

```js
function rutina(texto, rec, opciones) { … }              // <<especial:rutina,variable;>>
function rutina(texto, auxiliar, rec, opciones) { … }    // with a third argument
```

- `texto`: the current value. In a chain, the previous routine's output.
- `rec`: the current record, or `%FORM` if there is none.
- `opciones`: what the engine passes down:

| Option | Meaning |
|---|---|
| `idioma` | `CONFIG.IDIOMA`, else `VAR.IDIOMA`, else `es` |
| `CONFIG` | the index's configuration |
| `entrada(indice, numero)`, `claves(indice, sub, termino)` | store reads |
| `enlaces`, `minidreamys` | the glossary, for the routines that use one |
| `enlaceForo` | from the `sitio` |

A routine must be synchronous. If it reads from the store and gets
`undefined`, it returns `undefined`, and the round is repeated once the data
has arrived.

## Packages loaded on demand

Routines that only some pages need can live in a separate module, loaded the
first time a template names one of them:

```js
especial: {
    rutinas: RUTINAS,
    paquetes: {
        tienda: { cargar: () => import('./tienda-especial.js'), rutinas: ['enlacestienda', 'conservacion'] },
    },
},
```

The module exports `RUTINAS` like the core one. Naming `enlacestienda` in a
template costs **one extra round**, the same as a missing record: the round
is discarded, the module is imported, and the next round finds the routine.
That way a browser does not download shop code to show a film's page.
