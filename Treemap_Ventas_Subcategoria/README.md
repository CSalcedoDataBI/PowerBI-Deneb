# Treemap de ventas y margen por subcategoría

¿Qué subcategorías mueven la venta y cuáles la mueven sin ganar dinero? El área de cada rectángulo es su venta y el color, su margen: verde cuando deja margen, rojo cuando pierde. En Contoso salta a la vista Video Game Consoles: el 10 % de la venta con margen negativo.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/treemap-ventas-subcategoria>

![Vista previa en movimiento](demo.gif)

## Cuándo usarlo

Cuando tienes una jerarquía de dos niveles (categoría → subcategoría, región → tienda) y quieres ver a la vez el peso de cada pieza y su rentabilidad. Funciona bien hasta unos 40 rectángulos; con más, los pequeños pierden la etiqueta y solo se leen con el tooltip. Si lo que importa es el orden exacto, usa un gráfico de barras.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `CategoryName` | columna, texto | Primer nivel: agrupa los rectángulos (categoría, región, familia…). |
| 2 | `SubCategoryName` | columna, texto | Segundo nivel: un rectángulo por valor (subcategoría, producto, tienda…). |
| 3 | `Total Sales` | medida, numérico | Medida que da el área de cada rectángulo. Debe ser positiva. |
| 4 | `Margin %` | medida, numérico | Ratio que da el color: rojo por debajo de 0 %, verde hacia el 40 %. Si usas otro ratio, ajusta el dominio de la escala `color`. |

## Cómo está hecho

Vega puro: `nest` arma el árbol con la primera columna y `treemap` (squarify) reparte el área por la medida. El color es una escala lineal de cuatro tramos (−10 %, 0 %, 15 %, 40 %) y el texto pasa a blanco sobre los tonos oscuros. Cada etiqueta se oculta cuando no cabe. Al pasar el cursor se resalta la categoría; el clic en un bloque filtra el resto del informe por esa subcategoría y el clic en la cabecera, por la categoría entera (Ctrl o Mayús suma). Una línea al pie nombra la subcategoría con peor margen. La vista previa usa las 14 subcategorías de Contoso Retail 2023–2024.

## Los datos del ejemplo

Las 14 subcategorías de Contoso Retail, 2023–2024: `Total Sales` (Σ Quantity × Net Price) y `Margin %` por `DimProduct[CategoryName]` × `DimProduct[SubCategoryName]`, las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Contenido

| | |
|---|---|
| `treemap-ventas-subcategoria.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y la página del visual |
| `Treemap_Ventas_Subcategoria.zip` | Todo lo anterior, empaquetado |

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.
