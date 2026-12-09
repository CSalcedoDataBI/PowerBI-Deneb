# Barras de ventas y margen por categoría y subcategoría

¿Qué categorías venden más y qué subcategorías dentro de ellas venden sin dejar dinero? Cada barra es una categoría, de mayor a menor venta, partida en sus subcategorías: verde si ganan dinero (más oscuro, más margen) y rojo si lo pierden. En Contoso salta Video Game Consoles: la segunda subcategoría que más vende y la única que pierde, −4,1 % de margen.

Es la otra respuesta a la pregunta del [treemap de ventas y margen](../Treemap_Ventas_Subcategoria/): aquí el orden se lee con longitudes, que se comparan mejor que las áreas.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/barras-ventas-margen-subcategoria>

## Cuándo usarlo

Cuando la pregunta es «quién vende más y quién no gana» en una jerarquía de dos niveles y el orden importa. Funciona bien con pocas categorías (hasta unas 8) y pocas subcategorías por barra; con muchas piezas pequeñas, el treemap las reparte mejor.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `CategoryName` | columna, texto | Primer nivel: una barra por valor (categoría, región, familia…). |
| 2 | `SubCategoryName` | columna, texto | Segundo nivel: un segmento por valor dentro de su barra. |
| 3 | `Total Sales` | medida, numérico | Da la longitud de cada segmento y el orden. Debe ser positiva. |
| 4 | `Margin %` | medida, numérico | Su signo da el color (rojo por debajo de 0) y su valor, la intensidad del verde hasta el 40 % (`UI_MarginFullGreen`). |

## Cómo está hecho

Vega puro: una escala `band` ordena las categorías por venta y el transform `stack` apila sus subcategorías de mayor a menor dentro de cada barra. El color no es el único canal: la cifra lleva ▲ o ▼ y la subcategoría que pierde va en negrita. Un borde blanco separa los segmentos; el nombre y la cifra salen solo donde caben enteros y el resto se lee en el tooltip. Al final de cada barra van el total de la categoría y su margen %, calculado como margen bruto entre venta, no como media de porcentajes. Al pasar el cursor se resalta el segmento; el clic filtra el informe por esa subcategoría y el clic en el nombre de la categoría, por la categoría entera. Hecho con Deneb 2.0.1 (Vega 6.4).

## Los datos del ejemplo

Las 4 categorías y 14 subcategorías de Contoso Retail, 2023–2024: `Total Sales` (Σ Quantity × Net Price) y `Margin %` por `DimProduct[CategoryName]` × `DimProduct[SubCategoryName]`, las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: cifras en formato es-CO, con coma decimal y abreviadas en `mil` y `M`
  (`$2,0 M`, `$989 mil`, `11,8%`). El spec arma esas etiquetas él mismo, así que salen
  igual aunque tu Power BI esté en inglés. Los nombres de categorías y subcategorías
  también salen en español (`Videojuegos y Juguetes`, `Consolas de Videojuegos`): el
  spec los traduce solo para mostrarlos, y el cross-filter sigue usando los del modelo.
- **«English»**: todo el texto en inglés, con los nombres tal como vienen del modelo
  (`Video Games and Toys`, `Video Game Consoles`).

## Contenido

| | |
|---|---|
| `barras-ventas-margen-subcategoria.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y las páginas «Español» y «English» |
| `social/` | Las imágenes del post: el gráfico en español y en inglés |
| `Barras_Ventas_Margen_Subcategoria.zip` | El PBIP y la plantilla, empaquetados |

Por CSalcedoDataBI · <https://csalcedodatabi.com/deneb/barras-ventas-margen-subcategoria>
