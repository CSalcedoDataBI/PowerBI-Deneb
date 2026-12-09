# Diagrama de Gantt

Cada barra es una tarea, desde el día en que empieza hasta el día en que termina,
con su duración dentro. Sirve para cualquier proceso con etapas en secuencia: una
contratación, un proyecto, una implantación. El ejemplo es un proceso de
contratación de 49 días.

Ficha con vista previa en vivo:
<https://csalcedodatabi.com/deneb/gantt-chart>

## Lo que tiene de particular

**El eje lee los datos.** Va del día 0 al último día que traen los datos (aquí, el
49), con una marca por semana; si el último día no cae en múltiplo de 7, marca los
cuartos. El título también calcula los días del proceso, así que no hay que
editarlo con otros datos.

**Una anotación señala la etapa más larga** y dice qué parte del proceso se lleva.

**El tooltip añade lo que no se ve:** el peso de la tarea en el proceso y el avance
acumulado al terminarla.

**Un clic en una tarea filtra el informe**, y las demás barras se atenúan.

## Qué necesita (5 campos, en este orden)

| Rol | Tipo | En el ejemplo |
|-----|------|---------------|
| `__0__` la tarea | texto | `GanttDataSample[Tarea]` (página «Español») o `[Task]` («English») |
| `__1__` día de inicio | número | `GanttDataSample[Start_Day]` |
| `__2__` día de fin | número | `GanttDataSample[End_Day]` |
| `__3__` orden de la tarea | número | `GanttDataSample[Task_Order]` |
| `__4__` duración en días | número | `GanttDataSample[Duration]` |

Deneb mapea los roles por posición: sobre tu modelo enlazas lo tuyo en ese mismo
orden.

## Dos idiomas

El informe trae el mismo visual en dos páginas:

- **«Español»**: título, ejes, leyenda, etiquetas («7 días»), anotación y tooltip en
  español, con porcentajes en formato es-CO (`16,3 %`). Los nombres de las tareas
  salen de la columna `Tarea` del modelo, que los trae en español.
- **«English»**: los mismos elementos en inglés (`7 days`, `16.3%`), con la columna
  `Task`.

## Contenido

```
pbip/              Proyecto Power BI en texto (PBIR + TMDL): portada «Thank You!!» y páginas «Español» y «English»
gantt-chart.json   La plantilla para importar en Deneb (versión en español)
social/            Las imágenes del post: el gráfico en español y en inglés
Gantt_Chart.zip    El PBIP y la plantilla, empaquetados: descomprime y abre el .pbip
Gantt_Chart.json   El spec original de 2024
Gantt_Chart.pbix   El informe original de 2024
```

Las 10 tareas de ejemplo van dentro del modelo (`#table`): el `pbip/` abre sin
credenciales ni rutas locales.

## Contacto

- **Correo:** [contacto@csalcedodatabi.com](mailto:contacto@csalcedodatabi.com)
- **LinkedIn:** [Cristobal Salcedo](https://www.linkedin.com/in/cristobal-salcedo)
- **Galería completa:** [csalcedodatabi.com/deneb](https://csalcedodatabi.com/deneb)

## Licencia

MIT — puedes usar, copiar y adaptar esta plantilla citando la autoría.
