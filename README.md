# Prueba de TrackPoint Lenovo T460s (PTPM754DR) en ZMK (`nice_nano//zmk`)

Repositorio mínimo de **ZMK Firmware** listo para compilar con **GitHub Actions** cuyo único objetivo es probar un **TrackPoint PS/2 rojo de Lenovo ThinkPad T460s (chip NXP `PTPM754DR`)** conectado directamente a un **ProMicro nRF52840 (`nice_nano//zmk`)** suelto, sin matriz física de teclas ni otros periféricos.

Sigue las convenciones actuales (`main`) de [`infused-kim/kb_zmk_ps2_mouse_trackpoint_driver`](https://github.com/infused-kim/kb_zmk_ps2_mouse_trackpoint_driver) sobre ZMK oficial (`zmkfirmware/zmk` rama `main`):
- Driver PS/2 por **UART** (`uart0` a `14400` baud).
- *Power-On-Reset* nativo por GPIO (`rst-gpios`).
- *Press-To-Select* omitido/desactivado (no soportado por el TrackPoint rojo del T460s).
- Matriz dummy 1x1 (`zmk,kscan-mock`) sin pines físicos ocupados.
- Salida prioritaria por **USB HID** + depuración **USB Logging** (`snippet: zmk-usb-logging`) en nivel `DBG`.

---

## 1. Cableado exacto (FPC-12P verde → ProMicro nRF52840)

> [!CAUTION]
> Alimenta el TrackPoint exclusivamente a **3,3 V (`VCC`)**. El nRF52840 trabaja a lógica de 3,3 V y **no** tolera 5 V (`RAW`).

| Señal | Pad placa verde (FPC-12P) | Pin ProMicro (`nice!nano v2`) | GPIO nRF52840 | Función en el firmware |
| :--- | :--- | :--- | :--- | :--- |
| **VCC** | `Pad 12` | `VCC` | 3,3 V regulado | Alimentación (3,3 V) |
| **GND** | `Pad 6` | `GND` | Tierra | Masa común |
| **DATA (SDA)** | `Pad 11` | `D0` | `P0.08` | `uart0` RX (`bias-pull-up`) + GPIO (`GPIO_PULL_UP`) |
| **CLK (SCL)** | `Pad 5` | `D1` | `P0.06` | Reloj PS/2 en `uart_ps2` (`GPIO_PULL_UP`) |
| **RST** | `Pad 10` | `D2` | `P0.17` | *Power-On-Reset* nativo (`rst-gpios`) |

Los pads de botones (`Pad 7`, `Pad 8`, `Pad 9`) y los pads recortados (`Pads 1-4`) quedan sin conectar.

> [!IMPORTANT]
> **Pull-ups internas vs. resistencias externas de 4,7 kΩ:**
> Esta configuración inicial activa las resistencias **pull-up internas** del nRF52840 (`bias-pull-up` en `pinctrl` y `GPIO_PULL_UP` en `scl-gpios`/`sda-gpios`) para poder probar sin componentes externos.
>
> Las pull-ups internas del nRF52840 (~13 kΩ) son más débiles que las recomendadas por la especificación PS/2. **Si en los logs aparecen errores de sincronización/trama frecuentes (`Framing error`, `scl timeout`, `out of alignment`) o el cursor da saltos erráticos, el siguiente paso obligatorio es soldar resistencias pull-up externas de 4,7 kΩ entre `DATA` (`Pad 11`) → `VCC` y entre `CLK` (`Pad 5`) → `VCC`.**

---

## 2. Compilar con GitHub Actions

1. Sube este repositorio a GitHub.
2. Entra en la pestaña **Actions** y espera a que termine el workflow **Build** (o ejecútalo manualmente con **Run workflow**).
3. Descarga el artefacto `firmware` (`.zip`), que contendrá dos archivos:
   - `trackpoint_test-nice_nano_zmk.uf2` (firmware de prueba con USB logging)
   - `settings_reset-nice_nano_zmk.uf2` (por si necesitas borrar NVS/ajustes previos)

---

## 3. Flashear el `.uf2` en el ProMicro

1. Conecta el ProMicro nRF52840 al PC por USB.
2. Haz **doble toque rápido** cortocircuitando `RST` con `GND` para entrar en el bootloader (aparecerá la unidad USB `NICENANO`).
3. *(Opcional, solo si el ProMicro tenía firmware previo con perfiles BLE/ajustes)* Arrastra primero `settings_reset-nice_nano_zmk.uf2` a la unidad `NICENANO` y vuelve a hacer doble toque en `RST` + `GND`.
4. Arrastra `trackpoint_test-nice_nano_zmk.uf2` a la unidad `NICENANO`. La placa se reiniciará automáticamente.
5. Mueve la gomita roja del TrackPoint: el cursor del ratón en Windows debería moverse directamente por **USB HID** sin emparejar Bluetooth.

---

## 4. Ver los logs por puerto serie USB en Windows

El firmware incluye `CONFIG_LOG_PROCESS_THREAD_STARTUP_DELAY_MS=3000` (3 segundos de margen al arrancar) para que te dé tiempo a abrir el puerto serie tras conectar el USB y no perder la secuencia de arranque.

1. Abre el **Administrador de dispositivos** (`devmgmt.msc`) → **Puertos (COM y LPT)** y anota el número de puerto asignado al dispositivo serie USB (por ejemplo, `COM5`).
2. Abre un terminal serie en Windows:
   - **PuTTY**: Connection type `Serial`, Serial line `COM5` (tu puerto), Speed `115200`.
   - **Tera Term / Termite / VS Code Serial Monitor**: conecta a `COM5` a `115200` baudios (`8N1`).
3. Desconecta y vuelve a conectar el USB (o abre el puerto dentro de los primeros 3 segundos tras enchufarlo) para capturar el arranque completo.

### Qué buscar en el log

1. **Inicialización del driver UART PS/2:**
   ```text
   <inf> ps2_uart: Initializing ps2_uart driver with pins... SCL: P0.06; SDA: P0.08; SDA Pinctrl: P0.08
   <inf> ps2_uart: UART device is ready
   ```
2. **Secuencia Power-On-Reset por GPIO en `D2` (`P0.17`):**
   ```text
   <inf> zmk: Performing Power-On-Reset on pin P0.17...
   <inf> zmk: PS/2 Device passed self-test: 0xaa
   ```
3. **Identificación del `PTPM754DR`:**
   ```text
   <inf> zmk: Reading PS/2 device id...
   <inf> zmk: Connected PS/2 device is a mouse...
   <inf> zmk: Connected device is a Trackpoint by IBM (...); Rom Version: ...; Secondary ID: ...
   <inf> zmk: Enabling data reporting and ps2 callback...
   ```
4. **Paquetes de movimiento en nivel `DBG` al mover el TrackPoint:**
   ```text
   <dbg> zmk: zmk_mouse_ps2_activity_process_cmd: Got mouse activity cmd (mov_x=..., mov_y=..., ...)
   ```
