# Mapa de calor del peso de cada subcategoría por país

¿Qué subcategorías pesan más en cada país? Cada celda es el % de la venta del país que hace esa subcategoría: cada columna suma 100 % y cuanto más oscura, más pesa. Así se comparan países de tamaños muy distintos. En Contoso 2024 Juguetes e Infantil es la primera en cinco de las ocho columnas (siete países y la tienda online), y lo que más destaca es Electrodomésticos Grandes en Argentina: 8,3 % de su venta, 1,5 veces su peso medio.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/mapa-calor-subcategoria-pais>

## Cuándo usarlo

Cuando cruzas dos dimensiones con muchas combinaciones (subcategoría y país, producto y mes, canal y segmento) y quieres ver el patrón, no cada cifra. Normalizar por columna compara la mezcla sin que la columna grande lo tape todo. Funciona hasta unas 20 × 12 celdas; si te importa el tamaño de cada columna además de su mezcla, usa un Marimekko.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `SubCategoryName` | columna, texto | Las filas del mapa (subcategoría, producto…). |
| 2 | `CountryName` | columna, texto | Las columnas del mapa (país, tienda, canal…). Cada columna suma 100 %. |
| 3 | `Total Sales` | medida, numérico | La medida de cada celda. |

`UI_Format.value` es el formato de las ventas del tooltip; el color de las celdas sale de `BRAND_Colors.low` y `BRAND_Colors.high`.

## Cómo está hecho

Vega puro: dos `joinaggregate` suman la venta por columna y por fila; la cuota de la celda es su venta entre la de su columna y el índice, esa cuota entre el peso medio de la fila. Una escala lineal de un solo color va de la cuota mínima a la máxima, y el texto de la celda cambia a blanco en las oscuras. Una línea arriba nombra la celda que más se aparta de su peso medio. El tooltip da ventas, % de la columna, peso medio e índice; el clic en una celda filtra el informe por esa subcategoría y ese país. Hecho con Deneb 2.0.1 (Vega 6.4).

## Los datos del ejemplo

Las 14 subcategorías de Contoso Retail por país de la tienda en 2024: `Total Sales` (Σ Quantity × Net Price) por `DimProduct[SubCategoryName]` × `DimStore[CountryName]`, con un filtro del visual en `DimDate[Year] = 2024`. Son las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Contenido

| | |
|---|---|
| `mapa-calor-subcategoria-pais.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y la página del visual |
| `Mapa_Calor_Subcategoria_Pais.zip` | Todo lo anterior en un zip |

Por Cristobal Salcedo Beltrán · <https://csalcedodatabi.com/deneb/mapa-calor-subcategoria-pais>
