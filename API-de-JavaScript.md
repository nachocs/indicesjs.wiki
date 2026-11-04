*[English](JavaScript-API)*

Todavía no hay un punto de entrada de paquete: se importan los módulos
directamente de `src/`. Todo lo de esta página funciona igual en Node y en el
navegador, salvo los stores de disco y de SQLite.

## Pintar

### `renderizar({ store, plantilla, rec, contexto, presupuesto, semilla })`

`src/render.js`. Pinta una plantilla hasta que al store no le falta nada por
traer, y devuelve el resultado final:

```js
const { html, rondas, ctx } = await renderizar({ store, plantilla: 'listado.html', contexto });
```

| Opción | Qué es |
|---|---|
| `store` | de dónde salen los datos (ver [Stores y datos](Stores-y-datos)) |
| `plantilla` | el nombre de la plantilla, relativo a la carpeta de plantillas del store |
| `rec` | el `%rec` de partida (por defecto `{}`) |
| `contexto` | los ámbitos; normalmente, lo que devuelve `contextoDePagina` |
| `presupuesto` | un presupuesto de trabajo de `crearPresupuesto()`; si no se pasa, se crea uno |
| `semilla` | la semilla de `sort=random`, la misma en todas las rondas de un render |

`rondas` dice cuántas rondas hicieron falta: con un store de disco, casi siempre
una. `ctx` es el último `Contexto` y sirve para los informes de cobertura
(`informeCobertura(ctx)` lista las instrucciones vistas que no están
implementadas).

### Cómo funciona una ronda

El motor es síncrono. Cuando al store le falta algo, lo apunta y devuelve
`undefined`. El render sigue, sale una página incompleta y esa ronda se
descarta. Después se trae de **una sola vez** todo lo apuntado y se vuelve a
pintar la plantilla. El número de rondas es la **profundidad** del grafo de
dependencias de la página, no su tamaño.

También puede faltar código: una rutina de `especial` que vive en un paquete que
se carga bajo demanda cuesta una ronda, igual que un registro que falta.

Si un render no termina en 25 rondas (`RONDAS_MAXIMAS`), lanza
`ErrorPresupuesto`.

### `renderizarProgresivo(opciones)`

Las mismas opciones, como un generador asíncrono que **entrega cada ronda**:

```js
for await (const { html, ronda, completo } of renderizarProgresivo({ store, plantilla, contexto })) {
    salida.innerHTML = html;       // la primera ronda es el esqueleto; las siguientes lo rellenan
}
```

Cada ronda es un documento HTML completo. Lo que todavía no ha llegado sale
vacío, no roto. Así pinta el navegador antes de tener todos los datos.

## El contexto

### `contextoDePagina(opciones)`

`src/pagina.js`. Monta los ámbitos de una petición como lo hacía el CGI
original:

| Opción | Va a parar a |
|---|---|
| `meta` | `%CONFIG`: la fila del índice en `normal.db` (`store.indiceMeta(indice)`) |
| `entradaRec` | `%VAR`: el registro de la página (`store.entrada(indice, numero)`) |
| `cookies` | la cabecera `Cookie:` o `document.cookie`; la cookie `foros` entra en `%FORM` |
| `params` | los pares de la query, a `%FORM`, por encima de las cookies |
| `extra` | lo que aporte una ruta bonita, a `%FORM`, por encima de la query |
| `indice`, `entrada`, `plantilla` | a `%FORM`, por encima de todo lo demás |
| `zonaHoraria` | `CONFIG.zonaHoraria` (por defecto `Europe/Madrid`) |
| `sitio` | lo que pone el sitio (abajo) |

El orden dentro de `%FORM` importa. La ruta siempre gana a la query, así que una
plantilla que lee `$FORM{indice}` ve lo que aprobó el enrutador.

### El objeto `sitio`

El motor no sabe nada de ningún sitio en concreto. Lo que el original guardaba
en su configuración llega con cada render:

```js
import { RUTINAS } from './src/datos/especial.js';

const sitio = {
    entorno: { ROOT: 'https://ejemplo.com' },            // %ENV
    especial: {
        rutinas: RUTINAS,                                // cargadas desde el principio
        paquetes: {                                      // cargadas la primera vez que se usan
            tienda: { cargar: () => import('./mi-tienda.js'), rutinas: ['enlacestienda'] },
        },
    },
    enlaceForo: (destino) => `/foro/${destino}`,         // a dónde enlazan @alias y #foro
};
const contexto = contextoDePagina({ sitio, meta, entradaRec, indice, plantilla });
```

Sin `sitio`, `%ENV` va vacío, `especial` no tiene rutinas y `publicat` no
enlaza. Ver [[Rutinas de especial|Rutinas-de-especial]].

### `Contexto`

`src/core/contexto.js`. El objeto que reciben las instrucciones. Lleva los
ámbitos (`AUX`, `VAR`, `CONFIG`, `FORM`, `ENV`), el store, el presupuesto, las
cookies (`COOKIES`, para el código; las plantillas las ven por `%FORM`) y el
`sitio`. `resolver(nombre, rec)` es la búsqueda de variables que se explica en
[[Lenguaje de plantillas|Lenguaje-de-plantillas]].

## Añadir una instrucción

`src/core/registro.js`:

```js
import { registrar } from './src/core/registro.js';
import { desglosar } from './src/core/desglosar.js';
import { captura } from './src/core/parse.js';

registrar('mayusculas', (ctx, entrada, rec) => {
    const [variable] = desglosar(entrada);         // reparte los argumentos
    return String(captura(ctx, variable, rec) ?? '').toUpperCase();
});
```

Una instrucción es una función **síncrona** `(ctx, argumentos, rec)` que
devuelve lo que se sustituye. Si devuelve algo falso, cuenta como «no
sustituido» para la regla `0:`. Para leer datos, se pregunta al store
(`ctx.store.entrada(…)`); si devuelve `undefined`, la instrucción devuelve
`undefined` también, y la ronda se repite cuando estén los datos. Nunca `await`.

## Rutas

`src/core/rutas.js`:

| Exporta | Qué hace |
|---|---|
| `BASE` | `'/web1'` |
| `construirRuta({ indice, entrada, plantilla, extra })` | la URL canónica, `/web1/i/<indice>/e/<entrada>/p/<plantilla>?extra&`, tal como la escribe `enlazar` |
| `analizarRuta(pathname)` | la inversa: `{ indice, entrada, plantilla, extra }` o `undefined` |
| `rutasInternas({ hostPropio, esRutaBonita })` | fabrica `esRutaInterna(href)` y `comoRutaLocal(href)` para un sitio: qué enlaces puede seguir una SPA sin recargar y cómo quitar el host propio |
| `slugProducto(texto)` | el slug de `limpiar` tipo 10 |

## Límites

`src/core/limites.js`: `PROFUNDIDAD_MAXIMA` (40 plantillas anidadas),
`PRESUPUESTO` (2.000.000 de unidades de trabajo), `crearPresupuesto(unidades)` y
`ErrorPresupuesto`, que se lanza cuando se pasa de cualquiera de los dos.
`romper` lanza `ErrorPlantilla` (`src/core/instrucciones/texto.js`).

## Regiones vivas

### `vigilar({ store, nodo, indice, plantilla, contexto, periodo, alCambiar })`

`src/vivo.js`. Vuelve a pintar un nodo del DOM con una plantilla cuando un
índice recibe una entrada nueva, por ejemplo un hilo de foro al que llegan
mensajes. Cada `periodo` ms (20 s por defecto) pide solo el **contador** del
índice, una petición minúscula, y vuelve a pintar solo cuando el contador
cambia. Se para mientras la pestaña está oculta. Llama a `alCambiar(ahora,
antes)` después de cada repintado. Devuelve `{ parar(), ahora() }`: dejar de
vigilar o comprobar en el momento.
