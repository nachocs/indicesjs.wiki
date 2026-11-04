*[English](Home)*

**Monta una web con HTML y ficheros de texto.** Escribes HTML normal y pones
marcadores donde van los datos: `<<titulo>>` para un campo,
`<<secuenciar:item.html,libros,12;>>` para «los doce últimos libros».
IndicesJS los rellena con registros guardados como ficheros de texto. No
necesitas JavaScript, ni base de datos, ni compilar nada: si sabes HTML, puedes
montar el sitio.

Encaja con sitios de contenido con muchos registros de pocos tipos: catálogos,
revistas, reseñas, directorios, fichas de producto, foros. Editas un fichero de
texto y la página cambia en la siguiente visita. Las mismas plantillas pintan
también en el navegador, con el mismo HTML.

IndicesJS es un port de **Indices**, un motor de plantillas en Perl de 1998 que
sigue moviendo un sitio real. El
[README](https://github.com/nachocs/indicesjs#readme) (en inglés) trae un
ejemplo completo, la comparación con los generadores de sitios estáticos y los
CMS, cuándo *no* es la herramienta adecuada y cómo probarlo en dos minutos.
Esta wiki es la referencia de lo que ofrece el motor.

## Páginas

- **[[Lenguaje de plantillas|Lenguaje-de-plantillas]]**: cómo se escribe una
  plantilla. Explica los marcadores `<<…>>`, la regla `0:`, los ámbitos, las
  capturas anidadas `(…)` y las plantillas en línea.
- **[[Ejemplos]]**: ejemplos trabajados con su salida real, de una tarjeta de
  producto a una portada, un feed y una instrucción propia.
- **[[Instrucciones]]**: todas las instrucciones que entiende el motor, con
  sus argumentos.
- **[[Rutinas de especial|Rutinas-de-especial]]**: las rutinas de texto que
  hay detrás de `<<especial:…>>`, y cómo pone un sitio las suyas.
- **[[API de JavaScript|API-de-JavaScript]]**: `renderizar`,
  `contextoDePagina`, `Contexto`, las rutas, los límites y las regiones vivas.
- **[[Stores y datos|Stores-y-datos]]**: de dónde salen los datos, el contrato
  que cumple un store, SQLite y cómo escribir un store propio.

## Vocabulario

El código y sus comentarios están en castellano, como el motor original. Estas
palabras salen por todas partes:

| Palabra | Qué es |
|---|---|
| `índice` | una colección de registros, guardada como una carpeta (`peliculas`, `foros/cine`) |
| `entrada` | un registro de un índice, identificado por un número |
| `subíndice` | un campo indexado para buscar por él (`peliculas/genero.db`): valor → entradas |
| `plantilla` | una plantilla |
| `instrucción` | lo que va dentro de `<<…>>` |
| `ronda` | una vuelta de render (ver [API de JavaScript](API-de-JavaScript)) |
| `sitio` | lo que pone cada instalación (entorno, rutinas) |
| `store` | la fuente de datos de la que lee el motor |
