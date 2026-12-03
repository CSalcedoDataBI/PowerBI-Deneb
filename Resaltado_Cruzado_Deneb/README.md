# Resaltado cruzado (cross-highlight) en Deneb 2

Ventas por subcategoría que responden como un visual nativo, con resaltado cruzado
en los dos sentidos:

- **Un clic en una barra resalta los demás visuales.** En el gráfico de países queda en
  color lo que vende cada uno de esa subcategoría.
- **Un clic en otro visual resalta aquí su parte.** La barra completa queda en gris
  claro, la parte resaltada se dibuja encima y la etiqueta dice «$1.0M de $2.2M».

Resaltar es la interacción por defecto de Power BI. Para que un clic filtre, selecciona
el visual y ve a la cinta **Format → Edit interactions** (Formato → Editar interacciones).
Sobre cada uno de los demás visuales aparecen tres iconos: filtro, resaltado y ninguno.
Quien edite el PBIP a mano lo encuentra en `page.json` → `visualInteractions`, con
`DataFilter`, `HighlightFilter` o `NoFilter`. Desde el spec, `pbiCrossFilterApply`
también filtra.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/resaltado-cruzado-deneb>

![Resaltado de México](preview.png)

## Versión medida

Deneb **2.0.1.0** de AppSource, la última estable a 2 de diciembre de 2026
(`gh release list --repo deneb-viz/deneb`). Es también la versión que Power BI Desktop
escribe en el visual al guardar el PBIP. Vega-Lite 6.4.3.

## Las dos interacciones

| | Qué se enciende | Qué lee el spec |
|---|---|---|
| Clic en una barra (selección) | Interactividad › selección, modo simple | `__selected__` por fila (`on`, `off`, `neutral`), y el parámetro `__select__` |
| Clic en otro visual (resaltado) | Interactividad › resaltado **y** Project setup › Dataset › **Highlight value** en `Total Sales` | `Total Sales__highlight`: la parte resaltada de cada fila |

Si alguna fila trae un `__highlight` distinto de su total, hay un resaltado activo.
Entonces la barra total baja a 25 % de opacidad y la parte resaltada se pinta encima.

## El aviso de un visual migrado

Al abrir en Deneb 2 un visual hecho con la versión 1.x y activar el resaltado
cruzado, el panel Project setup avisa:

> Cross-highlighting is enabled but no highlight fields are selected. Visual
> interactions may not behave as expected.

El resaltado está activo, pero ninguna medida tiene encendido **Highlight value**.
Se midió en este PBIP con Deneb 2.0.1.0. Con el resaltado activo y ese campo apagado,
el visual recibe `Total Sales` y `Total Sales__format`, pero **ninguna columna
`__highlight`**, y un clic en México en el gráfico de países no cambia nada en las
barras.

**El arreglo no es el botón del aviso** («Turn off cross-highlighting»), porque ese
apaga la función. Hay que ir a **Project setup › Dataset**, abrir la medida que se
dibuja y encender **Highlight value**.

## Contenido

| | |
|---|---|
| `resaltado-cruzado-deneb.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto, contra el modelo Contoso Retail (2023–2024), con el gráfico nativo de países que provoca el resaltado |
| `Resaltado_Cruzado_Deneb.zip` | Todo lo anterior, empaquetado |

El modelo se refresca desde el repositorio público SampleDataSets, sin credenciales.

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.
