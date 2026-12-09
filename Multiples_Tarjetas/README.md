# Explorador de KPIs por categoría (tarjetas múltiples)

Seis tarjetas, una por categoría (las seis de mayor total), con la métrica
elegida mes a mes. Cada tarjeta lleva a la izquierda el nombre de la métrica y su
total del año, y a la derecha la línea de los meses con su tendencia punteada y
su propia escala. El título de cada tarjeta da el promedio mensual y el rango de
fechas. La franja lateral se pone verde si la tendencia es buena y roja si es
mala. El ejemplo usa las ventas de Contoso por categoría, de 2015 a 2024.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/multiples-tarjetas>

## Lo que tiene de particular

**El color sigue la polaridad de la métrica.** Por defecto, una tendencia que sube
sale en verde. Con la polaridad en `-1` (un costo), una tendencia que sube sale en
rojo.

**Cada tarjeta tiene su propia escala.** Así se lee la forma de la curva de cada
categoría, aunque una venda diez veces más que otra.

**Los selectores van dentro del diseño:** los años y las métricas son píldoras
azules en la cabecera del informe.

## Qué necesita (5 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` el nombre de la métrica | texto | `MetricKPIs[MetricName]` |
| `__1__` el mes | fecha | `DimDate[End Of Month]`, el último día del mes |
| `__2__` la categoría (una tarjeta cada una) | texto | `DimProduct[Category]` |
| `__3__` el valor | medida | `[MetricKPIValue]` |
| `__4__` la polaridad (opcional) | número | `MetricKPIs[Polarity]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. **Un mes = una fila por categoría**, por eso el ejemplo enlaza
`DimDate[End Of Month]` y no la fecha diaria. El segmentador de año deja los 12
meses de ese año.

## Adaptarla a tus datos

**La polaridad es opcional.** Si tus métricas no la traen, deja `__4__` sin
campo: el spec usa `DATA_polarity`, que vale `1` (subir es bueno). Si todas tus
métricas son costos, ponlo en `-1`.

**El idioma está en un parámetro.** `UI_lang` vale `'es'` en la plantilla
(«Promedio» en el título de cada tarjeta); con `'en'` dice «Average». Las dos
páginas del informe usan el mismo spec, cada una con su valor.

**El selector de métrica es una tabla y una medida.** La tabla `MetricKPIs` tiene
una fila por métrica, con su nombre y su polaridad. La medida devuelve la métrica
elegida en el segmentador:

```dax
MetricKPIValue =
VAR __SelectedMetric = SELECTEDVALUE ( MetricKPIs[MetricName] )
RETURN
    SWITCH (
        TRUE (),
        __SelectedMetric = "Margin", [Margin],
        __SelectedMetric = "Sales Amount", [Sales Amount],
        __SelectedMetric = "Raw Amount", [Raw Amount],
        __SelectedMetric = "Total Cost", [Total Cost],
        __SelectedMetric = "Total Quantity", [Total Quantity],
        BLANK ()
    )
```

Con tus medidas, cambias las de la lista. Su cadena de formato dinámica le da a
cada métrica su formato, y el spec la lee para los totales y los ejes:

```dax
IF ( SELECTEDVALUE ( MetricKPIs[MetricName] ) = "Total Quantity", "#,0", "$ #,0;- $ #,0" )
```

## Dos idiomas

El informe trae el mismo visual en dos páginas; la segunda es una copia de la
primera con los textos traducidos:

- **«Español»**: «Análisis de Ventas Contoso», «Categorías Destacadas» y
  «Promedio» en cada tarjeta, con las categorías, las métricas del segmentador
  (columna `MetricKPIs[Metrica]`) y las fechas en español.
- **«English»**: «Contoso Sales Analysis», «Featured Categories» y «Average».

## Contenido

```
pbip/                    Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
multiples-tarjetas.json  La plantilla para importar en Deneb (versión en español)
social/                  Las imágenes del post: el gráfico en español y en inglés
Multiples_Tarjetas.zip   El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
Files/                   El informe original (.pbix) y su animación
```

El modelo trae dentro los datos de ejemplo de Contoso (sintéticos), resumidos
por categoría y mes: el `pbip/` abre sin credenciales ni rutas locales.
## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
