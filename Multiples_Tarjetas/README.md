# Explorador de KPIs por categoría (tarjetas múltiples)

Una tarjeta por categoría con la métrica elegida mes a mes: el total del año, el
promedio mensual, la línea de cada mes y su tendencia punteada. El color dice si
la métrica **mejora** en esa categoría, no solo si sube. El ejemplo usa las
ventas de Contoso por categoría en 2024.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/multiples-tarjetas>

## Lo que tiene de particular

**El color sigue la polaridad de la métrica.** Cada métrica trae su polaridad
(`1` si subir es bueno, `-1` si subir es malo, como un costo). Unas ventas que
bajan salen en rojo; un costo que baja sale en verde.

**Todas las tarjetas comparten la escala.** El eje marca el mínimo y el máximo
reales de los datos, así que una categoría pequeña se ve pequeña al lado de una
grande.

**Una anotación por tarjeta** dice cuánto cambió la métrica del primer al último
mes y qué parte del total aporta la categoría.

**El tooltip añade lo que no se ve:** la parte del mes que se lleva la categoría,
la tendencia desde el primer mes y su puesto en ese mes.

**Un clic en un punto filtra el informe**, y los demás puntos se atenúan.

## Qué necesita (5 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la categoría (una tarjeta cada una) | texto | `DimProduct[CategoryName]` («Español») o `[CategoryNameEN]` («English») |
| `__1__` el mes | fecha | `DimDate[Month End]`, el último día del mes |
| `__2__` el nombre de la métrica | texto | `Metric[Métrica]` («Español») o `Metric[Metric]` («English») |
| `__3__` la polaridad | número | `Metric[Polarity]` |
| `__4__` el valor | medida | `[Metric Value]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. La tabla `Metric` es el selector: una fila por métrica, con su nombre en
español y en inglés y su polaridad. `[Metric Value]` devuelve la métrica elegida
con su propio formato.

**Un mes = una fila por categoría.** Por eso el ejemplo enlaza `DimDate[Month End]`
y no la fecha diaria. El segmentador de año deja los 12 meses de ese año.

## Dos idiomas

El informe trae el mismo visual en dos páginas; la segunda es una copia de la
primera con los textos traducidos:

- **«Español»**: título, segmentadores, meses (`ene`, `feb`…), anotaciones y
  tooltip en español, con números en formato es-CO (`$ 3,5 M`, `19,4 %`,
  `$ 291 mil`). Las categorías y las métricas salen de las columnas en español
  del modelo.
- **«English»**: los mismos elementos en inglés (`$3.5M`, `19.4%`, `$291K`, `3rd`),
  con las columnas en inglés.

## Contenido

```
pbip/                    Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
multiples-tarjetas.json  La plantilla para importar en Deneb (versión en español)
social/                  Las imágenes del post: el gráfico en español y en inglés
Multiples_Tarjetas.zip   El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
Files/                   El informe original (.pbix) y su animación
```

El modelo lee los datos de ejemplo de Contoso (sintéticos) desde archivos
Parquet públicos: el `pbip/` se actualiza sin credenciales ni rutas locales.

## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
