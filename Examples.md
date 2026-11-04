*[Español](Ejemplos)*

Worked examples, from a small card to a front page, a feed and your own
instruction. **Every output on this page was produced by running the template
against the sample data in the repository** (the twelve books of `data/libros/`),
not written by hand.

## Before you start

- Save each template in `data/templates/` and render it with the sample program:

  ```bash
  node ejemplo.mjs <template> libros [entry]
  ```

  Examples 3 and 4 read the query string, so for them start the little server
  (`node servidor.mjs`) and open
  `http://127.0.0.1:3000/web1/i/libros/p/<template>?genero=Misterio`.
- Templates and data are **latin-1**. Keep your templates ASCII and write
  accents and symbols as HTML entities (`&euro;`, `&mdash;`), as these do.
  An editor saving UTF-8 turns every accent into two characters.
- The outputs below are shown converted to UTF-8 so you can read them.

## 1. A product card: conditional lines and arithmetic

A line starting with `0:` disappears if nothing in it produced a value. Here
the discount line needs a price and the sold-out line needs an empty `stock`.
(`!stock` means "stock is false", and in Perl `0` is false.)

`ej_tarjeta.html`:

```html
<article>
  <h3><<titulo>></h3>
  <p><<autor>>, <<anio>></p>
0:  <p class="precio"><s><<precio>> &euro;</s> <b><<operacion:precio,*0.8,dos;>> &euro;</b> (-20%)</p>
0:  <p class="agotado"><<condicion:Sold out,!stock;>></p>
</article>
```

Book 1 has 10 copies in stock, so no sold-out line:

```html
<article>
  <h3>El Señor de los Anillos</h3>
  <p>J.R.R. Tolkien, 1954</p>
  <p class="precio"><s>25.99 &euro;</s> <b>20.79 &euro;</b> (-20%)</p>
</article>
```

Book 4 has `stock|0`, so the line appears:

```html
<article>
  <h3>Cien años de soledad</h3>
  <p>Gabriel García Márquez, 1967</p>
  <p class="precio"><s>19.90 &euro;</s> <b>15.92 &euro;</b> (-20%)</p>
  <p class="agotado">Sold out</p>
</article>
```

> **`operacion` truncates to an integer** when it has an operator and no third
> argument: `25.99*0.8` would give `20`. Add `dos` as the third argument for
> two decimals, as above (`20.79`).

## 2. A catalogue grouped by genre

`ordenar` groups entries by the value of a sub-index and renders a header for
each group, then the rows. The `1` after the three empty arguments asks for
alphabetical order. Three small templates:

`ej_agrupado.html`:

```html
<h1>Catalogue by genre</h1>
<<ordenar:ej_fila.html,libros,genero,ej_cabecera.html,,,1;>>
```

`ej_cabecera.html` (the header of each group; `genero` is the group's value):

```html
<h2><<genero>></h2>
```

`ej_fila.html` (each book):

```html
<p><b><<titulo>></b>, <<autor>> (<<anio>>), <<precio>> &euro;</p>
```

Result:

```html
<h1>Catalogue by genre</h1>
<h2>Ciencia Ficción</h2>
<p><b>Solaris</b>, Stanislaw Lem (1961), 14.80 &euro;</p>
<p><b>1984</b>, George Orwell (1949), 18.50 &euro;</p>
<p><b>Dune</b>, Frank Herbert (1965), 22.00 &euro;</p>
<p><b>Fundación</b>, Isaac Asimov (1951), 16.75 &euro;</p>
<p><b>Neuromante</b>, William Gibson (1984), 17.00 &euro;</p>
<h2>Fantasía</h2>
<p><b>El Señor de los Anillos</b>, J.R.R. Tolkien (1954), 25.99 &euro;</p>
<p><b>El Hobbit</b>, J.R.R. Tolkien (1937), 15.50 &euro;</p>
<h2>Misterio</h2>
<p><b>El nombre de la rosa</b>, Umberto Eco (1980), 20.00 &euro;</p>
<p><b>La sombra del viento</b>, Carlos Ruiz Zafón (2001), 21.40 &euro;</p>
<h2>Novela</h2>
<p><b>Los detectives salvajes</b>, Roberto Bolaño (1998), 23.10 &euro;</p>
<h2>Realismo mágico</h2>
<p><b>Cien años de soledad</b>, Gabriel García Márquez (1967), 19.90 &euro;</p>
<h2>Sátira</h2>
<p><b>Rebelión en la granja</b>, George Orwell (1945), 11.25 &euro;</p>
```

## 3. A filter driven by the URL

Two templates. The first lists every genre that exists with `subsecuenciar`,
which walks the **values** of a sub-index rather than the entries, and links
each one to `?genero=...`.

`ej_menu.html`:

```html
<ul>
<<subsecuenciar:ej_menu_opcion.html,libros,genero,1;>>
</ul>
```

`ej_menu_opcion.html`:

```html
<li><a href="?genero=<<genero>>"><<genero>></a></li>
```

Result:

```html
<ul>
<li><a href="?genero=Ciencia Ficción">Ciencia Ficción</a></li>
<li><a href="?genero=Fantasía">Fantasía</a></li>
<li><a href="?genero=Misterio">Misterio</a></li>
<li><a href="?genero=Novela">Novela</a></li>
<li><a href="?genero=Realismo mágico">Realismo mágico</a></li>
<li><a href="?genero=Sátira">Sátira</a></li>

</ul>
```

The second reads `genero` from the query string (it lands in `%FORM`) and
uses it as a sub-index condition in `seleccionar`. For
`...ej_filtrado.html?genero=Misterio`:

`ej_filtrado.html`:

```html
<h1><<genero>></h1>
<<seleccionar:ej_fila.html,libros,genero=genero;>>
```

```html
<h1>Misterio</h1>
<p><b>El nombre de la rosa</b>, Umberto Eco (1980), 20.00 &euro;</p>
<p><b>La sombra del viento</b>, Carlos Ruiz Zafón (2001), 21.40 &euro;</p>
```

`seleccionar` also takes comparisons: `anio=+1990` is "greater than",
`anio=-1950` "less than", `autor=\Orwell` "contains", `autor=^J.R.R.`
"starts with", and `!` negates. The sample `consultas.html` shows all of them.

## 4. Full-text search

`buscar` uses the inverted index in `data/claves/` and wraps each match in
`<STRONG>` without touching any tag. The search text comes from `%FORM{query}`,
so `...ej_busqueda.html?query=rosa` gives:

`ej_busqueda.html`:

```html
<h1>Results for "<<query>>"</h1>
<<buscar:ej_fila.html,libros,titulo;>>
```

```html
<h1>Results for "rosa"</h1>
<p><b>El nombre de la <STRONG>rosa</STRONG></b>, Umberto Eco (1980), 20.00 &euro;</p>
```

## 5. Reading a field from another index

Each book stores the number of its publisher. `valor` reads one field of one
entry of any index without rendering a template, so you can show the
publisher's name with no join and no extra code.

`ej_editorial.html`, for book 10:

```html
<p><<titulo>> &mdash; <<valor:editoriales,editorial,nombre;>></p>
```

```html
<p>Los detectives salvajes &mdash; Anagrama</p>
```

## 6. A front page built from parts

A page is usually a template that assembles other templates. This one has
a header (`parsear`), the latest three arrivals (`secuenciar`), everything
published since 1980 (`seleccionar`), and the genre menu from example 3.
`enlazar` builds every URL, and `SECCION` is the value the index has in
`normal.db`.

`ej_portada.html`:

```html
<!DOCTYPE html>
<html><body>
<<parsear:ej_pagina_cab.html;>>
<h1><<SECCION>>: <<ultima_entrada:libros;>> titles</h1>
<h2>Latest arrivals</h2>
<ul>
<<secuenciar:ej_item_portada.html,libros,3;>>
</ul>
<h2>Published since 1980</h2>
<ul>
<<seleccionar:ej_item_portada.html,libros,anio=+1980;>>
</ul>
<h2>By genre</h2>
<<parsear:ej_menu.html;>>
</body></html>
```

`ej_pagina_cab.html`:

```html
<header><a href="<<enlazar:ej_portada.html;>>">Bookshop</a></header>
```

`ej_item_portada.html` (note that book 9, with `stock|0`, gets no "last copies"
line: zero is false, so the `0:` rule drops it):

```html
<li><a href="<<enlazar:individual.html,libros,NUMERO_ENTRADA;>>"><<titulo>></a>
0:  <em>last copies: <<stock>></em>
</li>
```

Result:

```html
<!DOCTYPE html>
<html><body>
<header><a href="/web1/p/ej_portada.html">Bookshop</a></header>

<h1>Libros: 12 titles</h1>
<h2>Latest arrivals</h2>
<ul>
<li><a href="/web1/i/libros/e/12/p/individual.html">El nombre de la rosa</a>
  <em>last copies: 5</em>
</li>
<li><a href="/web1/i/libros/e/11/p/individual.html">Solaris</a>
  <em>last copies: 9</em>
</li>
<li><a href="/web1/i/libros/e/10/p/individual.html">Los detectives salvajes</a>
  <em>last copies: 6</em>
</li>

</ul>
<h2>Published since 1980</h2>
<ul>
<li><a href="/web1/i/libros/e/12/p/individual.html">El nombre de la rosa</a>
  <em>last copies: 5</em>
</li>
<li><a href="/web1/i/libros/e/10/p/individual.html">Los detectives salvajes</a>
  <em>last copies: 6</em>
</li>
<li><a href="/web1/i/libros/e/9/p/individual.html">La sombra del viento</a>
</li>
<li><a href="/web1/i/libros/e/8/p/individual.html">Neuromante</a>
  <em>last copies: 4</em>
</li>

</ul>
<h2>By genre</h2>
<ul>
<li><a href="?genero=Ciencia Ficción">Ciencia Ficción</a></li>
<li><a href="?genero=Fantasía">Fantasía</a></li>
<li><a href="?genero=Misterio">Misterio</a></li>
<li><a href="?genero=Novela">Novela</a></li>
<li><a href="?genero=Realismo mágico">Realismo mágico</a></li>
<li><a href="?genero=Sátira">Sátira</a></li>

</ul>

</body></html>
```

## 7. An RSS feed

`limpiar` type `8` is made for feeds: tags removed, entities resolved,
characters outside latin-1 turned into numeric entities (`&#241;` is the
`n` with a tilde). `formato_fecha` writes the date and `recortar` strips tags
and cuts to 40 characters.

`ej_rss.html`:

```html
<rss version="2.0"><channel>
<title><<limpiar:titulo,8;>></title>
<<secuenciar:ej_rss_item.html,libros,3;>>
</channel></rss>
```

`ej_rss_item.html`:

```html
<item><title><<limpiar:titulo,8;>></title><pubDate><<formato_fecha:FECHA,1;>></pubDate><description><<recortar:comments,40;>></description></item>
```

```xml
<rss version="2.0"><channel>
<title>El Se&#241;or de los Anillos</title>
<item><title>El nombre de la rosa</title><pubDate>Domingo, 2 de Septiembre de 2012 a las 17:43</pubDate><description>Un comentario largo. Un comentario largo</description></item>
<item><title>Solaris</title><pubDate>Sabado, 1 de Septiembre de 2012 a las 17:43</pubDate><description>Un comentario largo. Un comentario largo</description></item>
<item><title>Los detectives salvajes</title><pubDate>Viernes, 31 de Agosto de 2012 a las 17:43</pubDate><description>Un comentario largo. Un comentario largo</description></item>

</channel></rss>
```

## 8. Your own record, routine and instruction

The last example touches all three extension points. Start with the record.
A record is a text file of `field|value` lines; to add a book, create
`data/libros/13.txt` (latin-1):

```
ID|13
titulo|HISTORIA DEL CIBERPUNK
autor|Ana Ruiz
precio|17.00
comments|[b]Required reading.[/b] See [url=https://example.com/cyberpunk]this essay[/url] on the genre.
```

The template uses a routine from the core (`BBCode`, `titular`), one that the
site provides (`precio_es`) and an instruction that does not exist yet
(`mayusculas`):

`ej_resena.html`:

```html
<article>
  <h1><<especial:titular,titulo;>></h1>
  <p class="byline">by <<autor>> &middot; <<especial:precio_es,precio;>></p>
  <div class="review"><<especial:BBCode,comments;>></div>
  <p class="shout"><<mayusculas:autor;>></p>
</article>
```

The program registers the instruction and passes the routine in `sitio`
(see [[JavaScript API|JavaScript-API]] and
[[Especial routines|Especial-routines]]):

`avanzado.mjs`:

```js
import { StoreFS } from './src/store/fs.js';
import { renderizar } from './src/render.js';
import { contextoDePagina } from './src/pagina.js';
import { registrar } from './src/core/registro.js';
import { desglosar } from './src/core/desglosar.js';
import { captura } from './src/core/parse.js';
import { RUTINAS } from './src/datos/especial.js';
import { config } from './config.js';

// 1. A new instruction: <<mayusculas:variable;>>
registrar('mayusculas', (ctx, entrada, rec) => {
    const [variable] = desglosar(entrada);
    return String(captura(ctx, variable, rec) ?? '').toUpperCase();
});

// 2. A site routine: <<especial:precio_es,precio;>>   17.00 -> "17,00 EUR"
const precio_es = (texto) => `${String(texto).replace('.', ',')} &euro;`;

const sitio = { especial: { rutinas: { ...RUTINAS, precio_es } } };

const store = new StoreFS({
    dirDatos: config.dirDatos, dirPlantillas: config.dirPlantillas, dirLogs: config.dirLogs,
    indicesPermitidos: ['libros'], zonaHoraria: config.zonaHoraria,
});

const { html } = await renderizar({
    store, plantilla: 'ej_resena.html',
    contexto: contextoDePagina({ sitio, indice: 'libros', entrada: '13',
        entradaRec: store.entrada('libros', '13'), plantilla: 'ej_resena.html' }),
});
process.stdout.write(Buffer.from(html, 'latin1'));
```

Run `node avanzado.mjs`:

```html
<article>
  <h1>Historia del Ciberpunk</h1>
  <p class="byline">by Ana Ruiz &middot; 17,00 &euro;</p>
  <div class="review"><b>Required reading.</b> See <a href="https://example.com/cyberpunk" target="_blank">this essay</a> on the genre.</div>
  <p class="shout">ANA RUIZ</p>
</article>
```

- `titular` turned `HISTORIA DEL CIBERPUNK` into `Historia del Ciberpunk`.
  It capitalises titles written in capitals.
- `BBCode` turned `[b]` and `[url=...]` into HTML. The stored text is never
  changed, only what is printed.
- The new record did not need to be added to any index to be rendered:
  asked for by number, the store reads its file.
  A listing (`secuenciar`, `seleccionar`) will only find it after its
  sub-indexes are updated.

## Where next

- All the instructions and their arguments: [[Instructions]].
- The rules of the language (scopes, `0:`, limits): [[Template language|Template-language]].
- More shapes of data and SQLite: [[Stores]].
