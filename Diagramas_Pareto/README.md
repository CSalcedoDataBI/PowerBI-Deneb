# Diagrama de Pareto con filtro cruzado

Un Pareto de columnas para ver qué pocos elementos explican casi todo el total.
Las columnas van de mayor a menor y se colorean según el principio de Pareto: en
azul las que suman hasta el 80 % y en naranja el resto. La línea del % acumulado
tiene su propio eje y la línea punteada marca el umbral del 80 %. El ejemplo usa
la muestra financiera de Microsoft: ventas de 6 productos en 5 países, 2013-2014.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/diagramas-pareto>

## Lo que tiene de particular

**La frase de arriba se escribe sola.** «4 de 6 productos suman el 75,4 % de
las ventas» sale de los datos: si filtras un país o una banda de descuento, la
frase, los colores y la línea se recalculan.

**El umbral se cambia en un parámetro.** `UI_threshold` vale `0.8`. Con `0.7`,
el color, la línea punteada y la frase pasan al 70 %. Los dos colores están en
`UI_VitalFew` y `UI_Rest`.

**El tooltip añade lo que no se ve:** cuánto pesa cada producto en el total, el %
acumulado hasta él y su puesto.

**Un clic en una columna filtra el informe**, y las demás se atenúan. Un segundo
clic quita el filtro. Si otro visual resalta una parte de los datos, cada
columna muestra esa parte en color sobre su total atenuado.

**El % acumulado también va en DAX.** El modelo trae las medidas `Cumulative
Sales` (con `WINDOW`) y `Cumulative %`, por si prefieres calcular el Pareto en
el modelo. El visual no las necesita, porque calcula el acumulado en el spec.

## Qué necesita (2 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la categoría | texto | `Financials[Product]` |
| `__1__` la medida que se acumula | medida | `[Total Sales]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. La categoría puede ser cualquier cosa que se ordene por su peso:
clientes, causas de defectos, proveedores.

## Dos idiomas

El informe trae el mismo visual en dos páginas. La segunda es una copia de la
primera con los textos traducidos:

- **«Español»**: título, frase, leyenda, eje y tooltip en español, con números
  en formato es-CO (`$ 33,0 M`, `75,4 %`). Los segmentadores son «País» y
  «Banda de descuento», con los valores en español.
- **«English»**: los mismos elementos en inglés (`$33.0M`, `75.4%`), con los
  segmentadores «Country» y «Discount band».

## Contenido

```
pbip/                  Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
diagramas-pareto.json  La plantilla para importar en Deneb (versión en español)
social/                Las imágenes del post: el gráfico en español y en inglés
Diagramas_Pareto.zip   El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
FIles/                 Los informes originales de 2023 (.pbix), con las versiones en DAX y en Vega-Lite, y sus animaciones
```

Las 700 filas de ejemplo van dentro del modelo (`#table`), así que el `pbip/`
abre sin credenciales ni rutas locales. El informe original las leía del Excel
de ejemplo que instala Power BI Desktop.

## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
