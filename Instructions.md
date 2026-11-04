*[Español](Instrucciones)*

Every instruction the engine registers, grouped by what it does. Signatures
use the original argument names. An empty argument takes its default:
`<<secuenciar:fila.html,libros,,,3;>>` skips two of them.

Each instruction lives in `src/core/instrucciones/`. Most file headers cite
the Perl `sub` they port (`indices.pl:<line>`) and how often production
templates use it. A pure helper, when there is one, sits next to it in a
`*-pasos.js` file.

## Rendering other templates

| Instruction | What it does |
|---|---|
| `<<parsear:plantilla;>>` | Renders another template in the current context. The **whole** argument is the name: it is not split on commas. |
| `<<mostrar:plantilla,var=valor\|var=valor;>>` | Renders a template with a **new** `%rec` built from the pairs; the current record does not reach it. |
| `<<mostrando:plantilla,var=valor\|var=valor;>>` | Like `mostrar`, but **starting from** the current `%rec`; the pairs extend it. |
| `<<iterar:plantilla,campo,separador,columnas,formato,numero;>>` | Repeats a template over the values of a multi-valued field. |

## Listings

| Instruction | What it does |
|---|---|
| `<<secuenciar:plantilla,indice,numero,numeroEntrada,columnas,condicion,pagina,formato,tipo;>>` | Walks an index **backwards** from its last entry: "the latest N". Most front pages and sections are built with it. Unless `tipo` is `1`, rows render in reduced mode (only `%rec` and `%ENV`). |
| `<<priorizar:plantilla,indice,numero,dias,columnas,condicion,pagina;>>` | Like `secuenciar`, but filtered by the date stored in each record (`year`, `mes`, `dia`). Drops future entries and, with `dias`, anything older. |
| `<<combinar:plantilla,indices,variable,columnas,formato,numero,pagina,comienzo;>>` | Merges the latest entries of **several** indexes and orders them by `FECHA`. Two entries with the same exact `FECHA` overwrite each other (faithful to the original). |
| `<<seleccionar:plantilla,indice,subindices,columnas,formato,maximo,pagina,comienzo,sort,sortitems;>>` | Finds entries matching sub-index conditions and lists them, by default newest first. |
| `<<listar:plantilla,indice,subindice,entradas,columnas,formato,maximo,pagina,sort,tipo;>>` | Lists entries it is handed. If they are values rather than numbers, they are translated through the sub-index. |
| `<<ordenar:plantilla,indice,subindice,plantilla2,maximoitem,maximo,alfabetico,ascendente,columnas,formato,acumulado,indiceAcumulado,pagina,subindice2,alfabetico2,ascendente2,criterio,condicion;>>` | Groups entries by the value of a sub-index ("films by genre") and renders each group with a header (`plantilla2`) and a listing. It is the largest instruction in the engine; the data half lives in `src/datos/agrupar.js`. |
| `<<subsecuenciar:plantilla,indice,subindice,alfabetico,ascendente,columnas,condicion,numero,pagina,formato;>>` | Walks the **values** of a sub-index, not the entries ("every genre there is"), with `NUMERO_ENTRADA` set to the entries holding each value. Drop-downs are built with it. |
| `<<categorizar:plantilla,indice,subindice,categoria,columnas,formato,maximo,pagina,sort,condicion,nocondicional;>>` | Lists the categories under a given one. Categories are hierarchical values with `/` (`cine/dvd/accion`). |
| `<<paginando:indice,subindice,pagina,maximo,this,ajaxcall,ajaxdiv,ajaxstatus;>>` | The page-number strip: a window around the current page, with the first and last always shown. |

## One entry

| Instruction | What it does |
|---|---|
| `<<mensaje:plantilla,indice,entrada,orden,subindices,variacion;>>` | Renders **one** entry. `orden` shifts it: a plain offset (`+1`, `-1`), or, with `variacion`, a step within the entries matching `subindices`. That is how you get a "next" link that respects a filter. |
| `<<valor:indice,entrada,campo,campoAlternativo;>>` | Reads a single field of **another** entry, without rendering a template. |
| `<<ultima_entrada:indice;>>` | The index's entry counter. |
| `<<select:indice,subindices;>>` | The entries matching a sub-index query, without rendering them. |
| `<<cuenta_indice:indice,subindice,nombre,tipo,operando,operacion;>>` | Counts entries by sub-index value, optionally combined with an arithmetic operation. |

## Search

| Instruction | What it does |
|---|---|
| `<<buscar:plantilla,indice,subindices,columnas,tipo,formato,maximo,pagina;>>` | Full-text search against the inverted index (`claves/`). Modes come from `%FORM`: `query`, `bool` (and/or) and `type` (`phrase`, `keyword`). Matches are wrapped in `<STRONG>` without touching tags. |
| `<<busqueda:…same arguments…;>>` | The original's older search, which the original itself labels "use with care". It scans the sub-index key by key instead of using `claves/`. It differs from `buscar` in three non-cosmetic ways, listed in its source. |

## Links and URLs

| Instruction | What it does |
|---|---|
| `<<enlazar:plantilla,indice,numero,orden,tipo,cadena,plantilla2;>>` | Builds the URL of an entry or an index: `/web1/i/<indice>/e/<entrada>/p/<plantilla>?cadena&`. `orden` can be `siguiente` or `anterior`. Breadcrumb modes (`tipo` 1 and 2) are not ported. |
| `<<urlabs:variable,base;>>` | **Not in the original.** Makes a stored URL absolute and `https://`, with the host of `base` or of `%ENV{ROOT}`. A foreign host is left as it is. Without `base` or `ROOT`, a relative URL stays relative. |

## Text

| Instruction | What it does |
|---|---|
| `<<limpiar:variable,tipo,array_pos;>>` | A grab bag of text transformations; `tipo` picks one. ⚠️ With a third argument it takes the n-th element of a multi-valued field, **before** looking at `tipo`. See the table below. |
| `<<recortar:variable,numero,saltos,inicio;>>` | Strips HTML tags and cuts to N characters. |
| `<<formato_fecha:campo,numero,formato;>>` | Formats a Unix date. In an explicit `formato`, parentheses stand for `<` and `>` so they do not clash with argument splitting. |
| `<<especial:rutinas,variable,auxiliar;>>` | Passes a value through one or more text routines, chained with `\|` (`BBCode\|enlaces`). The routines come from the site: see [Especial routines](Especial-routines). |
| `<<anotado:indice,entrada,contenido;>>` | Splits a text into paragraphs and adds "annotate" and "read annotations" icons after each one. Annotations live in the record's `anotaciones` field. |
| `<<abecedario:variable,juego,minusculas;>>` | Writes a word as a strip of images, one per letter, from when titles were GIFs. |
| `<<madre:variable;>>` | The first segment of a hierarchical category: `cine/dvd/accion` → `cine`. |

### `limpiar` types

| `tipo` | Result |
|---|---|
| `2` | Text for an edit box: tags removed, entities kept. The most common one, at 63% of uses. |
| `21` | Same, escaped for JavaScript. |
| `22` | Same, with `"` turned into `'`. |
| `json` | Escaped for a JSON string (used in `ld+json`). |
| `3` | Only the **first** `/` becomes `.`. |
| `4` | URL-safe. |
| `5` | URL-safe, without whatever is in parentheses. |
| `7` | Cleaned, first whitespace removed. |
| `8` | For RSS/XML feeds: tags removed, entities resolved, non-latin-1 characters back to numeric entities. |
| `9` | Like `2`, entities resolved. |
| `10` | A slug: spaces to `_`, accents removed, upper case, only `[0-9A-Za-z_]`. |
| `11` | Each Word Capitalised, with underscores. |
| `12` | Multi-valued field joined with `<br>`. |
| `13`, `16` | A title from a name (`16` also drops a plural `s`). |
| `1`, `6`, `61` | Remove a root directory, remove a middle segment, take the n-th value. |
| `15` | Not ported: no production template uses it. |

## Logic and values

| Instruction | What it does |
|---|---|
| `<<condicion:VALOR,CONDICION,SI_NO;>>` | Outputs `VALOR` if `CONDICION` holds, otherwise `SI_NO`. Conditions compare variables with `=`, `!=`, `<`, `>` and so on. The evaluator is `condicional` in `condicion.js`. |
| `<<operacion:variable,OPvalor,condicion;>>` | Arithmetic on a variable (`+1`, `*2`…). The original used `eval()` here and was a remote-code-execution hole; this port copies the fixed version, which coerces to numbers. |
| `<<capturanula:variable;>>` | Like a plain lookup, but returns **empty** instead of the name when nothing is found. It is the way to ask "does this field exist?" inside an argument. |
| `<<capturalocal:variable,ARRAY;>>` | Looks a name up in one named scope (`VAR`, `FORM`…). If there is a current `%rec`, it looks only there. |
| `<<romper:variable,mensaje;>>` | Aborts the render with `mensaje` if the variable does not exist. It throws `ErrorPlantilla`; it does not return a value. |
| `<<fichero:base,nombre;>>` | Includes a text file verbatim. The original only checked that the name was short and had no spaces, which made it an arbitrary file reader. Here the store confines it. |
