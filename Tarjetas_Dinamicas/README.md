# Tarjeta dinámica con tendencia

Una tarjeta para seguir una acción (o cualquier serie diaria): el precio actual,
cuánto cambió en el periodo, la línea día a día y su tendencia punteada. El color
dice si el precio sube o baja. El ejemplo trae 32 días de dos acciones, NVDA y
TGT, de mayo y junio de 2023.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/tarjetas-dinamicas>

## Lo que tiene de particular

**El encabezado se escribe solo.** «TGT · pérdida de 14,7 % en 32 días» sale de
los datos: la acción, el primer y el último precio y el número de días. Con otra
acción o con otras fechas, el texto cambia sin tocar el spec.

**El color sigue la polaridad.** `DATA_polarity` vale `1` porque en un precio
subir es bueno; con una serie en la que subir es malo (un costo, un plazo), se
pone en `-1` y el rojo y el verde se invierten.

**El eje marca el mínimo y el máximo reales**, y una anotación señala el día del
máximo.

**El tooltip añade lo que no se ve:** el cambio en el día, la tendencia desde el
primer día y qué parte del máximo del periodo vale ese día.

**Un clic en un día filtra el informe**, y los demás días se atenúan.

## Qué necesita (3 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la fecha | fecha | `StockPrices[Date]` |
| `__1__` la acción | texto | `StockPrices[Stock]` |
| `__2__` el precio | medida | `[Close Price]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. La tarjeta muestra **una** acción: el informe la elige con un segmentador
de selección única (si llegan varias, toma la primera).

## Dos idiomas

El informe trae el mismo visual en dos páginas; la segunda es una copia de la
primera con los textos traducidos:

- **«Español»**: encabezado, fechas (`16 may 2023`), anotaciones y tooltip en
  español, con números en formato es-CO (`$ 133,81`, `14,7 %`).
- **«English»**: los mismos elementos en inglés (`May 16, 2023`, `$133.81`,
  `14.7%`).

## Contenido

```
pbip/                    Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
tarjetas-dinamicas.json  La plantilla para importar en Deneb (versión en español)
social/                  Las imágenes del post: el gráfico en español y en inglés
Tarjetas_Dinamicas.zip   El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
Files/                   El informe original de 2023 (.pbix), su spec y sus animaciones
```

Las 64 filas de ejemplo (precio de cierre ajustado, con los fines de semana
rellenos con el último cierre) van dentro del modelo (`#table`): el `pbip/` abre
sin credenciales ni rutas locales. El informe original las leía de una página
web que ya no tiene ese formato.

## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
