# Simulación (token game)

El "token game" es simular la red disparando transiciones a mano y viendo cómo se mueven los tokens entre places.

## Disparar desde el canvas

En modo Seleccionar (**V**), cualquier transition **habilitada** (todos sus arcos de entrada satisfechos: Consume con suficientes tokens, Peek con al menos 1, Inhibit sin ningún token) se puede disparar con un click directo sobre ella. El disparo:

- Resta `peso` tokens de cada place conectado por un arco Consume de entrada.
- Suma `peso` tokens a cada place conectado por un arco Consume de salida.
- No modifica los places conectados por Peek o Inhibit.

## Popup de simulación

El ícono de play en la barra de herramientas abre un popup flotante con:

- **Marking** actual (tokens por place).
- **Transiciones habilitadas**: lista clickeable, alternativa a clickear la transition directo en el canvas.
- **Paso atrás**: deshace el último disparo.
- **Reiniciar**: vuelve al marcado que había cuando se abrió el popup de simulación (no necesariamente el marcado inicial del archivo, si ya se venía simulando).
- **Paso adelante**: vuelve a aplicar un disparo deshecho con "Paso atrás" (redo dentro de la sesión de simulación).

> [!NOTE]
> **Falta captura** — `images/simulacion-popup.png`
>
> El popup de simulación abierto, con el marking visible, al menos una transition en la lista de habilitadas, y los tres botones (paso atrás / reiniciar / paso adelante).

## Qué todavía no existe

> [!CAUTION]
> Deshacer/rehacer general de edición (agregar/mover/borrar elementos) figura en el menú **Editar** pero está marcado "Próximamente" — no implementado todavía. El paso atrás/adelante del popup de simulación es **solo para el token game** (disparos), no cubre editar el net.

## Ver el resultado de un disparo específico del análisis

Si en vez de disparar a mano querés ver la secuencia exacta que lleva a un deadlock, un ejemplo de liveness, o un estado del grafo de alcanzabilidad, no hace falta reproducirla vos: usá **Ver ruta** desde el panel de análisis correspondiente. Ver **[Ver ruta](Ver-ruta)**.
