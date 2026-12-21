# Mapa de Estados Unidos: ventas por estado

¿Qué estados concentran las ventas y cuáles se quedan atrás? Cada estado toma uno de cinco tonos de azul, con el mismo número de estados en cada tono, y los que no venden quedan en gris. Haz clic en un estado para destacarlo.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/mapa-estados-unidos-ventas-estado>

![Vista previa en movimiento](demo.gif)

## Cuándo usarlo

Cuando la pregunta es dónde: qué estados pesan más dentro de Estados Unidos. Para comparar cifras exactas, unas barras ordenadas se leen mejor que un color.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `State` | columna, texto | El estado: su nombre (`California`) o su código de dos letras (`CA`) |
| 2 | `Sales Amount` | medida, numérico | Las ventas del estado: el color, el tooltip y su peso en el total |

El spec compara el nombre sin tildes, mayúsculas ni espacios, así que `new york` y `New York` valen igual.

## Los datos del ejemplo

Ventas **simuladas** de 48 estados y el Distrito de Columbia, más o menos proporcionales a su población. Wyoming y Dakota del Norte quedan sin ventas para enseñar el gris. Las siluetas de los 50 estados y el Distrito de Columbia van dentro del spec en TopoJSON, en proyección Albers USA (Alaska y Hawái debajo del territorio continental): no se descarga ningún mapa al abrir el informe.

El modelo es una sola tabla, `Ventas`, en línea (`#table` en M): no pide credenciales ni red, y Power BI la carga al abrir. Sustitúyela por tu modelo.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: título, leyenda (`menos` · `más`), tooltip (`Estado`, `Ventas`, `% del total`) en español y cifras en formato es-CO, con coma decimal y abreviadas en `mil` y `M` (`$21,3 M`, `12,5%`). El spec arma esas etiquetas él mismo, así que salen igual aunque tu Power BI esté en inglés.
- **«English»**: los mismos textos en inglés (`less` · `more`, `State`, `Sales`, `% of total`) y cifras con el formato de la medida, como `$21.3M`.

Los nombres de los estados son los oficiales en inglés en las dos páginas.

## Contenido

| | |
|---|---|
| `mapa-estados-unidos-ventas-estado.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y las páginas «Español» y «English» |
| `preview.png` · `card.png` · `demo.gif` | Las imágenes en español |
| `preview-en.png` · `card-en.png` · `demo-en.gif` | Las imágenes en inglés |
| `Mapa_EEUU_Ventas_Estado.zip` | El PBIP y la plantilla, empaquetados |

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.

Siluetas: [Natural Earth](https://www.naturalearthdata.com/), dominio público. Made with Natural Earth.
