*[English](Examples)*

Ejemplos trabajados, desde una tarjeta sencilla hasta una portada, un feed y
una instrucción propia. **Cada salida de esta página la ha producido el motor
al pintar la plantilla con los datos de ejemplo del repositorio** (los doce
libros de `data/libros/`), no está escrita a mano.

## Antes de empezar

- Guarda cada plantilla en `data/templates/` y píntala con el programa de
  ejemplo:

  ```bash
  node ejemplo.mjs <plantilla> libros [entrada]
  ```

  Los ejemplos 3 y 4 leen la query, así que para ellos arranca el servidor
  pequeño (`node servidor.mjs`) y abre
  `http://127.0.0.1:3000/web1/i/libros/p/<plantilla>?genero=Misterio`.
- Plantillas y datos son **latin-1**. Escribe las tuyas en ASCII y los
  acentos y símbolos como entidades HTML (`&euro;`, `&mdash;`), como hacen
  estas. Un editor que guarde en UTF-8 convierte cada acento en dos caracteres.
- Las salidas de abajo están convertidas a UTF-8 para que se puedan leer.

## 1. Una tarjeta de producto: líneas condicionales y aritmética

Una línea que empieza por `0:` desaparece si nada de lo que lleva ha producido
un valor. Aquí la línea del descuento necesita un precio y la de agotado
necesita un `stock` vacío. (`!stock` significa «stock es falso», y en Perl el
`0` es falso.)

`ej_tarjeta.html`:

```html
<article>
  <h3><<titulo>></h3>
  <p><<autor>>, <<anio>></p>
0:  <p class="precio"><s><<precio>> &euro;</s> <b><<operacion:precio,*0.8,dos;>> &euro;</b> (-20%)</p>
0:  <p class="agotado"><<condicion:Sold out,!stock;>></p>
</article>
```

El libro 1 tiene 10 unidades, así que no sale la línea de agotado:

```html
<article>
  <h3>El Señor de los Anillos</h3>
  <p>J.R.R. Tolkien, 1954</p>
  <p class="precio"><s>25.99 &euro;</s> <b>20.79 &euro;</b> (-20%)</p>
</article>
```

El libro 4 tiene `stock|0`, y la línea aparece:

```html
<article>
  <h3>Cien años de soledad</h3>
  <p>Gabriel García Márquez, 1967</p>
  <p class="precio"><s>19.90 &euro;</s> <b>15.92 &euro;</b> (-20%)</p>
  <p class="agotado">Sold out</p>
</article>
```

> **`operacion` trunca a entero** cuando lleva operador y no tiene tercer
> argumento: `25.99*0.8` daría `20`. Añade `dos` como tercer argumento para
> tener dos decimales, como arriba (`20.79`).

## 2. Un catálogo agrupado por género

`ordenar` agrupa las entradas por el valor de un subíndice y pinta una
cabecera por grupo, y luego las filas. El `1` que sigue a los tres argumentos
vacíos pide orden alfabético. Tres plantillas pequeñas:

`ej_agrupado.html`:

```html
<h1>Catalogue by genre</h1>
<<ordenar:ej_fila.html,libros,genero,ej_cabecera.html,,,1;>>
```

`ej_cabecera.html` (la cabecera de cada grupo; `genero` es el valor del grupo):

```html
<h2><<genero>></h2>
```

`ej_fila.html` (cada libro):

```html
<p><b><<titulo>></b>, <<autor>> (<<anio>>), <<precio>> &euro;</p>
```

Resultado:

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

## 3. Un filtro que manda la URL

Dos plantillas. La primera lista todos los géneros que existen con
`subsecuenciar`, que recorre los **valores** de un subíndice y no las
entradas, y enlaza cada uno a `?genero=...`.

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

Resultado:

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

La segunda lee `genero` de la query (llega a `%FORM`) y lo usa como condición
de subíndice en `seleccionar`. Para `...ej_filtrado.html?genero=Misterio`:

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

`seleccionar` admite también comparaciones: `anio=+1990` es «mayor que»,
`anio=-1950` «menor que», `autor=\Orwell` «contiene», `autor=^J.R.R.`
«empieza por», y `!` niega. El `consultas.html` de ejemplo las muestra todas.

## 4. Búsqueda de texto

`buscar` usa el índice invertido de `data/claves/` y envuelve cada acierto en
`<STRONG>` sin tocar ninguna etiqueta. El texto sale de `%FORM{query}`, así
que `...ej_busqueda.html?query=rosa` da:

`ej_busqueda.html`:

```html
<h1>Results for "<<query>>"</h1>
<<buscar:ej_fila.html,libros,titulo;>>
```

```html
<h1>Results for "rosa"</h1>
<p><b>El nombre de la <STRONG>rosa</STRONG></b>, Umberto Eco (1980), 20.00 &euro;</p>
```

## 5. Leer un campo de otro índice

Cada libro guarda el número de su editorial. `valor` lee un campo de una
entrada de cualquier índice sin pintar una plantilla, así que puedes mostrar
el nombre de la editorial sin joins ni código.

`ej_editorial.html`, para el libro 10:

```html
<p><<titulo>> &mdash; <<valor:editoriales,editorial,nombre;>></p>
```

```html
<p>Los detectives salvajes &mdash; Anagrama</p>
```

## 6. Una portada hecha de piezas

Una página suele ser una plantilla que monta otras. Esta lleva una cabecera
(`parsear`), las tres últimas novedades (`secuenciar`), todo lo publicado desde
1980 (`seleccionar`) y el menú de géneros del ejemplo 3. `enlazar` construye
todas las URL, y `SECCION` es el valor que tiene el índice en `normal.db`.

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

`ej_item_portada.html` (fíjate en que el libro 9, con `stock|0`, no recibe la
línea de «last copies»: cero es falso, y la regla `0:` la quita):

```html
<li><a href="<<enlazar:individual.html,libros,NUMERO_ENTRADA;>>"><<titulo>></a>
0:  <em>last copies: <<stock>></em>
</li>
```

Resultado:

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

## 7. Un feed RSS

El tipo `8` de `limpiar` está hecho para feeds: quita las etiquetas, resuelve
las entidades y convierte lo que no es latin-1 en entidades numéricas
(`&#241;` es la `n` con tilde). `formato_fecha` escribe la fecha y `recortar`
quita etiquetas y corta a 40 caracteres.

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

## 8. Tu propio registro, rutina e instrucción

El último ejemplo toca los tres puntos de extensión. Primero el registro. Un
registro es un fichero de texto de líneas `campo|valor`; para añadir un libro,
crea `data/libros/13.txt` (latin-1):

```
ID|13
titulo|HISTORIA DEL CIBERPUNK
autor|Ana Ruiz
precio|17.00
comments|[b]Required reading.[/b] See [url=https://example.com/cyberpunk]this essay[/url] on the genre.
```

La plantilla usa rutinas del núcleo (`BBCode`, `titular`), una que pone el
sitio (`precio_es`) y una instrucción que aún no existe (`mayusculas`):

`ej_resena.html`:

```html
<article>
  <h1><<especial:titular,titulo;>></h1>
  <p class="byline">by <<autor>> &middot; <<especial:precio_es,precio;>></p>
  <div class="review"><<especial:BBCode,comments;>></div>
  <p class="shout"><<mayusculas:autor;>></p>
</article>
```

El programa registra la instrucción y pasa la rutina en `sitio` (ver
[[API de JavaScript|API-de-JavaScript]] y
[[Rutinas de especial|Rutinas-de-especial]]):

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

Ejecuta `node avanzado.mjs`:

```html
<article>
  <h1>Historia del Ciberpunk</h1>
  <p class="byline">by Ana Ruiz &middot; 17,00 &euro;</p>
  <div class="review"><b>Required reading.</b> See <a href="https://example.com/cyberpunk" target="_blank">this essay</a> on the genre.</div>
  <p class="shout">ANA RUIZ</p>
</article>
```

- `titular` convirtió `HISTORIA DEL CIBERPUNK` en `Historia del Ciberpunk`.
  Pone en mayúscula inicial los títulos escritos en mayúsculas.
- `BBCode` convirtió `[b]` y `[url=...]` en HTML. El texto guardado no cambia,
  solo lo que se imprime.
- El registro nuevo no hizo falta añadirlo a ningún índice para pintarlo: pedido
  por su número, el store lee su fichero. Un listado (`secuenciar`,
  `seleccionar`) solo lo encontrará cuando se actualicen sus subíndices.

## Y después

- Todas las instrucciones y sus argumentos: [[Instrucciones]].
- Las reglas del lenguaje (ámbitos, `0:`, límites): [[Lenguaje de plantillas|Lenguaje-de-plantillas]].
- Otras formas de guardar los datos y SQLite: [[Stores y datos|Stores-y-datos]].
