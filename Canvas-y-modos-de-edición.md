# Canvas y modos de edición

## Navegación

| Acción | Cómo |
| --- | --- |
| Pan (mover la vista) | Mantener **Espacio** y arrastrar, o arrastrar con el botón del medio del mouse |
| Zoom | Rueda del mouse |
| Reiniciar vista | Menú **Editar → Reiniciar vista** |
| Mostrar/ocultar grilla | Menú **Editar → Mostrar grilla** |

## Selección

- Click sobre un elemento lo selecciona y abre el panel **Selección** a la derecha.
- Arrastrar sobre el fondo (sin tocar ningún elemento) dibuja un marquee para selección múltiple.
- Click derecho sobre el fondo → **Seleccionar todo**.
- Tecla **Supr** o **Backspace** borra todo lo seleccionado.
- Click derecho sobre cualquier elemento abre un menú contextual con las mismas acciones que el panel de Selección (tokens, disparar, eliminar, etc.), sin necesidad de abrir el panel.

> [!CAUTION]
> Deshacer/rehacer para edición todavía no existe (ver **[Simulación (token game)](Simulación-token-game)**). Borrar con **Supr** es permanente: no hay forma de recuperarlo desde la UI. Guardá el proyecto (**Archivo → Guardar**) antes de hacer cambios grandes si no querés arriesgarte.

> [!NOTE]
> **Falta captura** — `images/canvas-marquee-seleccion.png`
>
> Un arrastre de marquee en curso sobre varios elementos, mostrando el rectángulo de selección.

## Modos de edición

La barra de herramientas de la izquierda (o los atajos de teclado) cambian el modo activo. El modo determina qué hace un click sobre el canvas:

| Modo | Atajo | Ícono | Qué hace un click en el canvas |
| --- | --- | --- | --- |
| Seleccionar / token game | **V** | flecha | Selecciona elementos, o dispara una transition habilitada si se clickea directo sobre ella |
| Agregar place | **P** | círculo | Crea un place en la posición clickeada |
| Agregar transition | **T** | rectángulo | Crea una transition en la posición clickeada |
| Conectar (arco) | **C** | cable | Click en un nodo de origen y después en uno de destino traza un arco entre ambos |
| Agregar nota | **N** | nota adhesiva | Crea una nota de texto libre en la posición clickeada |

> [!NOTE]
> **Falta captura** — `images/canvas-barra-modos.png`
>
> Zoom a la barra de herramientas de la izquierda con los 5 modos visibles, idealmente con el modo activo resaltado.

> [!TIP]
> No hace falta cambiar de modo para agregar un solo elemento: click derecho sobre el fondo del canvas y **Agregar place aquí** / **Agregar transition aquí** lo crea ahí mismo, quedándote en modo Seleccionar.

## Places

Al seleccionar un place, el panel de la derecha muestra:

- Stepper de **Tokens** (0–999).
- Selector de **Color**, con botón para restablecer al color por defecto.
- Botón **Eliminar**.

El menú contextual (click derecho) agrega además accesos directos: **Agregar token**, **Quitar token**, **Vaciar tokens**.

## Transitions

Al seleccionar una transition, el panel muestra:

- Control de **Rotación**: arrastrar o tipear el ángulo, más un botón de atajo **+45°**.
- Botón **Disparar**, activo solo si la transition está habilitada según el marcado actual.
- Botón **Eliminar**.

## Notas

Las notas son texto libre suelto en el canvas, sin conexión al modelo formal (no afectan el análisis).

- Un primer click sobre una nota la selecciona (le da foco).
- Un segundo click sobre la nota **ya seleccionada** recién ahí abre el texto para editar inline. Esto es a propósito: así arrastrar una nota que ya estaba seleccionada no la mete en modo edición por accidente.
- Se les puede cambiar el color desde el panel de Selección, igual que a los places.

> [!NOTE]
> **Falta captura** — `images/canvas-nota-edicion.png`
>
> Una nota en modo edición inline (cursor de texto visible) y, si se puede en la misma captura o en una segunda, el selector de color del panel de Selección para una nota.

## Panel Estructura

Menú **Editar → Estructura** abre un panel dockeable con el listado de todos los places y transitions del net, separados en dos secciones. Útil para ubicar un elemento por nombre en redes grandes en vez de buscarlo a ojo en el canvas.
