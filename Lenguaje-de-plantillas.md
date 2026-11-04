*[English](Template-language)*

Una plantilla es un fichero de texto, normalmente HTML, que se lee **línea a
línea**. Todo lo que va entre `<<` y `>>` es un marcador. El motor lo cambia
por el valor de una variable o por lo que devuelva una instrucción.

```
<h1><<subject>></h1>
<p>por <<autor>> · <<formato_fecha:FECHA,1;>></p>
<<secuenciar:fila.html,libros,10;>>
```

Las plantillas y los datos van en **ISO-8859-1** (latin-1). El motor trabaja
con los bytes como cadenas latin-1 y escribe latin-1. Si quieres servir UTF-8,
convierte a la salida.

## Variables

`<<nombre>>` busca el nombre en cada ámbito, por orden, y se queda con el
**primer valor verdadero**:

1. `%rec`: el registro que se está pintando (una fila de un listado, la ficha
   de una página)
2. `%AUX`: valores sueltos que dejan las instrucciones
3. `%VAR`: el registro de la propia página
4. `%CONFIG`: la fila del índice en `normal.db` (sus URLs, etiquetas y
   opciones)
5. `%FORM`: las cookies, después la query y encima lo que aporte la ruta
6. `%ENV`: lo que pone el sitio (ver [[API de JavaScript|API-de-JavaScript]],
   `sitio.entorno`)

**Verdadero quiere decir verdadero en Perl.** `""` y `"0"` son falsos. Un campo
que vale `"0"` cuenta como si no estuviera, y la búsqueda sigue en el ámbito
siguiente.

Algunas instrucciones (`secuenciar` con su `tipo` por defecto, por ejemplo)
pintan sus filas en **modo reducido**: solo miran `%rec` y `%ENV`.

## Instrucciones

`<<nombre:arg1,arg2,…;>>` ejecuta una instrucción. Los argumentos van separados
por comas. Cada argumento se resuelve primero como variable y, si no hay
ninguna con ese nombre, se usa el texto tal cual. Por eso funciona
`<<parsear:cabecera.html;>>`: no hay ninguna variable que se llame
`cabecera.html`.

Un marcador que no es ni una variable conocida ni una instrucción no pinta
nada. Una instrucción desconocida se apunta como no implementada y tampoco pinta
nada.

### Capturas anidadas: `(…)`

Dentro de un argumento, lo que va entre `(…)` se evalúa antes. Puede ser una
variable o una instrucción, y la instrucción se escribe **sin** el `;` final:

```
<<condicion:(urlabs:IMAGEN1_URL),IMAGEN1_URL,/por-defecto.png;>>
```

Si un bloque `(…)` no resuelve nada, los paréntesis desaparecen y queda el
texto pelado. Es así en el original.

### Plantillas en línea: `~%…%~`

Cuando el *nombre* de una plantilla contiene `~%…%~`, el nombre **es** la
plantilla. `~%` se convierte en `<<` y `%~` en `>>`, y el resultado se pinta
como una sola línea, sin leer ningún fichero:

```
<<condicion:(parsear:?opt=~%opt%~),opt;>>      →  ?opt=<<opt>>
```

## La regla `0:`

Una línea que empieza por `0:` es **condicional**. El prefijo se quita siempre,
y la línea solo se escribe si no lleva marcadores o si alguno de ellos ha dado
algo verdadero:

```
0:<p class="isbn">ISBN: <<isbn>></p>
```

Si el registro no tiene `isbn`, la línea entera desaparece.

Un `%` al final de un marcador, como en `<<algo%>>`, sustituye igual pero **no**
cuenta para la regla `0:`. Sirve para la decoración que no debe sostener una
línea por sí sola:

```
0:<span style="color:<<COLOR%>>"><<precio>></span>
```

## Límites

Cada render tiene sus topes:

- **profundidad:** 40 plantillas anidadas;
- **presupuesto de trabajo:** 2.000.000 de unidades por render, que se gastan en
  cada línea que se lee y en cada fila que recorren las instrucciones de
  listado (`secuenciar`, `priorizar`, `combinar`).

Si se pasa de cualquiera de los dos, lanza `ErrorPresupuesto` en vez de
quedarse colgado. Ver `src/core/limites.js`.
