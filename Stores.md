The store is the only part of the engine that knows where data comes from.
Swapping it changes the data source without touching the engine.

## The contract

`src/store/base.js` defines `Store`. Every read is **synchronous** and returns
one of two things:

- the value, if the store has it;
- `undefined`, after **recording what is missing** in `store.fallos`.

The render loop (see [[JavaScript API|JavaScript-API]]) checks
`store.pendiente` after each round. If something is missing, it calls
`await store.traerTodo()`, which fetches everything recorded at once, and
renders again.

What the engine asks for:

| Method | Returns |
|---|---|
| `plantilla(nombre)` | the template's lines, each with its `\n` |
| `entrada(indice, numero)` | a record: `{ campo: valor }` |
| `numeroEntrada(indice)` | the index's last entry number |
| `indiceMeta(indice)` | the index's row in `normal.db` |
| `encontrar(indice, terminos)` | entry numbers matching sub-index terms |
| `contar(indice, opciones)` | counts by sub-index value |
| `claves(indice, subindice, termino)` | the inverted index (`buscar`) |
| `ventana`, `agrupar`, `busqueda`, `subcategorias`, `ordenar`, `vecina` | the derived queries behind the listing instructions |
| `glosario(nombre)` | a `Map` of word → link (used by `enlaces`) |
| `ficheroTexto(base, nombre)` | a text file for `fichero` |

Derived queries go through `consulta(clave, descriptor)`, which caches by key.
A synchronous store defines `resolverAhora(descriptor)` and answers on the
spot. An asynchronous one leaves it undefined, and the descriptor is recorded
for the next round.

## The stores in this repository

### `StoreFS` (Node): disk

`src/store/fs.js`. Reads the original engine's file layout: one directory per
index, one `.txt` per entry, `.db` files for sub-indexes, `normal.db` for index
metadata. It never misses, so a render takes one round.

```js
new StoreFS({
    dirDatos, dirPlantillas, dirLogs,
    indicesPermitidos: ['libros'],   // or 'todos'
    zonaHoraria: 'Europe/Madrid',
    filtrarCampos: (indice, rec) => rec,   // which fields of a record may reach a template
    subindicesSql, consultasSql, registrosSql,   // optional: SQLite, below
});
```

- **`filtrarCampos`** is where a deployment decides which fields of a record
  are ever visible, for example never a user's e-mail or password. Rendering
  any template over any index is possible by design, so this is the place to
  protect data. Field filtering belongs in the store and not in the templates.
- **Templates are confined** to `dirPlantillas`: a template name cannot climb
  out of it.
- The store **caches** sub-indexes and checks their modification time on every
  read, so a file rewritten by another process is picked up.

### `StoreHTTP` (browser)

`src/store/http.js`. Asks a server for what is missing, in batches (`base`
defaults to `/api`, at most 6 requests at a time). The server side of that
protocol is not in this release: in the original project it is part of the
site's server. `src/store/http-peticiones.js` documents the requests it makes.

### `StoreEspejo`: a mirror that fills itself

`src/store/espejo.js`. A `StoreFS` over a local copy of a remote tree. What a
render misses is fetched and saved, so after a few rounds the mirror holds
exactly the files that page touches. It keeps a list of paths confirmed
**absent**, so "not there yet" is never mistaken for "does not exist".

## SQLite

Sub-indexes, the queries over them and entry records can be read from a
SQLite database instead of `.db` and `.txt` files:

```js
import { abrirSubindicesSql } from './src/store/subindices-sqlite.js';

const sql = abrirSubindicesSql('/datos/admin/sqlite/subindices.sqlite', {
    raicesFuera: [['/otro/sitio/foros', 'foros']],   // trees outside the root, reached by symlink
    estricto: false,   // true: throw ErrorDatosDegradados instead of falling back to the files
});
new StoreFS({ ...opciones, subindicesSql: sql, consultasSql: sql, registrosSql: sql });
```

It never writes: the connection runs with `query_only`. It is not opened in
SQLite's read-only mode, because the database uses WAL, and a read-only
connection cannot recreate the `-shm` file once the last connection has
closed. A path that does not exist is refused, so that no empty database gets
created. If the database is missing or fails, the store falls back to the
files, unless `estricto` is set, and retries periodically.
`sql.estado()` reports its health. The expected schema (`subindice`, `valor`,
`registro`) is created in the tests: see `test/ayudas/consultas-datos.js`.

This repository reads such a database but does not build one.

## Writing a store

1. Extend `Store`.
2. For each read, answer from your cache, or record the miss with
   `this.anotarFallo(clave, descriptor)` and return `undefined`.
3. Implement `traerTodo()` to fetch every recorded miss, fill the caches and
   clear `fallos`.

The engine handles the rest. A store that fetches everything in one go per
round makes the number of round trips equal the depth of the page.
