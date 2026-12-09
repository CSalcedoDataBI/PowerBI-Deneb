# Ranking en el tiempo (bump chart)

Una línea por categoría; su **altura es el puesto** que ocupa en cada periodo,
1º arriba. Sirve cuando importa el **orden** —quién adelanta a quién— y no la
magnitud.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/ranking-bump-chart>

![Vista previa en movimiento](demo.gif)

## Lo que tiene de particular

**El puesto no viene del modelo.** Lo calcula el propio spec con un
`window rank` agrupado por periodo. Cambiar la medida que ordena —de ventas a
margen, a unidades— no exige tocar el modelo semántico: se cambia el campo del
tercer rol y ya.

**No lleva leyenda.** La etiqueta al final de cada línea nombra su serie, así la
vista no salta entre un color y un rótulo lejano. Sale de filtrar
`datum.pasoFinal === 1`, un `row_number` por categoría ordenado por periodo
descendente.

**El cursor atrapa la línea.** Una línea de 3 px es casi imposible de señalar con
el ratón, así que hay una capa gemela de `strokeWidth: 22` con `opacity: 0` que
recibe el `pointerover`. Al resaltar una serie, las demás bajan a 0,16.

## Qué necesita (3 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` **SubCategoryName** — la serie que compite | texto | `DimProduct[SubCategoryName]` (top 6) |
| `__1__` **YearMonth** — el eje temporal | texto | `DimDate[YearMonth]`, vale `"2024-01"` |
| `__2__` **Total Sales** — la medida que ordena | medida | `[Total Sales]` |

El orden importa: **Deneb mapea los roles por posición**. Los nombres son los del
modelo de ejemplo; sobre tu propio modelo enlazas lo tuyo en ese mismo orden.

**Un periodo = una fila por categoría.** El `rank` compara filas dentro de cada
periodo, así que el campo de periodo debe venir ya al grano que quieres ver. Por
eso el ejemplo enlaza `DimDate[YearMonth]` ("2024-01") y no `DimDate[Date]`: con
fechas diarias tendrías ~30 filas por categoría y mes, y el ranking dejaría de
significar nada.

## Perilla que quizá tengas que mover

El eje X está fijado a ticks **mensuales**:

```json
"tickCount": { "interval": "month", "step": 1 }
```

Con datos trimestrales o anuales, cámbialo (`quarter`, `year`). Es deliberado
que se vea en el spec y no que se decida solo: sin fijar el intervalo, Vega
dibujaba 15 etiquetas para 8 periodos, con meses repetidos.

La escala es `"type": "utc"` a propósito. Con la escala temporal por defecto,
`2025-01-01` se pinta en hora local y en un huso negativo la etiqueta sale como
diciembre.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: meses en español (`ene 23`, `jul 24`), puestos como `1º` y ventas del
  tooltip en formato es-CO (`$1.234.567`). El spec arma esas etiquetas él mismo, así
  que salen igual aunque tu Power BI esté en inglés.
- **«English»**: títulos, puestos (`#1`) y tooltips en inglés. Los nombres de las
  subcategorías se traducen dentro del spec, solo para mostrarlos (`Toys and Kids`);
  el cross-filter sigue usando el campo original. La barra de apoyo nativa usa la
  columna calculada `DimProduct[SubCategoryNameEN]`, que pone el mismo nombre en
  inglés.

## Contenido

```
pbip/                      Proyecto Power BI en texto (modelo Contoso Retail, portada y páginas «Español» y «English»)
ranking-bump-chart.json    El spec suelto, para pegarlo en Deneb sin descargar nada
social/                    Las imágenes del post: el gráfico en español y en inglés
Ranking_Bump_Chart.zip     El PBIP y el spec, empaquetados
```

El modelo del `pbip/` refresca solo: sus particiones leen parquet público desde
`github.com/CSalcedoDataBI/SampleDataSets`, sin autenticación ni rutas locales.
Necesita Power BI Desktop con `compatibilityLevel` 1606 o superior.

## Licencia

MIT, como el resto del repositorio. Autor: Cristobal Salcedo Beltrán.

---

## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
