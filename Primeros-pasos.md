# Primeros pasos

Vamos a armar la red de Petri más simple posible: un place con tokens, una transition, y otro place que los recibe. Al terminar vas a haber tocado el flujo completo: crear, conectar, simular y analizar.

## 1. Agregar los places

Presioná **P** (o elegí el ícono de círculo en la barra de herramientas de la izquierda) y hacé click dos veces en el canvas, en dos puntos distintos, para crear dos places: `p1` a la izquierda y `p2` a la derecha.

> [!NOTE]
> **Falta captura** — `images/tutorial-01-places.png`
>
> Canvas con los dos places `p1` y `p2` recién creados, separados horizontalmente, todavía sin tokens ni conexión.

## 2. Agregar la transition

Presioná **T** (ícono de rectángulo) y hacé click entre los dos places para crear una transition `t1`.

## 3. Conectar los arcos

Presioná **C** (ícono de cable) para entrar en modo Conectar. Hacé click en `p1` y después en `t1` para crear un arco de `p1` hacia `t1`. Repetí de `t1` hacia `p2`.

Por defecto los arcos se crean como **Consume** (flecha llena). Para los otros tipos de arco (Peek, Inhibit) ver **[Tipos de arco](Tipos-de-arco)**.

> [!NOTE]
> **Falta captura** — `images/tutorial-02-arcos.png`
>
> El net completo: `p1 → t1 → p2`, con las flechas de los arcos visibles.

## 4. Agregar tokens

Volvé al modo Seleccionar (**V**), hacé click en `p1` para seleccionarlo. En el panel **Selección** de la derecha vas a ver un stepper de **Tokens**: subilo a 1 o más. También podés hacer click derecho sobre `p1` y usar **Agregar token** desde el menú contextual.

> [!NOTE]
> **Falta captura** — `images/tutorial-03-tokens.png`
>
> `p1` seleccionado con al menos 1 token visible (el punto dentro del círculo) y el panel de Selección a la derecha mostrando el stepper de Tokens.

## 5. Disparar la transition

Con al menos un token en `p1`, `t1` queda **habilitada** (se distingue visualmente de una transition deshabilitada). En modo Seleccionar, hacé click directo sobre `t1` para dispararla: el token se mueve de `p1` a `p2`.

También podés abrir el popup flotante de simulación (ícono de play en la barra) para ver la lista de transiciones habilitadas, disparar desde ahí, o usar **Paso atrás** / **Reiniciar** para volver al marcado inicial.

> [!NOTE]
> **Falta captura** — `images/tutorial-04-disparo.png`
>
> El momento justo antes o después de disparar `t1`: idealmente dos capturas lado a lado, "antes" (token en `p1`) y "después" (token en `p2`), o el popup de simulación abierto mostrando `t1` en la lista de habilitadas.

## 6. Ver el análisis

Andá al menú **Editar → Propiedades del net**. Para esta red tan simple vas a ver que está acotada, sin deadlocks, y con liveness/reversibilidad triviales — sirve para reconocer cómo se ve un resultado "sin problemas" antes de pasar a redes más complejas. Ver el detalle de cada propiedad en **[Análisis de la red](Análisis-de-la-red)**.

## 7. Guardar

**Archivo → Guardar** para guardar el proyecto como `.gpn`. Ver **[Proyectos (.gpn)](Proyectos-gpn)** para más detalle sobre el formato y la lista de recientes.

## Siguiente paso

Ya armaste, simulaste y analizaste tu primera red. De acá seguí a **[Canvas y modos de edición](Canvas-y-modos-de-edición)** para conocer el resto de las herramientas (notas, rotación, selección múltiple, pan/zoom) o directo a **[Tipos de arco](Tipos-de-arco)** si te interesa modelar inhibición/lectura.
