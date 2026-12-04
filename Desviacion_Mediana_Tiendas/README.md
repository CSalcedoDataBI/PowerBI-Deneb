# Desviación de cada tienda frente a la mediana

¿Qué tiendas venden por encima o por debajo de la tienda típica, y cuánto? Cada barra sale de la mediana de todas las tiendas hacia la derecha si vende más y hacia la izquierda si vende menos, con la brecha en % al final. La mediana, y no la media, es la referencia: una tienda enorme no mueve a la «típica». En Contoso 2024 la tienda típica vende 194 K; las ocho tiendas de México venden entre 2,4 y 2,8 veces eso y la más pequeña, un 54 % menos.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/desviacion-mediana-tiendas>

## Cuándo usarlo

Cuando comparas muchos miembros parecidos (tiendas, vendedores, sucursales, productos) y la pregunta es quién se sale de lo normal, no quién es el primero. Funciona bien hasta unas 30 filas. Con datos muy sesgados (pocas filas enormes) la mediana es mejor referencia que la media; si tienes un objetivo, compara con él en lugar de con la mediana.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `Description` | columna, texto | La fila: una barra por valor (tienda, vendedor, producto…). |
| 2 | `Total Sales` | medida, numérico | La medida que se compara con la tienda típica. |

`UI_LabelPrefix` es el texto que se quita del principio de cada nombre para ganar espacio (aquí «Contoso »); vacío, deja los nombres enteros. `UI_Format` guarda el formato de las cifras (`value`) y el sentido de la medida (`sentiment`): 1 si más es mejor, −1 si más es peor; decide el verde y el rojo.

## Cómo está hecho

Vega puro: un `joinaggregate` calcula la mediana, el total y el número de filas, y cada barra va de la mediana al valor (`x` y `x2`), en verde o rojo según `UI_Format.sentiment`. Una `rule` marca la fila típica con su valor. El eje marca el mínimo y el máximo reales. Una línea arriba cuenta cuántas filas están por encima y nombra la mejor. El tooltip da ventas, brecha frente a la típica, puesto y cuota; el clic en una barra filtra el informe por esa tienda. Hecho con Deneb 2.0.1 (Vega 6.4).

## Los datos del ejemplo

Las 24 tiendas físicas de Contoso Retail en 2024: `Total Sales` (Σ Quantity × Net Price) por `DimStore[Description]`, con dos filtros del visual: `DimDate[Year] = 2024` y la tienda online fuera. Son las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Contenido

| | |
|---|---|
| `desviacion-mediana-tiendas.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y la página del visual |
| `Desviacion_Mediana_Tiendas.zip` | Todo lo anterior en un zip |

Por Cristobal Salcedo Beltrán · <https://csalcedodatabi.com/deneb/desviacion-mediana-tiendas>
