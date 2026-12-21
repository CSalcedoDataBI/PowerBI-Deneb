# Mapa de Colombia: ventas por departamento

¿Qué departamentos concentran las ventas y cuáles se quedan atrás? Cada departamento toma uno de cinco tonos de azul, con el mismo número de departamentos en cada tono, y los que no venden quedan en gris. San Andrés y Providencia va en un recuadro. Haz clic en un departamento para destacarlo.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/mapa-colombia-ventas-departamento>

![Vista previa en movimiento](demo.gif)

## Cuándo usarlo

Cuando la pregunta es dónde: qué departamentos pesan más dentro de Colombia. Para comparar cifras exactas, unas barras ordenadas se leen mejor que un color.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `Department` | columna, texto | El departamento: su nombre (`Antioquia`) o su código DANE (`05`) |
| 2 | `Sales Amount` | medida, numérico | Las ventas del departamento: el color, el tooltip y su peso en el total |

El spec compara el nombre sin tildes, mayúsculas ni espacios, y reconoce las formas habituales de Bogotá (`Bogotá, D.C.`, `Bogotá Distrito Capital`), `Valle`, `Guajira`, `Norte Santander` y `Archipiélago de San Andrés…`.

## Los datos del ejemplo

Ventas **simuladas** de 31 de las 33 divisiones (32 departamentos y Bogotá), más o menos proporcionales al peso de cada una en la economía. Guainía y Vaupés quedan sin ventas para enseñar el gris. Las siluetas van dentro del spec en TopoJSON: no se descarga ningún mapa al abrir el informe.

El modelo es una sola tabla, `Ventas`, en línea (`#table` en M): no pide credenciales ni red, y Power BI la carga al abrir. Sustitúyela por tu modelo.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: título, leyenda (`menos` · `más`), tooltip (`Departamento`, `Ventas`, `% del total`) en español y cifras en formato es-CO, con coma decimal y abreviadas en `mil` y `M` (`$21,3 M`, `12,5%`). El spec arma esas etiquetas él mismo, así que salen igual aunque tu Power BI esté en inglés.
- **«English»**: los mismos textos en inglés (`less` · `more`, `Department`, `Sales`, `% of total`) y cifras con el formato de la medida, como `$21.3M`.

Los nombres de los departamentos son los oficiales en español en las dos páginas.

## Contenido

| | |
|---|---|
| `mapa-colombia-ventas-departamento.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y las páginas «Español» y «English» |
| `preview.png` · `card.png` · `demo.gif` | Las imágenes en español |
| `preview-en.png` · `card-en.png` · `demo-en.gif` | Las imágenes en inglés |
| `Mapa_Colombia_Ventas_Departamento.zip` | El PBIP y la plantilla, empaquetados |

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.

Siluetas: [Natural Earth](https://www.naturalearthdata.com/), dominio público. Made with Natural Earth.
