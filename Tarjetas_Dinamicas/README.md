# Tarjeta dinámica con tendencia

Una tarjeta para seguir una acción (o cualquier serie diaria): el precio actual,
la ganancia o la pérdida del periodo en el encabezado, la línea día a día y su
tendencia punteada. Si el precio baja, la tarjeta se pinta de rojo; si sube, de
verde. El ejemplo trae dos acciones, NVDA y TGT, de mayo y junio de 2023.
Inspirada en el post de Brian Julius.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/tarjetas-dinamicas>

## Lo que tiene de particular

**El encabezado se escribe solo.** «TGT Pérdida 23 días -16.0%» sale de los datos:
la acción, el primer y el último precio y el número de días. Con otra acción o
con otras fechas, el texto cambia sin tocar el spec.

**La tendencia es una regresión** sobre los precios del periodo, en línea
punteada del mismo color que la franja de la tarjeta.

**El periodo lo eligen los segmentadores:** la acción, con selección única, y
las fechas, con un rango (del 16/05/2023 al 07/06/2023 en el ejemplo).

## Qué necesita (3 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la fecha | fecha | `StockPrices[Date]` |
| `__1__` la acción | texto | `StockPrices[Stock]` |
| `__2__` el precio | medida | `[Close Price]`, con el nombre `Price__Total` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. La tarjeta muestra **una** acción: el informe la elige con un segmentador
de selección única.

## Dos idiomas

El informe trae el mismo diseño en dos páginas; la segunda es una copia de la
primera con el título traducido:

- **«Español»**: «Tarjeta Dinámica en Power BI con Vega-Lite y Deneb», con la tarjeta
  («Precio actual», «Pérdida» o «Ganancia», las fechas en día-mes-año) y los
  segmentadores («Acción», «Fecha») en español.
- **«English»**: «Dynamic Card in Power BI with Vega-Lite and Deneb».

## Contenido

```
pbip/                    Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
tarjetas-dinamicas.json  La plantilla para importar en Deneb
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
