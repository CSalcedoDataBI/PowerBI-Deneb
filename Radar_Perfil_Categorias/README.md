# Radar de perfil por categoría

¿En qué destaca cada categoría y dónde se queda por debajo? Cada panel es el perfil de una categoría sobre cinco indicadores, con la media de todas en gris detrás. En Contoso 2024, Electronics gana en venta y ticket medio, y Music, Movies and Media en margen y en número de clientes.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/radar-perfil-categorias>

![Vista previa en movimiento](demo.gif)

## Cuándo usarlo

Cuando comparas pocos elementos (de 2 a 8) en varias medidas que no comparten unidad: venta, margen, ticket, clientes, crecimiento. Cada eje se escala a la mejor, así que muestra el perfil relativo, no el tamaño absoluto: el valor real va en la etiqueta. Con más de 8 ejes o elementos, una tabla con barras de datos se lee mejor.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `CategoryName` | columna, texto | Un panel por valor (categoría, tienda, vendedor…). Lo ideal: de 2 a 8. |
| 2 | `Total Sales` | medida, numérico | Primer eje (arriba). |
| 3 | `Margin %` | medida, numérico | Segundo eje. |
| 4 | `Average Order Value` | medida, numérico | Tercer eje. |
| 5 | `Distinct Customers` | medida, numérico | Cuarto eje. |
| 6 | `Sales YoY %` | medida, numérico | Quinto eje. Para cambiar los ejes, cambia las medidas y la lista `UI_Metrics`. |

## Cómo está hecho

Vega puro: `fold` pasa las cinco medidas a filas y `joinaggregate` escala cada eje entre 0 y la mejor categoría. Cada categoría es un grupo con su polígono (`line` cerrada), la media en gris discontinuo y su punto lleno donde es la mejor. La etiqueta de cada eje lleva el valor ya formateado por Power BI. Los paneles se reparten en 2 columnas hasta 4 categorías. Un clic en un vértice filtra el informe por esa categoría y atenúa las demás. El visual del paquete filtra el año 2024; la vista previa muestra ese año de Contoso Retail.

## Los datos del ejemplo

Contoso Retail filtrado a 2024 (filtro de nivel de visual sobre `DimDate[Year]`): una fila por `DimProduct[CategoryName]` con `Total Sales`, `Margin %`, `Average Order Value`, `Distinct Customers` y `Sales YoY %`, las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: título, ejes (`Ventas`, `Margen %`, `Ticket medio`, `Clientes`,
  `Crecimiento anual %`), categorías (`Electrónica`, `Electrodomésticos`…), tooltips y
  nota en español, con las cifras en formato es-CO (`$1,8 M`, `$1.234`, `12,5%`). El spec
  traduce los nombres solo para mostrarlos: el cross-filter sigue usando los del modelo.
- **«English»**: los mismos elementos en inglés, con los nombres tal como vienen del modelo
  (`Total Sales`, `Average Order Value`, `Electronics`…).

## Contenido

| | |
|---|---|
| `radar-perfil-categorias.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y las páginas «Español» y «English» |
| `social/` | Las imágenes del post: el gráfico en español y en inglés |
| `Radar_Perfil_Categorias.zip` | El PBIP y la plantilla, empaquetados |

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.
