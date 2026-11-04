*[English](Stores)*

El store es la única pieza del motor que sabe de dónde salen los datos. Si lo
cambias, cambia la fuente de datos sin tocar el motor.

## El contrato

`src/store/base.js` define `Store`. Cada lectura es **síncrona** y devuelve una
de dos cosas:

- el valor, si el store lo tiene;
- `undefined`, después de **apuntar lo que falta** en `store.fallos`.

El bucle de render (ver [[API de JavaScript|API-de-JavaScript]]) mira
`store.pendiente` al acabar cada ronda. Si falta algo, llama a
`await store.traerTodo()`, que trae de una vez todo lo apuntado, y vuelve a
pintar.

Lo que pide el motor:

| Método | Devuelve |
|---|---|
| `plantilla(nombre)` | las líneas de la plantilla, cada una con su `\n` |
| `entrada(indice, numero)` | un registro: `{ campo: valor }` |
| `numeroEntrada(indice)` | el número de la última entrada del índice |
| `indiceMeta(indice)` | la fila del índice en `normal.db` |
| `encontrar(indice, terminos)` | los números de las entradas que cumplen unos términos sobre subíndices |
| `contar(indice, opciones)` | recuentos por valor de un subíndice |
| `claves(indice, subindice, termino)` | el índice de palabras (`buscar`) |
| `ventana`, `agrupar`, `busqueda`, `subcategorias`, `ordenar`, `vecina` | las consultas derivadas que hay detrás de las instrucciones de listado |
| `glosario(nombre)` | un `Map` de palabra → enlace (lo usa `enlaces`) |
| `ficheroTexto(base, nombre)` | un fichero de texto para `fichero` |

Las consultas derivadas pasan por `consulta(clave, descriptor)`, que las guarda
por clave. Un store síncrono define `resolverAhora(descriptor)` y contesta en el
acto. Uno asíncrono no lo define, y el descriptor queda apuntado para la ronda
siguiente.

## Los stores de este repositorio

### `StoreFS` (Node): disco

`src/store/fs.js`. Lee la estructura de ficheros del motor original: una carpeta
por índice, un `.txt` por entrada, los `.db` de los subíndices y `normal.db` con
los datos de cada índice. Nunca le falta nada, así que un render es una sola
ronda.

```js
new StoreFS({
    dirDatos, dirPlantillas, dirLogs,
    indicesPermitidos: ['libros'],   // o 'todos'
    zonaHoraria: 'Europe/Madrid',
    filtrarCampos: (indice, rec) => rec,   // qué campos de un registro pueden llegar a una plantilla
    subindicesSql, consultasSql, registrosSql,   // opcional: SQLite, abajo
});
```

- **`filtrarCampos`** es donde cada instalación decide qué campos de un registro
  se pueden ver alguna vez; por ejemplo, nunca el correo ni la contraseña de un
  usuario. Pintar cualquier plantilla sobre cualquier índice es posible a
  propósito, así que es aquí donde se protegen los datos. El filtro de campos va
  en el store, no en las plantillas.
- **Las plantillas están confinadas** a `dirPlantillas`: un nombre de plantilla
  no puede salirse de esa carpeta.
- El store **guarda en caché** los subíndices y comprueba la fecha de
  modificación en cada lectura, así que se entera si otro proceso reescribe un
  fichero.

### `StoreHTTP` (navegador)

`src/store/http.js`. Pide a un servidor lo que le falta, en lotes (`base` es
`/api` por defecto, con 6 peticiones a la vez como mucho). La parte de servidor
de ese protocolo no viene en esta versión: en el proyecto original es parte del
servidor del sitio. `src/store/http-peticiones.js` documenta las peticiones que
hace.

### `StoreEspejo`: un espejo que se llena solo

`src/store/espejo.js`. Un `StoreFS` sobre una copia local de un árbol remoto. Lo
que le falta a un render se trae y se guarda, así que tras unas pocas rondas el
espejo tiene exactamente los ficheros que toca esa página. Lleva una lista de
rutas que se sabe que **no existen**, para no confundir nunca «todavía no está»
con «no existe».

## SQLite

Los subíndices, las consultas sobre ellos y los registros se pueden leer de una
base SQLite en vez de los `.db` y los `.txt`. Los ficheros de texto siguen
siendo el origen: la base es una copia que se construye a partir de ellos, y las
páginas salen iguales de las dos maneras.

### 1. Construir la base

```bash
npm run sqlite
# o, con otras carpetas:
node tools/construir-sqlite.mjs <carpeta de datos> <ruta de la base>
```

Por defecto lee `data/` y escribe `data/admin/sqlite/subindices.sqlite`. La
construye en un fichero temporal y lo renombra al final, así que un sitio en
marcha nunca ve una base a medias. Las reglas son las del motor original:

- cada `<indice>/<campo>.db` es un subíndice, con una fila por cada línea
  `entrada|valor`;
- el valor se parte por `~~` (campos con varios valores) y los valores falsos
  (`''` y `'0'`) no se guardan;
- cada `<indice>/<número>.txt` es un registro, byte a byte, con su fecha de
  modificación;
- `templates`, `claves`, `glosarios`, `textos`, `logs` y `admin`, en el primer
  nivel, no son índices y se saltan.

**Reconstrúyela cada vez que cambien los ficheros.** El motor no vigila los
ficheros. Con SQLite elegido, manda lo que hay en la base: un registro o un
subíndice editado no se ve hasta el siguiente `npm run sqlite`. Lo que no está en
la base (un registro añadido después de construirla, por ejemplo) se sigue
leyendo de su fichero, pero los subíndices no lo listarán hasta que la
reconstruyas.

### 2. Elegirla

En los programas de ejemplo, añade `--sqlite`:

```bash
node servidor.mjs --sqlite
node ejemplo.mjs --sqlite individual.html libros 12
```

En tu propio código, abre la base una vez por proceso y dásela a cada store:

```js
import { abrirSubindicesSql } from './src/store/subindices-sqlite.js';

const sql = abrirSubindicesSql('data/admin/sqlite/subindices.sqlite', {
    raiz: 'data',      // la carpeta de datos; por defecto, tres niveles por encima de la base
    estricto: false,   // true: lanzar ErrorDatosDegradados en vez de volver a los ficheros
    raicesFuera: [['/otro/sitio/foros', 'foros']],   // árboles fuera de la raíz, a los que se llega por enlace
});
new StoreFS({ ...opciones, subindicesSql: sql, consultasSql: sql, registrosSql: sql });
```

Las tres opciones son independientes: puedes sacar de SQLite solo los subíndices
(`subindicesSql`) y seguir leyendo los registros de los `.txt`, por ejemplo. Si
las quitas o les pasas `null`, se leen los ficheros.

### Cómo se comporta

Nunca escribe: la conexión va con `query_only`. No se abre en el modo de solo
lectura de SQLite porque la base usa WAL, y una conexión de solo lectura no
puede volver a crear el fichero `-shm` cuando se ha cerrado la última conexión.
Una ruta que no existe se rechaza, para no crear una base vacía. Si la base no
está o falla, el store vuelve a los ficheros, salvo con `estricto`, y lo
reintenta cada cierto tiempo. `sql.estado()` dice cómo está y `sql.cerrar()` la
cierra.

`test/construir-sqlite.test.js` comprueba que cada subíndice y cada registro
leídos de la base coinciden con su fichero, y que cada plantilla de ejemplo pinta
el mismo HTML de las dos maneras.

## Escribir un store

1. Hereda de `Store`.
2. En cada lectura, contesta desde tu caché o apunta lo que falta con
   `this.anotarFallo(clave, descriptor)` y devuelve `undefined`.
3. Implementa `traerTodo()`: trae todo lo apuntado, rellena las cachés y vacía
   `fallos`.

El motor hace el resto. Con un store que lo trae todo de una vez en cada ronda,
el número de viajes al servidor es igual a la profundidad de la página.
