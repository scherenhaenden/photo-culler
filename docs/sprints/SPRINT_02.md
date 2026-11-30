# Sprint 02 · Mi primera carpeta de fotos en Linux

**Estado: aceptación funcional completada en Linux y macOS; revisión visual, foco y teclado de macOS pendiente.** La rama `feature/sprint-02-linux-library` contiene los PR revisados #162–#166. El flujo permite elegir una carpeta, arrancar el catálogo local, abrir el diálogo de importación y recordar la carpeta y galería. CI recorre el paquete Linux con interacción de escritorio y el paquete macOS arm64 con importación vía API, persistencia del perfil y capturas del desktop antes y después de reabrirlo. La automatización macOS no opera el selector nativo ni valida controles, foco o teclado.

## Qué verá el fotógrafo

1. Al abrir por primera vez aparece «Elegir carpeta». Puede cancelar y seguir en la biblioteca vacía. El paquete gestiona el proceso local y el catálogo sin pedir comandos, un puerto ni un código.
2. Elige una carpeta y ve su nombre y la estimación. Confirma «Importar». Mientras trabaja, la ventana responde y muestra el progreso. Al terminar, muestra el recuento y abre la biblioteca.
3. Reconoce las fotos por sus nombres y miniaturas, incluida una de la segunda página. Cierra la ventana y la vuelve a abrir desde el mismo paquete. Recupera la misma biblioteca. Repetir la importación de la misma carpeta conserva el recuento.
4. Una carpeta vacía muestra «No hay fotos compatibles». Si la fuente deja de estar disponible, la app identifica la carpeta y permite reintentar. El catálogo conserva las entradas existentes.

## Diseño aplicado
La [guía de arquitectura e implementación del cliente](SPRINT_02_ARQUITECTURA.md) fijó el arranque, los contratos y los estados de error antes de editar. Las entregas implementadas mantienen el selector nativo como única diferencia de plataforma: Linux usa el portal XDG y macOS el diálogo del sistema; la ventana Slint, el orden del recorrido y el catálogo son compartidos.

El launcher lee el perfil local por usuario, permite elegir la carpeta desde la pantalla inicial, abre su servidor hermano en loopback y muestra el diálogo existente de importación. Al guardar, asocia la ruta con el ID de galería de la carga vigente; cancela sin cambiar el perfil y conserva perfiles ilegibles para recuperación. `--demo` mantiene disponible la fixture de Sprint 01. La importación usa IDs de fuente y el catálogo SQLite sigue bajo control del servicio. Esta entrega se acota a JPEG; RAW+JPEG permanece en Sprint 05.

Linux y macOS comparten componentes Slint, textos, orden de acciones, estados y navegación por teclado. Los adaptadores nativos resuelven el selector y el directorio de datos del usuario. El selector GTK Linux se abre mediante el portal XDG; la prueba empaquetada configura un runtime XDG privado para el portal en el runner hospedado. La app de escritorio inicia a 1440×900 en Linux; macOS CI captura la ventana a 1212×840. Por eso, las capturas de CI sirven para revisar el flujo de cada plataforma, no como comparación píxel a píxel de tamaños iguales. Usar la [referencia visual de Library](../rust-slint-demo/PHOTO_CULLER_PRO_DESIGN_SPEC.md) al revisar ambos paquetes.

## Entregas de implementación

Rama de integración: `feature/sprint-02-linux-library`. Los cambios están integrados en orden de dependencia y la aceptación funcional automatizada pasó en las dos plataformas. La revisión de UI macOS descrita abajo sigue pendiente.

| PR | Entrega integrada | Evidencia de revisión |
|---|---|---|
| [#163](https://github.com/scherenhaenden/photo-culler/pull/163) | Estado inicial nativo con botón accesible para elegir carpeta; mantiene el estado web. | Review aprobado; `git diff --check`. |
| [#164](https://github.com/scherenhaenden/photo-culler/pull/164) | Perfil local versionado XDG/macOS y guardado atómico sin secretos. | Review aprobado; harness aislado 4/4; formato y diff limpios. |
| [#162](https://github.com/scherenhaenden/photo-culler/pull/162) | Selector Linux/macOS, cancelación y rechazo de rutas no UTF-8 con pérdida. | Review aprobado; 7 pruebas de módulo con stub de rfd; formato y diff limpios. |
| [#165](https://github.com/scherenhaenden/photo-culler/pull/165) | Smoke nativo selecciona explícitamente `--demo` para el fixture. | Review aprobado; sintaxis Python y diff limpios. |
| [#166](https://github.com/scherenhaenden/photo-culler/pull/166) | Launcher integra selección, servidor local, perfil, ID de galería y apertura del diálogo de importación; conserva el modo externo. | Review aprobado; checks de formato y metadatos. Se corrigieron cargas obsoletas y persistencia prematura del perfil. |

El modo de estimación, confirmación, progreso, paginación y refresco usa el flujo de importación ya existente. La aceptación Linux recorre el paquete de extremo a extremo; macOS cubre importación, catálogo y persistencia con el servidor empaquetado y comprueba que el desktop vuelve a cargar la galería.

## Aceptación sobre la rama del sprint

- Preparar una carpeta con JPEG distintos y autorizados, con al menos una foto más que el tamaño de página que use el cliente. Registrar nombres, cantidad y hashes iniciales. Preparar también una carpeta vacía.
- En Linux x86-64, la aceptación empaquetada se verificó sobre el árbol de trabajo (base `bcd4988` con cambios locales sin commit): selector, importación, progreso, catálogo, página 2, cierre/reapertura, IDs estables y hashes de origen. El runner conserva coordenadas OCR por palabra para separar el nombre de carpeta del texto de la barra lateral.
- En macOS arm64, la aceptación empaquetada previa pasó sobre `f75fe36`: 13 JPEG, hashes, página 2, reinicio/reimportación sin duplicados y reapertura estable del catálogo. El artefacto contiene `desktop-first.png` y `desktop-reopen.png`; la prueba no automatiza el selector nativo ni la interacción visual/teclado.
- Sobre el SHA integrado, ejecutar la suite completa del workspace y la aceptación de paquetes vigente, incluida regresión de la demo. Los workflows ejecutan esos gates al actualizar la rama Sprint 02; conservar el SHA, enlaces de ejecución y artefactos de la última ejecución verde en el informe de cierre. Los PR de función ejecutan sus pruebas acotadas.
- Publicar en la entrega el enlace al paquete Linux y al de macOS, el SHA, los resultados y un guion de reapertura. Revisar y fusionar sprint → master, comprobar que master contiene ese SHA y retirar las ramas de función integradas. Si falla el recorrido, corregirlo en este sprint antes de empezar la selección del Sprint 03.

### Evidencia de cierre

- En `d5258e2`, `7d56f4f`, `9b75cf7`, `55ab879` y `f75fe36`, `cargo test --locked --manifest-path rust/Cargo.toml --workspace`, formato y Clippy pasaron; la última ejecución es [45966667891](https://github.com/scherenhaenden/photo-culler/actions/runs/45966667891).
- La aceptación empaquetada macOS arm64 pasó en [45959953004](https://github.com/scherenhaenden/photo-culler/actions/runs/45959953004). El artefacto [macOS Sprint 02](https://github.com/scherenhaenden/photo-culler/actions/runs/45959953004/artifacts/15180727686) confirma 13 importaciones, hashes correctos, página 2 y persistencia estable. Las dos capturas son 1212×840.
- En la ejecución previa de CI [45966667966](https://github.com/scherenhaenden/photo-culler/actions/runs/45966667966), la matriz de paquetes, WASM, navegadores y la aceptación de catálogo Linux/macOS arm64 pasaron sobre `f75fe36`. Artefactos de aceptación: [Linux](https://github.com/scherenhaenden/photo-culler/actions/runs/45966667966/artifacts/15183932003) y [macOS](https://github.com/scherenhaenden/photo-culler/actions/runs/45966667966/artifacts/15183052860).
- Sobre el SHA base `bcd4988` con árbol de trabajo con cambios locales sin commit (sin afirmar un SHA final limpio):
  - Las pruebas focales del runner Linux (31/31), runner macOS (8/8) y fixture (2/2) pasaron 41/41 con Pillow disponible.
  - Las pruebas de paridad Slint pasaron 16/16 (4 en `test_components.py` y 12 en `test_gallery_parity.py`).
  - 213 pruebas en crates Rust del workspace pasaron (158 en bibliotecas/servidor/cli y 55 en `photo-culler-slint`, incluyendo la prueba de integración de servidor hermano en loopback).
  - La aceptación empaquetada Linux x86-64 se compiló con `./migration/demo/build/linux/build.sh --build artifacts/linux-x64 .` y se ejecutó en entorno Xvfb/D-Bus con el comando real:
    ```bash
    python3 migration/demo/smoke/selection/run_s02_linux.py \
      --desktop artifacts/linux-x64/photo-culler-desktop \
      --fixture artifacts/s02-selection-fixture \
      --output artifacts/s02-acceptance
    ```
    Durante la inicialización de los portales se registraron advertencias de FUSE emitidas por `xdg-document-portal` debido a la ausencia o falta de permisos sobre `/dev/fuse` en el entorno aislado/contenedor; estas advertencias resultaron inocuas para el diálogo modal GTK. La aceptación concluyó con código de salida 0 y resultado `PASS` en `artifacts/s02-acceptance/s02-result.txt` (13 fotos JPEG importadas, navegación a la página 2, persistencia e invariancia de IDs tras reapertura y reimportación, y verificación íntegra de hashes SHA-256 de origen y catálogo).
  - `git diff --check` y validación de sintaxis YAML de los workflows CI pasaron (4/4 archivos en `.github/workflows` y 5/5 en el repositorio validados con `yaml.safe_load`). La revisión interactiva en macOS de selector nativo (`NSOpenPanel`), controles, foco y teclado requiere entorno macOS con display nativo y se detalla en el protocolo de verificación adjunto.

### Protocolo de aceptación nativa interactiva en macOS (Pendiente de máquina macOS)

Dado que los agentes y el entorno CI Linux/headless no disponen de sesión de usuario macOS interactiva ni permisos de accesibilidad en macOS, se estipula el siguiente protocolo manual/real en entorno macOS (arm64 o x86_64):

1. **Compilación y empaquetado nativo (desktop y servidor)**:
   Usar preferentemente el flujo real de empaquetado que compila y reúne ambos ejecutables contiguos (`photo-culler-desktop` y `photo-culler-server`):
   ```bash
   ./migration/demo/build/macos/build.sh --build artifacts/macos-arm64 .
   ./artifacts/macos-arm64/photo-culler-desktop
   ```
   Alternativamente, mediante `cargo` directo desde la raíz del workspace (compilando ambos componentes hermanos y ejecutando desde `target`):
   ```bash
   cargo build --manifest-path rust/Cargo.toml --release -p photo-culler-slint -p photo-culler-server
   ./rust/target/release/photo-culler-desktop
   ```
2. **Selector nativo (`NSOpenPanel`)**:
   - Comprobar que en la pantalla inicial de biblioteca vacía aparece «Elegir carpeta».
   - Hacer clic en «Elegir carpeta» y verificar que se despliega el diálogo nativo Cocoa/macOS `NSOpenPanel`.
   - Navegar hasta una carpeta con 13 fotos JPEG autorizadas y confirmar. Verificar que la app no congela la interfaz y muestra el diálogo modal de importación con el nombre de la carpeta elegida.
3. **Estimación e Importación**:
   - Pulsar «Calcular estimación» y validar que calcula exactamente 13 archivos.
   - Pulsar «Iniciar importación» y comprobar que la barra de progreso avanza fluidamente y finaliza sin errores.
   - Pulsar «Cerrar» en el modal y validar que la galería muestra las miniaturas de las fotos.
4. **Foco, teclado y accesibilidad**:
   - Comprobar la navegación con teclado (`Tab`, `Shift+Tab`, flechas de dirección) a través del encabezado, filtros laterales y cuadrícula de fotos.
   - Verificar que la tecla `Espacio` o `Enter` selecciona la foto con foco activo y que la tarjeta seleccionada actualiza su estado visual y accesible.
5. **Persistencia y Reapertura**:
   - Cerrar la aplicación mediante `Cmd+Q` o el botón de cierre de ventana (cerrando de forma ordenada la ventana y su proceso hijo de servidor).
   - Volver a iniciar `./artifacts/macos-arm64/photo-culler-desktop` (o `./rust/target/release/photo-culler-desktop`) sin parámetros.
   - Constatar que la biblioteca reabre directamente la galería previamente importada con sus 13 fotos intactas, sin pedir de nuevo carpeta ni duplicar registros en SQLite.

[Entregas posteriores y criterio común de cierre](ROADMAP.md)
