# Instalación

## Opción 1: descargar el binario (recomendado)

Cada release publica binarios listos para usar en la sección [Releases](https://github.com/romancitodev/petricrab/releases) del repo:

| Plataforma | Archivo |
| --- | --- |
| Linux (x86_64) | `petricrab-app-linux-x86_64` |
| Windows (x86_64) | `petricrab-app-windows-x86_64.exe` |
| macOS (x86_64) | `petricrab-app-macos-x86_64` |

Descargá el que corresponda, dale permiso de ejecución si estás en Linux/macOS (`chmod +x petricrab-app-linux-x86_64`), y ejecutalo. No requiere instalación.

## Opción 2: compilar desde el código fuente

Requiere el toolchain de Rust ([rustup.rs](https://rustup.rs)).

```sh
git clone https://github.com/romancitodev/petricrab.git
cd petricrab
cargo run --release -p petricrab-app
```

### Dependencias del sistema (solo Linux)

En Linux, `petricrab-app` necesita las librerías de desarrollo de GTK3 y XCB que usa `eframe`/`winit`:

```sh
sudo apt-get install -y libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libssl-dev
```

(Nombres de paquete para distros basadas en Debian/Ubuntu; en otras distros buscá el equivalente.)

Windows y macOS no necesitan nada adicional más allá del toolchain de Rust.

## Verificar que arrancó bien

Al abrir la app por primera vez debería verse un canvas vacío con la barra de herramientas a la izquierda y el menú **Archivo / Editar** arriba, similar a esto:

![Vista general del editor](images/01-editor.png)

Si es la primera vez que usás la app, seguí con **[Primeros pasos](Primeros-pasos)**.
