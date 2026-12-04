# Gráfico de control XmR de ventas mensuales

¿El cambio de un mes es una señal o solo la variación de siempre? El gráfico de control XmR dibuja cada mes con la media y los límites naturales del proceso: la media ± 2,66 veces el rango móvil medio. Un punto fuera de los límites, o 8 meses seguidos del mismo lado de la media, es una señal; lo demás es ruido que no merece una reunión. En Contoso 2023–2024 ningún mes es señal: el pico de marzo de 2024 (952 K) queda dentro del límite superior (986 K).

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/grafico-control-xmr-ventas>

## Cuándo usarlo

Cuando alguien pregunta «¿por qué bajó este mes?» y necesitas saber si hay algo que explicar. Sirve para cualquier medida que se repite en el tiempo (ventas, pedidos, incidencias, tiempo de entrega) con al menos 20 puntos; con menos, los límites son provisionales y el visual lo dice. Si buscas la tendencia y no las señales, usa una línea con medias móviles.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `YearMonth` | columna, texto | El mes, como texto AAAA-MM (una fila por mes). Con 20 o más meses los límites son fiables. |
| 2 | `Total Sales` | medida, numérico | La medida que se vigila, evaluada en cada mes. |

La señal `UI_Rules` guarda las dos reglas: `limitFactor`, el multiplicador del rango móvil medio para los límites (2,66 es el del XmR), y `runLength`, cuántos meses seguidos del mismo lado de la media cuentan como racha (8 es la regla clásica). `UI_Format.value` es el formato de las cifras.

## Cómo está hecho

Vega puro: un `window` con `lag` calcula el rango móvil de cada mes y un `joinaggregate` la media y el rango móvil medio; los límites naturales son la media ± 2,66 × ese rango (Donald J. Wheeler, *Understanding Variation*). Otro `window` de 8 puntos detecta las rachas del mismo lado de la media. La banda entre límites, la media y los dos límites (líneas discontinuas) se dibujan con su valor a la derecha; los meses señal cambian de color y el tooltip dice qué regla los marca. El clic en un mes filtra el informe por él. Hecho con Deneb 2.0.1 (Vega 6.4).

## Los datos del ejemplo

Los 24 meses de Contoso Retail 2023–2024: `Total Sales` (Σ Quantity × Net Price) por `DimDate[YearMonth]`, sin filtros. Son las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Contenido

| | |
|---|---|
| `grafico-control-xmr-ventas.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y la página del visual |
| `Grafico_Control_XmR_Ventas.zip` | Todo lo anterior en un zip |

Por Cristobal Salcedo Beltrán · <https://csalcedodatabi.com/deneb/grafico-control-xmr-ventas>
