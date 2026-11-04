*[Español](API-de-JavaScript)*

There is no package entry point yet: import the modules directly from
`src/`. Everything below runs unchanged in Node and in the browser, except the
disk and SQLite stores.

## Rendering

### `renderizar({ store, plantilla, rec, contexto, presupuesto, semilla })`

`src/render.js`. Renders a template until the store has nothing left to fetch,
and resolves to the final result:

```js
const { html, rondas, ctx } = await renderizar({ store, plantilla: 'listado.html', contexto });
```

| Option | Meaning |
|---|---|
| `store` | where data comes from (see [Stores](Stores)) |
| `plantilla` | the template name, relative to the store's template directory |
| `rec` | the starting `%rec` (default `{}`) |
| `contexto` | the scopes, usually from `contextoDePagina` |
| `presupuesto` | a work budget from `crearPresupuesto()`; one is created if omitted |
| `semilla` | seed for `sort=random`, the same in every round of a render |

`rondas` is how many rounds it took. Against a disk store that is almost
always 1. `ctx` is the last `Contexto`, useful for coverage reports
(`informeCobertura(ctx)` lists instructions seen but not implemented).

### How a round works

The engine is synchronous. When the store lacks something, it records what is
missing and returns `undefined`. The render goes on and produces an incomplete
page, and that round is discarded. Everything recorded is then fetched in
**one batch**, and the template renders again. The number of rounds is the
**depth** of the page's dependency graph, not its size.

Code can be missing too: an `especial` routine that lives in a lazily loaded
package costs one round, the same as a missing record.

A render that does not converge in 25 rounds (`RONDAS_MAXIMAS`) throws
`ErrorPresupuesto`.

### `renderizarProgresivo(options)`

The same options, as an async generator that **yields every round**:

```js
for await (const { html, ronda, completo } of renderizarProgresivo({ store, plantilla, contexto })) {
    salida.innerHTML = html;       // first round: the page skeleton; later rounds fill it in
}
```

Every round is a complete HTML document. What has not arrived yet is empty,
not broken. That is how the browser paints before all data is in.

## Context

### `contextoDePagina(opciones)`

`src/pagina.js`. Builds the scopes of a request the way the original CGI did:

| Option | Goes to |
|---|---|
| `meta` | `%CONFIG`: the index's row in `normal.db` (`store.indiceMeta(indice)`) |
| `entradaRec` | `%VAR`: the page's record (`store.entrada(indice, numero)`) |
| `cookies` | the `Cookie:` header or `document.cookie`; the `foros` cookie goes into `%FORM` |
| `params` | query pairs, into `%FORM` above the cookies |
| `extra` | what a pretty route contributes, into `%FORM` above the query |
| `indice`, `entrada`, `plantilla` | into `%FORM`, above everything else |
| `zonaHoraria` | `CONFIG.zonaHoraria` (default `Europe/Madrid`) |
| `sitio` | what the site provides (below) |

The order inside `%FORM` matters. The route always wins over the query, so a
template reading `$FORM{indice}` sees what the router approved.

### The `sitio` object

The engine knows nothing about any particular site. What the original kept in
its configuration comes in with each render:

```js
import { RUTINAS } from './src/datos/especial.js';

const sitio = {
    entorno: { ROOT: 'https://example.com' },            // %ENV
    especial: {
        rutinas: RUTINAS,                                // loaded up front
        paquetes: {                                      // loaded on first use
            tienda: { cargar: () => import('./mi-tienda.js'), rutinas: ['enlacestienda'] },
        },
    },
    enlaceForo: (destino) => `/forum/${destino}`,        // where @alias and #forum link to
};
const contexto = contextoDePagina({ sitio, meta, entradaRec, indice, plantilla });
```

Without a `sitio`, `%ENV` is empty, `especial` has no routines and `publicat`
does not link. See [[Especial routines|Especial-routines]].

### `Contexto`

`src/core/contexto.js`. The object instructions receive, holding the scopes
(`AUX`, `VAR`, `CONFIG`, `FORM`, `ENV`), the store, the budget, the cookies
(`COOKIES`, for code; templates see them through `%FORM`) and the `sitio`.
`resolver(nombre, rec)` is the variable lookup described in
[[Template language|Template-language]].

## Adding an instruction

`src/core/registro.js`:

```js
import { registrar } from './src/core/registro.js';
import { desglosar } from './src/core/desglosar.js';
import { captura } from './src/core/parse.js';

registrar('mayusculas', (ctx, entrada, rec) => {
    const [variable] = desglosar(entrada);         // split the arguments
    return String(captura(ctx, variable, rec) ?? '').toUpperCase();
});
```

An instruction is a **synchronous** function `(ctx, argumentos, rec)` that
returns the substitution. A falsy return counts as "not substituted" for the
`0:` rule. To read data, call the store (`ctx.store.entrada(…)`). If it
returns `undefined`, return `undefined` too: the round will be repeated once
the data is in. Never `await`.

## Routes

`src/core/rutas.js`:

| Export | What it does |
|---|---|
| `BASE` | `'/web1'` |
| `construirRuta({ indice, entrada, plantilla, extra })` | the canonical URL, `/web1/i/<indice>/e/<entrada>/p/<plantilla>?extra&`, as `enlazar` writes it |
| `analizarRuta(pathname)` | its inverse: `{ indice, entrada, plantilla, extra }` or `undefined` |
| `rutasInternas({ hostPropio, esRutaBonita })` | builds `esRutaInterna(href)` and `comoRutaLocal(href)` for a site: which links a single-page app can follow without reloading, and how to strip the site's own host |
| `slugProducto(texto)` | the slug of `limpiar` type 10 |

## Limits

`src/core/limites.js`: `PROFUNDIDAD_MAXIMA` (40 nested templates),
`PRESUPUESTO` (2,000,000 work units), `crearPresupuesto(unidades)`, and
`ErrorPresupuesto`, thrown when either is exceeded. `romper` throws
`ErrorPlantilla` (`src/core/instrucciones/texto.js`).

## Live regions

### `vigilar({ store, nodo, indice, plantilla, contexto, periodo, alCambiar })`

`src/vivo.js`. Re-renders one DOM node with one template when an index
gets a new entry, such as a forum thread receiving messages. Every `periodo`
ms (20 s by default) it asks only for the index's **counter**, a tiny request,
and re-renders only when the counter changes. It pauses while the tab is
hidden. `alCambiar(ahora, antes)` is called after each re-render. It returns
`{ parar(), ahora() }`: stop watching, or check right away.
