*[Español](Lenguaje-de-plantillas)*

A template is a text file, usually HTML, read **line by line**. Anything
between `<<` and `>>` is a marker. The engine replaces it with a variable's
value or with the output of an instruction.

```
<h1><<subject>></h1>
<p>by <<autor>> · <<formato_fecha:FECHA,1;>></p>
<<secuenciar:fila.html,libros,10;>>
```

Templates and data are **ISO-8859-1** (latin-1). The engine works on bytes as
latin-1 strings and outputs latin-1. To serve UTF-8, convert at the edge.

## Variables

`<<name>>` looks the name up in each scope in order and takes the **first
truthy value**:

1. `%rec`: the record being rendered (a row in a listing, the entry of a page)
2. `%AUX`: scratch values instructions leave behind
3. `%VAR`: the page's own record
4. `%CONFIG`: the index's row in `normal.db` (its URLs, labels, options)
5. `%FORM`: cookies, then the query string, then what the route contributes
6. `%ENV`: what the site sets (see [[JavaScript API|JavaScript-API]], `sitio.entorno`)

**Truthy means Perl-truthy.** `""` and `"0"` are false. A field holding `"0"`
counts as missing and the lookup moves on to the next scope.

Some instructions (`secuenciar` with its default `tipo`, for example) render
their rows in **reduced mode**: only `%rec` and `%ENV` are searched.

## Instructions

`<<name:arg1,arg2,…;>>` runs an instruction. Arguments are separated by
commas. Each argument is first resolved as a variable. If no variable has that
name, the text itself is used. That is why `<<parsear:cabecera.html;>>` works:
no variable is called `cabecera.html`.

A marker that is neither a known variable nor an instruction produces nothing.
An unknown instruction is recorded as not implemented and also produces
nothing.

### Nested captures: `(…)`

Inside an argument, `(…)` is evaluated first. It can hold a variable or an
instruction, the latter written **without** the final `;`:

```
<<condicion:(urlabs:IMAGEN1_URL),IMAGEN1_URL,/default.png;>>
```

If a `(…)` block resolves to nothing, the parentheses disappear and the bare
text remains. This is faithful to the original.

### Inline templates: `~%…%~`

When a template *name* contains `~%…%~`, the name **is** the template.
`~%` becomes `<<` and `%~` becomes `>>`, and the result is rendered as a
single line, without reading any file:

```
<<condicion:(parsear:?opt=~%opt%~),opt;>>      →  ?opt=<<opt>>
```

## The `0:` line rule

A line starting with `0:` is **conditional**. The prefix is always removed,
and the line is printed only if it has no markers or at least one marker
produced something truthy:

```
0:<p class="isbn">ISBN: <<isbn>></p>
```

If the record has no `isbn`, the whole line disappears.

A trailing `%` inside a marker, as in `<<algo%>>`, substitutes as usual but
does **not** count for the `0:` rule. Use it for decoration that should not
keep a line alive on its own:

```
0:<span style="color:<<COLOR%>>"><<precio>></span>
```

## Limits

Rendering is bounded:

- **recursion depth:** 40 nested templates;
- **work budget:** 2,000,000 units per render, spent on every parsed line and
  on every row the listing instructions (`secuenciar`, `priorizar`,
  `combinar`) walk through.

Exceeding either raises `ErrorPresupuesto` instead of hanging. See
`src/core/limites.js`.
