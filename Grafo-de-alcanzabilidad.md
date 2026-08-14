# Grafo de alcanzabilidad

Menú **Editar → Explorar espacio de estados** abre el panel dockeable **"Grafo de alcanzabilidad"**: cada nodo es un marcado alcanzable de la red, cada arista es un disparo que lleva de un marcado a otro.

![Grafo de alcanzabilidad de una red acotada](images/06-reachability-graph.png)

## Leyenda de colores

| Color | Significa |
| --- | --- |
| Verde (éxito) | El nodo **actual** (el marcado en el que está la simulación ahora) |
| Acento | El marcado **inicial** de la red |
| Rojo (peligro) | Nodo **sin transiciones** salientes — un deadlock |
| Gris (débil) | Nodo intermedio, ninguno de los anteriores |

## Interacción

- Pan/zoom dentro del panel, igual que en el canvas.
- Botón **Ajustar a la vista** (ícono maximize) para recentrar el grafo completo.
- Al hacer click en un nodo se abre **"Información del estado"**: el marcado completo, qué transiciones están habilitadas y cuáles deshabilitadas en ese estado, y un botón **Ver ruta** para reproducir el camino desde el estado actual hasta ese nodo sobre el canvas real (ver **[Ver ruta](Ver-ruta)**).

> [!NOTE]
> **Falta captura** — `images/grafo-info-estado.png`
>
> Un nodo del grafo seleccionado, con el panel "Información del estado" abierto mostrando marcado, habilitadas/deshabilitadas y el botón "Ver ruta".

## Redes no acotadas: grafo de cobertura de Karp-Miller

Si la red no está acotada (ver **[Análisis de la red](Análisis-de-la-red)**), el grafo de alcanzabilidad real sería infinito. En ese caso este panel muestra en su lugar el **grafo de cobertura de Karp-Miller**, una versión finita que colapsa las ramas donde algún place crece sin límite en un símbolo especial (ω) en vez de seguir contando. Sirve para ver la estructura general de crecimiento de la red, pero un nodo ahí no es necesariamente un marcado exacto reproducible — por eso, para estas redes, **Ver ruta** puede avisar que la ruta "no se pudo reproducir 1:1".
