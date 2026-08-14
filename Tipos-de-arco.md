# Tipos de arco

Al conectar dos nodos (modo **C**, ver **[Canvas y modos de edición](Canvas-y-modos-de-edición)**) se crea un arco de **Consume** por defecto. Seleccionando el arco después, el panel de la derecha permite cambiar su tipo.

| Tipo | Notación en el canvas | Peso | Significado |
| --- | --- | --- | --- |
| **Consume** | flecha llena | 1–99 | Al disparar la transition, consume `peso` tokens del place de origen y (si el arco es de salida) produce `peso` tokens en el place de destino |
| **Peek** | flecha doble (`<-->`) | fijo en 1 | Requiere que el place tenga al menos 1 token para habilitar la transition, pero **no lo consume** — es un arco de lectura/test |
| **Inhibit** | círculo hueco | fijo en 1 | **Bloquea** la transition mientras el place tenga al menos 1 token — es la condición inversa a un arco normal |

> [!NOTE]
> **Falta captura** — `images/arcos-tres-tipos.png`
>
> Un mismo place conectado a tres transitions distintas, una con arco Consume, una con Peek y una con Inhibit, para comparar la notación visual lado a lado.

## Por qué Peek e Inhibit tienen peso fijo en 1

`petricrab-core` modela Peek e Inhibit como los arcos clásicos de Murata (test arcs / inhibitor arcs), que son binarios: el place tiene tokens o no los tiene, no hay noción de "cuántos" para la condición. El editor limita el stepper de peso a 1 en estos dos casos para que no se pueda crear en la UI un estado que el análisis no sabe interpretar. Si en algún momento `petricrab-core` soporta Peek/Inhibit con peso, este límite se saca del lado del editor.

## Cambiar el tipo de un arco

1. Modo Seleccionar (**V**), click sobre el arco.
2. En el panel de la derecha, elegir Consume / Peek / Inhibit con los íconos correspondientes (ojo para Peek, prohibido para Inhibit).
3. Para arcos Consume, el stepper de **Peso** al lado permite subir/bajar el peso (1–99); también desde el menú contextual con **Aumentar/Disminuir peso**.

> [!NOTE]
> **Falta captura** — `images/arcos-selector-tipo.png`
>
> El panel de Selección con un arco elegido, mostrando el selector de tipo (Consume/Peek/Inhibit) y el stepper de peso.

## Cuándo usar cada uno

- **Consume**: el caso normal — una transition que "gasta" un recurso de un place y opcionalmente lo entrega a otro.
- **Peek**: modelar una precondición que se necesita pero no se consume (por ejemplo, "necesita que el semáforo esté en verde" sin apagar el semáforo).
- **Inhibit**: modelar una condición de bloqueo (por ejemplo, "no puede arrancar mientras haya un token en 'error'"). Es la única forma directa de expresar negación en una red de Petri; sin arcos inhibit, cualquier red es equivalente a una máquina de estados monótona en ese sentido.
