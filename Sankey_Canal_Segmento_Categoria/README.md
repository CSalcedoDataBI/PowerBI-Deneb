# Sankey de ventas: canal → segmento de cliente → categoría

¿Qué clientes sostienen cada categoría y por qué canal llegan? Cada flujo es una parte de la venta que va del canal al segmento de cliente y de ahí a la categoría que compra. En Contoso, los clientes de valor alto se llevan la mitad de Electronics, y los de valor bajo compran sobre todo música, cine y juguetes.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/sankey-canal-segmento-categoria>

![Vista previa en movimiento](demo.gif)

## Cuándo usarlo

Cuando la venta pasa por tres clasificaciones y quieres ver cómo se reparte de una a otra: canal → segmento → categoría, origen → campaña → producto. Cada etapa se lee bien hasta unos 8 valores; con más, agrupa los pequeños en «Otros» antes. Si solo tienes dos dimensiones, una matriz con mapa de calor es más fácil de leer.

## Los campos, en este orden

**El orden importa: Deneb mapea los roles por posición.**

| # | Campo | Tipo | Qué es |
|---|---|---|---|
| 1 | `Channel` | columna, texto | Primera etapa (izquierda): canal, origen, campaña… |
| 2 | `Customer Segment` | columna, texto | Etapa central: segmento, región, vendedor… |
| 3 | `CategoryName` | columna, texto | Última etapa (derecha): categoría, producto, destino… |
| 4 | `Total Sales` | medida, numérico | Medida que da el grosor de cada flujo. Debe ser positiva. |

## Cómo está hecho

Vega puro, sin transformación de Sankey: tres `aggregate` dan los nodos de cada etapa, se ordenan por venta con `window` y se apilan con la misma escala de alto. Los flujos se apilan dentro de su nodo de origen y de destino con otro `window`, y `linkpath` los dibuja como cintas. Al pasar el cursor por un nodo se resaltan sus flujos. Las etapas son una sola lista de objetos, `UI_Stages`, con el título y el campo de cada una: una sola marca de texto pinta las tres cabeceras y el clic filtra por el campo de la etapa. Un clic en un nodo filtra el informe por ese canal, segmento o categoría, y una línea al pie nombra el flujo mayor. La vista previa usa Contoso Retail 2023–2024.

## Los datos del ejemplo

Contoso Retail, 2023–2024: `Total Sales` por `FactSales[Channel]` × `DimCustomer[Customer Segment]` × `DimProduct[CategoryName]` (24 filas), las mismas cifras que la vista previa de la web.

El modelo es una copia del maestro Contoso Retail: carga los Parquet públicos de [SampleDataSets](https://github.com/CSalcedoDataBI/SampleDataSets) desde el parámetro `DataBaseUrl`, sin credenciales. Al abrirlo, pulsa **Actualizar** si las tablas salen vacías.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: encabezados, tooltips y nota en español; los nombres de los nodos también
  (`En línea`, `Tienda`, `Alto valor`, `Electrónica`), y las cifras en formato es-CO
  (`1,2 M`, `850 mil`, `12,5%`). El spec traduce los nombres solo para mostrarlos: el
  cross-filter sigue usando los valores del modelo.
- **«English»**: todo en inglés, con los nombres tal como vienen del modelo
  (`Online`, `Store`, `High value`, `Electronics`).

## Contenido

| | |
|---|---|
| `sankey-canal-segmento-categoria.json` | La plantilla para importar en Deneb |
| `pbip/` | El informe en texto: la portada «Thank You!!» y las páginas «Español» y «English» |
| `social/` | Las imágenes del post: el gráfico en español y en inglés |
| `Sankey_Canal_Segmento_Categoria.zip` | El PBIP y la plantilla, empaquetados |

## Licencia

MIT. Autor: Cristobal Salcedo Beltrán.
