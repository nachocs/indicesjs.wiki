*[English](Especial-routines)*

`<<especial:rutinas,variable,auxiliar;>>` pasa un valor por una o varias rutinas
con nombre, encadenadas con `|`:

```
<<especial:BBCode|enlaces,comments;>>
```

En el original, `especial` llamaba por su nombre a **cualquier** `sub` de Perl.
Aquí busca el nombre en una tabla que pone el **sitio** (`sitio.especial`, ver
[[API de JavaScript|API-de-JavaScript]]). Un nombre que no está en la tabla se
apunta como no implementado y no sustituye nada. Sin `sitio` no existe ninguna
rutina.

## Las rutinas de `src/datos/especial.js`

`RUTINAS` exporta las rutinas de `rutinasdb.pl` y `comun.pl` del original, que
puede usar cualquier página:

| Rutina | Qué hace |
|---|---|
| `BBCode` | `[b]`, `[i]`, `[u]`, `[url]`, `[url=…]`, `[img]`, `[quote]`, `[code]`, `[color=…]`, `[size=…]`, listas, `[video]`/`[youtube]` (como un `<iframe>` de YouTube sin cookies) y los huecos `[IMAGENn]`, que rellena con el registro. Va en tiempo lineal incluso con entradas malintencionadas. |
| `enlaces` | Convierte en enlaces los correos, las URLs y los `www.`, añade los campos `url*` del registro y enlaza las palabras del glosario `enlaces`. |
| `previewclean` | Normaliza los saltos de línea a `<BR>` y aplica el marcado de spoilers. |
| `minidreamys` | Cambia los códigos `-:nombre:-` por las imágenes del glosario `minidreamys`. |
| `publicat` | Convierte en enlaces las menciones `@alias` y `#foro` que aparecen en el campo `publicados` del registro, con `sitio.enlaceForo(destino)`. Sin `enlaceForo` deja el texto como está. |
| `titular` | Pone mayúsculas a un título: `EL MUNDO SIGUE GIRANDO` → `El Mundo Sigue Girando`. |
| `pies` | Añade pie de foto y `alt` a las imágenes del cuerpo de un artículo, a partir de los campos `IMAGENn_PIE` del registro. |
| `acentos` | Pasa las letras acentuadas de latin-1 a entidades HTML. |
| `webi`, `Webify` | Escapan para HTML (`webi` conserva el HTML que ya hay). |

## La firma de una rutina

```js
function rutina(texto, rec, opciones) { … }              // <<especial:rutina,variable;>>
function rutina(texto, auxiliar, rec, opciones) { … }    // con un tercer argumento
```

- `texto`: el valor actual. En una cadena, lo que devolvió la rutina anterior.
- `rec`: el registro actual o, si no hay, `%FORM`.
- `opciones`: lo que le pasa el motor:

| Opción | Qué es |
|---|---|
| `idioma` | `CONFIG.IDIOMA`; si no hay, `VAR.IDIOMA`; si no, `es` |
| `CONFIG` | la configuración del índice |
| `entrada(indice, numero)`, `claves(indice, sub, termino)` | lecturas del store |
| `enlaces`, `minidreamys` | el glosario, para las rutinas que usan uno |
| `enlaceForo` | sale del `sitio` |

Una rutina tiene que ser síncrona. Si lee del store y recibe `undefined`,
devuelve `undefined`, y la ronda se repite cuando haya llegado el dato.

## Paquetes que se cargan bajo demanda

Las rutinas que solo necesitan algunas páginas pueden ir en un módulo aparte,
que se carga la primera vez que una plantilla nombra una de ellas:

```js
especial: {
    rutinas: RUTINAS,
    paquetes: {
        tienda: { cargar: () => import('./tienda-especial.js'), rutinas: ['enlacestienda', 'conservacion'] },
    },
},
```

El módulo exporta `RUTINAS`, igual que el principal. Nombrar `enlacestienda` en
una plantilla cuesta **una ronda más**, lo mismo que un registro que falta: la
ronda se descarta, se importa el módulo y la siguiente ronda ya encuentra la
rutina. Así el navegador no se descarga el código de la tienda para ver la ficha
de una película.
