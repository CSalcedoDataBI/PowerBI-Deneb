# Pareto horizontal 80/20 con selector de categoría y estilos

El «Vertical Pareto 80/20» de 2023: barras horizontales de mayor a menor para ver
qué pocos elementos explican casi todo el total. A la izquierda de cada barra va
qué parte del total pesa, a la derecha su valor, y encima corre la línea del %
acumulado hasta el 100 %. La idea es de Jon Peltier y Carlos Barboza. El ejemplo
usa la muestra financiera de Microsoft.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/pareto-verticales>

## Lo que tiene de particular

**Eliges qué se ordena.** El segmentador «ParameterCategory» es un parámetro de
campo: Country, Month Name, Product o Segment. El título del gráfico, «Sales by
… (Pareto Principle)», cambia con la elección.

**Tres estilos de color.** El segmentador «Style» cambia la paleta: negro, gris y
rojo (Style 1), grafito y gris claro (Style 2), o verde, ámbar y rojo (Style 3).
El color sigue el % acumulado de cada barra.

**Un clic en una barra filtra el informe**, y si otro visual resalta una parte de
los datos, cada barra la muestra sobre su total atenuado.

## Qué necesita (3 campos)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la categoría | texto o parámetro de campo | `ParameterCategory` (Country, Month Name, Product, Segment) |
| `__1__` la medida que se acumula | medida | `[Total Ventas]` |
| `__2__` el estilo de color (1, 2 o 3) | medida | `[ParameterValue]` = `SELECTEDVALUE ( ParameterStyle[Value], 1 )` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden.

## Páginas

- **«Español»**: el diseño publicado (Mes, descuento Sin descuento, Estilo 3)
  en español: los meses, el título «Ventas por … (Principio de Pareto)» y los
  segmentadores «Descuento», «Categoría» y «Estilo». Leen las columnas en
  español de las mismas tablas (`Banda de descuento`, `ParameterCategory[Categoría]`,
  `ParameterStyle[Estilo]`), así que filtran igual que en «English».
- **«English»**: una copia de la anterior; cambia solo el texto del enlace a la
  publicación.
- **«ParetoVetical»**: la primera versión, sin estilos ni título, por producto.
- **«Pareto Usando Vega-Lite V2»**: el Pareto de columnas del mismo informe, con
  sus segmentadores de país y banda de descuento.

## Contenido

```
pbip/                   Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y las cuatro páginas
pareto-verticales.json  La plantilla para importar en Deneb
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
