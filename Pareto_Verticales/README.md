# Pareto horizontal con selector de categoría y estilos

Un Pareto de barras horizontales para ver qué pocos elementos explican casi
todo el total. Las barras van de mayor a menor. Junto a cada una se ve qué parte
del total pesa, y arriba corre la línea del % acumulado con su propio eje. El
color cambia al pasar el umbral del 80 %. El ejemplo usa la muestra financiera
de Microsoft: ventas de 2013-2014 por producto, país, segmento o mes.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/pareto-verticales>

## Lo que tiene de particular

**Eliges qué se ordena.** El segmentador «Ver por» es un parámetro de campo:
Producto, País, Segmento o Mes. El visual recalcula el orden, los porcentajes y
el color con cada elección.

**Tres estilos de color.** El segmentador «Estilo» cambia la paleta: azul y
naranja, verde, ámbar y rojo, o grafito y rojo. En cada uno, las barras que
suman hasta el 80 % van en un degradado del primer color, y las demás en el
tercer color.

**La frase de arriba se escribe sola.** «4 de 6 suman el 75,4 % de las ventas»
sale de los datos y cambia con la categoría y con los filtros de banda de
descuento y mes.

**El umbral se cambia en un parámetro.** `UI_threshold` vale `0.8`, y las
paletas están en `UI_palettes`.

**El tooltip añade lo que no se ve:** cuánto pesa cada barra en el total, el %
acumulado hasta ella y su puesto.

**Un clic en una barra filtra el informe**, y las demás se atenúan. Un segundo
clic quita el filtro. Si otro visual resalta una parte de los datos, cada barra
muestra esa parte en color sobre su total atenuado.

## Qué necesita (3 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la categoría | texto o parámetro de campo | `'Categoría'` (Producto, País, Segmento, Mes) |
| `__1__` la medida que se acumula | medida | `[Total Sales]` |
| `__2__` el estilo de color (1, 2 o 3) | medida | `[Style Value]` = `SELECTEDVALUE ( Styles[Style], 1 )` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. Sin el tercer campo, el visual usa el estilo 1. Si la categoría viene de
un parámetro de campo, el spec la lee con el nombre de la etiqueta
(`Categoría` o `Category`) o con el del campo, como la entregue tu versión de
Deneb.

## Dos idiomas

El informe trae el mismo visual en dos páginas, cada una con su propio
parámetro de campo y sus segmentadores:

- **«Español»**: título, frase, ejes y tooltip en español, con números en
  formato es-CO (`$ 33,0 M`, `75,4 %`). Los segmentadores son «Ver por»,
  «Estilo», «Banda de descuento» y «Mes», con los valores en español.
- **«English»**: los mismos elementos en inglés (`$33.0M`, `75.4%`), con los
  segmentadores «View by», «Style», «Discount band» y «Month».

## Contenido

```
pbip/                   Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
pareto-verticales.json  La plantilla para importar en Deneb (versión en español)
social/                 Las imágenes del post: el gráfico en español y en inglés
Pareto_Verticales.zip   El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
Files/                  Los informes originales de 2023 (.pbix) y sus animaciones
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
