# Segmentador de medidas con parámetro de campo

Un segmentador cambia la medida de las barras —Ventas, Margen %, Pedidos o Ticket
medio— sin duplicar visuales ni páginas. Es un **parámetro de campo** de Power BI, y
Deneb 2 lo recibe como **un solo campo** que trae el nombre y el formato de la medida
elegida.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/segmentador-medidas-parametro-campo>

![Vista previa](preview.png)

## Versión medida

Deneb **2.0.1.0** de AppSource, la última estable a 2 de diciembre de 2026
(`gh release list --repo deneb-viz/deneb`). Es también la versión que Power BI Desktop
escribe en el visual al guardar el PBIP. Vega-Lite 6.4.3.

## Cómo llega el parámetro a Deneb 2

1. **El modelo** lleva la tabla `Medida`, un parámetro de campo de cuatro medidas
   (`NAMEOF('_Measures'[Total Sales])`…). La columna visible, `Medida`, va al
   segmentador. La oculta, `Medida Fields`, es la que enlaza el visual.
2. **El visual** proyecta la medida resuelta, y el bloque `fieldParameters` del
   `visual.json` la ata a `Medida[Medida Fields]`. Power BI la reescribe cuando
   cambia el segmentador.
3. **Project setup › Dataset:** la consolidación de parámetros de campo viene
   activa. En `Medida Fields` se encienden solo dos campos de apoyo:
   - **Format string**: el formato del modelo de cada medida.
   - **Names**: el nombre de la medida elegida.
4. **El spec** recibe listas alineadas y lee el primer elemento:

   | Columna | Qué trae |
   |---|---|
   | `Medida Fields` | `[1793703.43]`, el valor |
   | `Medida Fields__names` | `["Ventas"]`, el título del gráfico |
   | `Medida Fields__format` | `["\$#,0"]`, que pasa a `pbiFormat` en cada etiqueta |

El formato nunca se escribe en el spec. Por eso Margen % sale en porcentaje y Ventas
en dólares sin tocar nada.

## Detalles

- **Selección única** en el segmentador. Si se marcan varias medidas, el visual pinta
  la primera y lo avisa en el título.
- **Un valor negativo** (el margen de Consolas de Videojuegos, −4,1 %) va en rojo,
  con su etiqueta fuera de la barra.
- **La línea discontinua** marca la media de las 14 subcategorías. El tooltip añade
  el puesto y la distancia a esa media.
- **Un clic en una barra** filtra el resto de la página (selección simple de Deneb).
- **Continuous view apagado**, que es el valor por defecto de Deneb. Con él
  encendido, el primer render tras abrir el informe salió dos veces sin etiquetas en
  el eje, y al recargar se arregló.

## Contenido

| | |
|---|---|
| `segmentador-medidas-parametro-campo.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto, contra el modelo Contoso Retail (2023–2024) |
| `Segmentador_Medidas_Parametro_Campo.zip` | Todo lo anterior, empaquetado |

El modelo se refresca desde el repositorio público SampleDataSets, sin credenciales.

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.
