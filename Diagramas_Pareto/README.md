# Gráfico de Pareto dinámico con filtrado cruzado

Un Pareto de columnas por producto, de mayor a menor, con la línea del %
acumulado encima, que sube hasta el 100 %. Las columnas que suman hasta el 80 % de las ventas van en gris, y el resto en rojo.
Al lado, un gráfico de columnas por segmento: un clic en cualquiera de los dos
filtra y resalta el otro. Arriba, los segmentadores de país y de banda de
descuento. El ejemplo usa la muestra financiera de Microsoft: ventas de 6
productos en 5 países, de 2013 a 2014.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/diagramas-pareto>

## Lo que tiene de particular

**Filtrado cruzado y resaltado.** Un clic en una columna del Pareto filtra el
informe. Si eliges un segmento en el gráfico de la derecha, cada producto muestra
en color la parte de ese segmento sobre su total atenuado.

**El % acumulado se calcula en el spec.** La página «Pareto Usando DAX» enseña la
otra forma: el acumulado sale de medidas del modelo (`Acumulado de ventas Por
Producto` y `% Acumulado de Ventas por Producto`) y la línea es escalonada.

## Qué necesita (2 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la categoría | texto | `Financials[Product]` |
| `__1__` la medida que se acumula | medida | `[Total Ventas]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden. La categoría puede ser cualquier cosa que se ordene por su peso:
clientes, causas de defectos, proveedores.

## Páginas del informe

- **«Español»**: el Pareto publicado (la versión 2 de 2023), con el gráfico por
  segmento y los segmentadores.
- **«English»**: la misma página con el título, la leyenda y el tooltip en inglés.
- **«Pareto Usando Vega-Lite»**: la versión 1, el Pareto solo a todo el ancho.
- **«Pareto Usando DAX»**: el acumulado calculado con medidas DAX.

## Contenido

```
pbip/                  Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y las cuatro páginas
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
