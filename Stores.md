*[Español](Stores-y-datos)*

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
SQLite database instead of the `.db` and `.txt` files. The text files stay
the source of truth: the database is a copy built from them, and the pages
come out the same either way.

### 1. Build the database

```bash
npm run sqlite
# or, for other folders:
node tools/construir-sqlite.mjs <data folder> <database path>
```

By default it reads `data/` and writes `data/admin/sqlite/subindices.sqlite`.
It builds into a temporary file and renames it at the end, so a running site
never sees a half-built database. The rules follow the original engine:

- every `<index>/<field>.db` becomes a sub-index, one row per `entry|value`
  line;
- a value is split on `~~` (multi-valued fields), and false values (`''` and
  `'0'`) are not stored;
- every `<index>/<number>.txt` becomes a record, byte for byte, with its
  modification time;
- `templates`, `claves`, `glosarios`, `textos`, `logs` and `admin` at the top
  level are not indexes and are skipped.

**Rebuild it whenever the files change.** The engine does not watch the
files. With SQLite selected, what is in the database wins: an edited record
or sub-index shows up only after the next `npm run sqlite`. What is not in
the database (a record added since the last build, say) is still read from
its file, but the sub-indexes will not list it until you rebuild.

### 2. Select it

In the example programs, add `--sqlite`:

```bash
node servidor.mjs --sqlite
node ejemplo.mjs --sqlite individual.html libros 12
```

In your own code, open the database once per process and give it to every
store:

```js
import { abrirSubindicesSql } from './src/store/subindices-sqlite.js';

const sql = abrirSubindicesSql('data/admin/sqlite/subindices.sqlite', {
    raiz: 'data',      // the data folder; by default, three levels above the database
    estricto: false,   // true: throw ErrorDatosDegradados instead of falling back to the files
    raicesFuera: [['/otro/sitio/foros', 'foros']],   // trees outside the root, reached by symlink
});
new StoreFS({ ...opciones, subindicesSql: sql, consultasSql: sql, registrosSql: sql });
```

The three options are independent: you can take only the sub-indexes from
SQLite (`subindicesSql`) and keep reading records from the `.txt` files, for
example. Leave them out, or pass `null`, to read the files.

### How it behaves

It never writes: the connection runs with `query_only`. It is not opened in
SQLite's read-only mode, because the database uses WAL, and a read-only
connection cannot recreate the `-shm` file once the last connection has
closed. A path that does not exist is refused, so that no empty database gets
created. If the database is missing or fails, the store falls back to the
files, unless `estricto` is set, and retries periodically.
`sql.estado()` reports its health, and `sql.cerrar()` closes it.

`test/construir-sqlite.test.js` checks that every sub-index and record read
from the database matches its file, and that every example template renders
the same HTML both ways.

## Writing a store

1. Extend `Store`.
2. For each read, answer from your cache, or record the miss with
   `this.anotarFallo(clave, descriptor)` and return `undefined`.
3. Implement `traerTodo()` to fetch every recorded miss, fill the caches and
   clear `fallos`.

The engine handles the rest. A store that fetches everything in one go per
round makes the number of round trips equal the depth of the page.
