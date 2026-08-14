# Análisis de la red

Menú **Editar → Propiedades del net** abre un panel dockeable (título **"Propiedades del net"**) con cuatro propiedades formales de la red, calculadas por `petricrab-core`. Podés dejarlo abierto al lado del canvas mientras editás — se recalcula solo.

> [!NOTE]
> **Falta captura** — `images/analisis-panel-propiedades.png`
>
> El panel "Propiedades del net" abierto al lado del canvas, con las cuatro secciones visibles (Acotamiento, Liveness, Reversibilidad, Deadlocks).

## Acotamiento

Una red está **acotada** si ningún place puede acumular una cantidad ilimitada de tokens bajo ninguna secuencia de disparos posible. Si algún place puede crecer sin límite, el panel lo marca como **"No acotado"**.

Esto importa porque el análisis exacto (liveness, deadlocks) solo es decidible en tiempo finito para redes acotadas. Para redes no acotadas, `petricrab-core` cambia a un análisis sobre el **grafo de cobertura de Karp-Miller** — ver la nota en **[Grafo de alcanzabilidad](Grafo-de-alcanzabilidad)**.

![Badge "No acotado" sobre una red no acotada](images/05-unbounded-net.png)

## Liveness

Clasifica cada transition según los niveles **L0–L4** de la jerarquía de Murata:

| Nivel | Significa |
| --- | --- |
| L0 | La transition nunca puede dispararse (muerta) |
| L1 | Puede dispararse al menos una vez, desde algún marcado alcanzable |
| L2 | Puede dispararse al menos `k` veces para cualquier `k`, desde algún marcado alcanzable |
| L3 | Puede dispararse infinitas veces en alguna secuencia de disparos infinita |
| L4 | Puede dispararse desde **cualquier** marcado alcanzable (viva en sentido estricto) |

Cuando el nivel reportado trae un ejemplo de disparo testigo, aparece el botón **Ver ruta** para reproducirlo sobre el canvas (ver **[Ver ruta](Ver-ruta)**).

## Reversibilidad / home states

Un **home state** es un marcado al que siempre se puede volver, sin importar qué secuencia de disparos se haya hecho antes. Una red es **reversible** si su marcado inicial es un home state.

El panel muestra si existen home states y, si aplica, el camino de vuelta a uno con **Ver ruta**.

## Deadlocks

Un **deadlock** es un marcado alcanzable donde **ninguna** transition está habilitada — la simulación queda trabada ahí. El panel lista los deadlocks encontrados (si hay) con el camino de disparos que lleva a cada uno, también reproducible con **Ver ruta**.

Si no hay ninguno, se muestra **"Sin deadlocks conocidos"**.

> [!NOTE]
> **Falta captura** — `images/analisis-deadlock-panel.png`
>
> La sección Deadlocks del panel con al menos un deadlock listado y el botón "Ver ruta" visible. La captura `images/03-deadlock-route.png` ya muestra el resultado de seguir esa ruta, pero falta la vista previa del panel antes de apretar el botón.

## Deadlocks con inhibit sobre places no acotados

> [!WARNING]
> El análisis exacto de deadlocks con arcos inhibit sobre places no acotados (vía siphons) todavía no está implementado — está en el roadmap del proyecto. Para redes acotadas o sin inhibit sobre places no acotados, el análisis es exacto.
