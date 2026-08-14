# Ver ruta

Cualquier resultado de **[Análisis de la red](Análisis-de-la-red)** o del **[Grafo de alcanzabilidad](Grafo-de-alcanzabilidad)** que trae una secuencia de disparo testigo (un deadlock, un ejemplo de liveness, el camino a un home state, o un nodo del grafo) tiene un botón **"Ver ruta"**. En vez de mostrarte la secuencia como una lista de texto, la reproduce paso a paso **sobre el canvas real**.

![Analizando una ruta hacia un deadlock](images/03-deadlock-route.png)

## Qué pasa al apretar "Ver ruta"

- El marcado del net se sobreescribe paso a paso con el de la ruta grabada: los tokens se mueven sobre las posiciones reales que armaste, no sobre un diagrama aparte.
- Todo lo que **no** es parte de la ruta queda atenuado.
- Los arcos de entrada de la transition que está por dispararse se pintan de **naranja**, los de salida de **celeste**, y los arcos de transiciones ya disparadas quedan en **verde**.
- La cámara sigue el paso actual automáticamente, para que no tengas que hacer pan a mano en redes grandes.

![Un paso de la ruta reproducido sobre el canvas](images/04-route-step.png)

## Controles

| Control | Acción |
| --- | --- |
| Botón **Disparar** | Ejecuta el siguiente paso de la ruta |
| **→** o **Espacio** | Igual que Disparar |
| **←** | Paso atrás |
| Atrás / Reiniciar / Cerrar (botones) | Navegación manual o salir del modo ruta |
| **Esc** | Cierra el modo ruta |

> [!IMPORTANT]
> Mientras se reproduce la ruta, el canvas queda de **solo lectura**: no se puede arrastrar, seleccionar ni editar nada. Si parece que la app no responde a un click sobre un place o transition, es por esto — pan/zoom siguen libres, pero para volver a editar hay que cerrar el modo ruta primero (**Esc** o el botón **Cerrar**).

## Redes no acotadas

Si la ruta viene de un nodo del grafo de cobertura de Karp-Miller (ver **[Grafo de alcanzabilidad](Grafo-de-alcanzabilidad)**), puede no reproducirse 1:1: en ese caso el modo ruta muestra el aviso correspondiente en vez del botón Disparar.
