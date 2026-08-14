# petricrab

Bienvenido a la wiki de **petricrab**, una librería y editor visual en Rust para modelar y simular [redes de Petri](https://es.wikipedia.org/wiki/Red_de_Petri).

El proyecto tiene dos partes:

- **`petricrab-core`** — el motor: modelo de red, simulación y análisis formal (acotamiento, liveness, reversibilidad, deadlocks). Es una librería Rust, sin UI. Ver su [README](https://github.com/romancitodev/petricrab/blob/main/crates/petricrab-core/README.md).
- **`petricrab-app`** — el editor visual de escritorio (egui/eframe) sobre `petricrab-core`. Es lo que documenta esta wiki: cómo armar una red con el mouse, simularla, y leer los resultados del análisis.

![Vista general del editor](images/01-editor.png)

## Por dónde empezar

Si es tu primera vez con la app, seguí las páginas en este orden:

1. **[Instalación](Instalación)** — cómo conseguir un binario o compilar desde el código fuente.
2. **[Primeros pasos](Primeros-pasos)** — armar y simular tu primera red de Petri, de cero.
3. **[Canvas y modos de edición](Canvas-y-modos-de-edición)** — cómo se mueve la cámara, los modos (place/transition/conectar/nota) y sus atajos.
4. **[Tipos de arco](Tipos-de-arco)** — consumo, peek e inhibit, y cuándo usar cada uno.
5. **[Simulación (token game)](Simulación-token-game)** — disparar transiciones a mano y ver cómo se mueven los tokens.
6. **[Análisis de la red](Análisis-de-la-red)** — acotamiento, liveness, reversibilidad y deadlocks.
7. **[Grafo de alcanzabilidad](Grafo-de-alcanzabilidad)** — explorar todos los marcados posibles de la red.
8. **[Ver ruta](Ver-ruta)** — reproducir sobre el canvas cualquier secuencia de disparo que te devuelva el análisis.
9. **[Proyectos (.gpn)](Proyectos-gpn)** — guardar, abrir y el formato de archivo.

Para referencia rápida en el medio de una sesión: **[Atajos de teclado](Atajos-de-teclado)**.

## Sobre las capturas de esta wiki

Algunas páginas todavía tienen placeholders de imagen en vez de una captura real (`⚠️ FALTA CAPTURA`). La lista completa de qué falta fotografiar y cómo está en **[Capturas pendientes](Capturas-pendientes)**.
