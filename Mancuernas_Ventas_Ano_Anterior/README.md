# Mancuernas de ventas frente al año anterior

¿Qué subcategorías crecieron frente al año anterior y cuánto? Cada fila es una mancuerna: el punto hueco es el año anterior, el relleno el actual y la barra que los une, el cambio. Ordenadas por cambio %, verde si mejora y rojo si empeora. En Contoso 2024 crecieron 13 de las 14 subcategorías; Teléfonos Móviles sube un 31,6 % y solo Cámaras y Videocámaras cae, un 0,9 %.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/mancuernas-ventas-ano-anterior>

## Cuándo usarlo

Cuando comparas dos momentos (año actual y anterior, antes y después de una campaña, plan y real) para muchas filas y quieres ver a la vez el nivel de cada una y cuánto se movió. Funciona bien hasta unas 20 filas; con más, filtra un Top N. Si solo importa el cambio y no el nivel, usa barras divergentes.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `SubCategoryName` | columna, texto | La fila: una mancuerna por valor (subcategoría, marca, tienda…). |
| 2 | `Total Sales` | medida, numérico | La medida del periodo actual: el punto relleno. |
| 3 | `Sales PY` | medida, numérico | La misma medida en el año anterior: el punto hueco. |

La señal `UI_Format` guarda el formato de las cifras (`value`) y el sentido de la medida (`sentiment`): 1 si más es mejor, como las ventas; −1 si más es peor, como los costes o las devoluciones. Ese signo decide el verde y el rojo.

## Cómo está hecho

Vega puro: un `window` calcula el puesto de cada fila en los dos años y un `joinaggregate` el total para la cuota. La barra es una `rule` entre los dos valores y los puntos, dos `symbol`. El eje de valores marca el mínimo y el máximo reales de los dos años. Una línea arriba cuenta cuántas filas crecieron y nombra la mayor subida y la mayor caída. El tooltip da ventas, año anterior, cambio, puesto y cuota; el clic en una fila filtra el informe por esa subcategoría. Hecho con Deneb 2.0.1 (Vega 6.4).

## Los datos del ejemplo

Las 14 subcategorías de Contoso Retail: `Total Sales` (Σ Quantity × Net Price) y `Sales PY` (la misma medida con `SAMEPERIODLASTYEAR`) por `DimProduct[SubCategoryName]`, con un filtro del visual en `DimDate[Year] = 2024`. Son las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Contenido

| | |
|---|---|
| `mancuernas-ventas-ano-anterior.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y la página del visual |
| `Mancuernas_Ventas_Ano_Anterior.zip` | Todo lo anterior en un zip |

Por Cristobal Salcedo Beltrán · <https://csalcedodatabi.com/deneb/mancuernas-ventas-ano-anterior>
