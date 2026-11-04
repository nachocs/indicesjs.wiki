*[English](Instructions)*

Todas las instrucciones que registra el motor, agrupadas por lo que hacen. Las
firmas usan los nombres de argumento del original. Un argumento vacío toma su
valor por defecto: `<<secuenciar:fila.html,libros,,,3;>>` se salta dos.

Cada instrucción vive en `src/core/instrucciones/`. Casi todas las cabeceras de
fichero citan el `sub` de Perl que portan (`indices.pl:<línea>`) y cuántas veces
lo usan las plantillas de producción. Si la instrucción tiene una parte pura,
está al lado, en un fichero `*-pasos.js`.

## Pintar otras plantillas

| Instrucción | Qué hace |
|---|---|
| `<<parsear:plantilla;>>` | Pinta otra plantilla en el contexto actual. El argumento **entero** es el nombre: no se parte por comas. |
| `<<mostrar:plantilla,var=valor\|var=valor;>>` | Pinta una plantilla con un `%rec` **nuevo**, hecho con los pares; el registro actual no llega a ella. |
| `<<mostrando:plantilla,var=valor\|var=valor;>>` | Como `mostrar`, pero **partiendo** del `%rec` actual; los pares lo amplían. |
| `<<iterar:plantilla,campo,separador,columnas,formato,numero;>>` | Repite una plantilla por cada valor de un campo con varios valores. |

## Listados

| Instrucción | Qué hace |
|---|---|
| `<<secuenciar:plantilla,indice,numero,numeroEntrada,columnas,condicion,pagina,formato,tipo;>>` | Recorre un índice **hacia atrás** desde su última entrada: «las N últimas». Con ella se montan casi todas las portadas y secciones. Salvo que `tipo` sea `1`, las filas se pintan en modo reducido (solo `%rec` y `%ENV`). |
| `<<priorizar:plantilla,indice,numero,dias,columnas,condicion,pagina;>>` | Como `secuenciar`, pero filtrando por la fecha que guarda cada registro (`year`, `mes`, `dia`). Descarta lo fechado en el futuro y, con `dias`, lo más antiguo. |
| `<<combinar:plantilla,indices,variable,columnas,formato,numero,pagina,comienzo;>>` | Mezcla las últimas entradas de **varios** índices y las ordena por `FECHA`. Dos entradas con la misma `FECHA` exacta se pisan (como en el original). |
| `<<seleccionar:plantilla,indice,subindices,columnas,formato,maximo,pagina,comienzo,sort,sortitems;>>` | Busca las entradas que cumplen unas condiciones sobre subíndices y las lista, por defecto de la más nueva a la más vieja. |
| `<<listar:plantilla,indice,subindice,entradas,columnas,formato,maximo,pagina,sort,tipo;>>` | Lista las entradas que se le dan. Si en vez de números son valores, los traduce con el subíndice. |
| `<<ordenar:plantilla,indice,subindice,plantilla2,maximoitem,maximo,alfabetico,ascendente,columnas,formato,acumulado,indiceAcumulado,pagina,subindice2,alfabetico2,ascendente2,criterio,condicion;>>` | Agrupa las entradas por el valor de un subíndice («las películas por género») y pinta cada grupo con una cabecera (`plantilla2`) y un listado. Es la instrucción más grande del motor; la mitad que trabaja con datos está en `src/datos/agrupar.js`. |
| `<<subsecuenciar:plantilla,indice,subindice,alfabetico,ascendente,columnas,condicion,numero,pagina,formato;>>` | Recorre los **valores** de un subíndice, no las entradas («todos los géneros que hay»), con `NUMERO_ENTRADA` puesto a las entradas que tienen cada valor. Con ella se hacen los desplegables. |
| `<<categorizar:plantilla,indice,subindice,categoria,columnas,formato,maximo,pagina,sort,condicion,nocondicional;>>` | Lista las categorías que cuelgan de una dada. Las categorías son valores jerárquicos con `/` (`cine/dvd/accion`). |
| `<<paginando:indice,subindice,pagina,maximo,this,ajaxcall,ajaxdiv,ajaxstatus;>>` | La tira de números de página: una ventana alrededor de la página actual, con la primera y la última siempre a la vista. |

## Una entrada

| Instrucción | Qué hace |
|---|---|
| `<<mensaje:plantilla,indice,entrada,orden,subindices,variacion;>>` | Pinta **una** entrada. `orden` la desplaza: una suma al número (`+1`, `-1`) o, con `variacion`, un paso dentro de las entradas que cumplen `subindices`. Así sale un «siguiente» que respeta el filtro. |
| `<<valor:indice,entrada,campo,campoAlternativo;>>` | Lee un campo suelto de **otra** entrada, sin pintar ninguna plantilla. |
| `<<ultima_entrada:indice;>>` | El contador de entradas del índice. |
| `<<select:indice,subindices;>>` | Las entradas que cumplen una consulta sobre subíndices, sin pintarlas. |
| `<<cuenta_indice:indice,subindice,nombre,tipo,operando,operacion;>>` | Cuenta entradas por valor de un subíndice, y opcionalmente opera con el resultado. |

## Búsqueda

| Instrucción | Qué hace |
|---|---|
| `<<buscar:plantilla,indice,subindices,columnas,tipo,formato,maximo,pagina;>>` | Búsqueda de texto contra el índice de palabras (`claves/`). Los modos salen de `%FORM`: `query`, `bool` (y/o) y `type` (`phrase`, `keyword`). Lo encontrado se envuelve en `<STRONG>` sin tocar las etiquetas. |
| `<<busqueda:…los mismos argumentos…;>>` | La búsqueda antigua del original, que el propio original presenta como «usar con cuidado». Recorre el subíndice clave a clave en vez de usar `claves/`. Se diferencia de `buscar` en tres cosas que no son de estilo, que explica su código. |

## Enlaces y URLs

| Instrucción | Qué hace |
|---|---|
| `<<enlazar:plantilla,indice,numero,orden,tipo,cadena,plantilla2;>>` | Escribe la URL de una entrada o de un índice: `/web1/i/<indice>/e/<entrada>/p/<plantilla>?cadena&`. `orden` puede ser `siguiente` o `anterior`. Los modos de migas de pan (`tipo` 1 y 2) no están portados. |
| `<<urlabs:variable,base;>>` | **No está en el original.** Convierte una URL guardada en absoluta y con `https://`, con el host de `base` o el de `%ENV{ROOT}`. Un host ajeno se deja como está. Sin `base` ni `ROOT`, una URL relativa sigue siendo relativa. |

## Texto

| Instrucción | Qué hace |
|---|---|
| `<<limpiar:variable,tipo,array_pos;>>` | Un cajón de sastre de transformaciones de texto; `tipo` elige cuál. ⚠️ Con un tercer argumento coge el elemento n-ésimo de un campo con varios valores, **antes** de mirar `tipo`. Ver la tabla de abajo. |
| `<<recortar:variable,numero,saltos,inicio;>>` | Quita las etiquetas HTML y corta a N caracteres. |
| `<<formato_fecha:campo,numero,formato;>>` | Da formato a una fecha Unix. En un `formato` explícito, los paréntesis hacen de `<` y `>` para no chocar con el reparto de argumentos. |
| `<<especial:rutinas,variable,auxiliar;>>` | Pasa un valor por una o varias rutinas de texto, encadenadas con `\|` (`BBCode\|enlaces`). Las rutinas las pone el sitio: ver [Rutinas de especial](Rutinas-de-especial). |
| `<<anotado:indice,entrada,contenido;>>` | Parte un texto en párrafos y añade tras cada uno los iconos de «añadir anotación» y «leer anotaciones». Las anotaciones viven en el campo `anotaciones` del registro. |
| `<<abecedario:variable,juego,minusculas;>>` | Escribe una palabra como una tira de imágenes, una por letra. Es de cuando los títulos se hacían con GIFs. |
| `<<madre:variable;>>` | El primer tramo de una categoría jerárquica: `cine/dvd/accion` → `cine`. |

### Los tipos de `limpiar`

| `tipo` | Resultado |
|---|---|
| `2` | Texto para una caja de edición: sin etiquetas y con las entidades intactas. El más usado: el 63 % de los usos. |
| `21` | Lo mismo, escapado para JavaScript. |
| `22` | Lo mismo, con `"` convertidas en `'`. |
| `json` | Escapado para una cadena JSON (lo usa `ld+json`). |
| `3` | Solo la **primera** `/` se convierte en `.`. |
| `4` | Apto para una URL. |
| `5` | Apto para una URL, sin lo que vaya entre paréntesis. |
| `7` | Limpio, sin el primer espacio. |
| `8` | Para los feeds RSS/XML: sin etiquetas, con las entidades resueltas y lo que no cabe en latin-1 devuelto a entidad numérica. |
| `9` | Como `2`, con las entidades resueltas. |
| `10` | Un slug: espacios a `_`, sin acentos, en mayúsculas y solo `[0-9A-Za-z_]`. |
| `11` | Cada Palabra Con Mayúscula, con guiones bajos. |
| `12` | Un campo con varios valores unido con `<br>`. |
| `13`, `16` | Un título a partir de un nombre (`16` quita además la `s` del plural). |
| `1`, `6`, `61` | Quitar un directorio raíz, quitar un tramo intermedio, coger el valor n-ésimo. |
| `15` | Sin portar: ninguna plantilla de producción lo usa. |

## Lógica y valores

| Instrucción | Qué hace |
|---|---|
| `<<condicion:VALOR,CONDICION,SI_NO;>>` | Devuelve `VALOR` si se cumple `CONDICION`, y si no `SI_NO`. Las condiciones comparan variables con `=`, `!=`, `<`, `>`, etc. Quien las evalúa es `condicional`, en `condicion.js`. |
| `<<operacion:variable,OPvalor,condicion;>>` | Aritmética sobre una variable (`+1`, `*2`…). El original usaba aquí `eval()` y era un agujero de ejecución remota de código; este port copia la versión arreglada, que convierte a número. |
| `<<capturanula:variable;>>` | Como una búsqueda normal, pero devuelve **vacío** en vez del nombre cuando no encuentra nada. Es la manera de preguntar «¿existe este campo?» dentro de un argumento. |
| `<<capturalocal:variable,ARRAY;>>` | Busca un nombre en un solo ámbito (`VAR`, `FORM`…). Si hay un `%rec` actual, mira solo ahí. |
| `<<romper:variable,mensaje;>>` | Corta el render con `mensaje` si la variable no existe. Lanza `ErrorPlantilla`; no devuelve ningún valor. |
| `<<fichero:base,nombre;>>` | Incluye un fichero de texto tal cual. El original solo comprobaba que el nombre fuera corto y sin espacios, así que era un lector de ficheros arbitrario. Aquí lo confina el store. |
