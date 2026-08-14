# Proyectos (.gpn)

`petricrab-app` guarda cada red como un archivo `.gpn`, un formato binario propio basado en [rkyv](https://rkyv.org/) que incluye:

- El net (places, transitions, arcos, marcado).
- Posiciones de cada elemento en el canvas.
- Colores personalizados de places y notas.
- Rotación de las transitions.
- Notas de texto libre.

## Menú Archivo

| Ítem | Qué hace |
| --- | --- |
| **Nuevo** | Empieza un net vacío (pide confirmación si hay cambios sin guardar, según corresponda) |
| **Guardar** | Guarda el proyecto actual como `.gpn` |
| **Recientes** | Submenú con los últimos proyectos abiertos, persistido entre sesiones |
| **Salir** | Cierra la app |

> [!NOTE]
> **Falta captura** — `images/proyectos-menu-archivo.png`
>
> El menú Archivo desplegado, mostrando Nuevo / Guardar / Recientes (con al menos un proyecto en la lista) / Salir.

## Versionado del formato

El formato `.gpn` tiene un número de versión interno (versión actual: **3**).

> [!WARNING]
> Un archivo guardado con una versión distinta de la que usa la app **no carga** — todavía no hay migración automática entre versiones. Si actualizás la app y no podés abrir un `.gpn` viejo, ese es el motivo más probable.

## Tema (claro/oscuro)

No es parte del archivo `.gpn`: el tema es una preferencia de la app completa, se cambia desde **Editar → Cambiar a modo oscuro/claro** y se persiste entre sesiones independientemente del proyecto que tengas abierto.
