Read in English: [README.en.md](README.en.md)

<div align="center">

<img src="docs/images/waveshare-muse.jpg" alt="La Waveshare ESP32-S3-LCD-1.54 en una carcasa blanca, vista en ángulo, con dos ojos dibujados en la pantalla" width="640">

<sub>Placa mostrada con su carcasa.</sub>

# muse-gadget-waveshare-lcd154

Parche comunitario no oficial que permite usar la **Waveshare ESP32-S3-LCD-1.54** (versión sin pantalla táctil) con [Muse Gadgets](https://github.com/meta/muse-gadget-sdk), el SDK de código abierto de Meta para conectar tu propio hardware a Muse.

Vídeo: [Muse de Meta en una placa de 16 $: Waveshare ESP32-S3 por dentro y paso a paso](https://www.youtube.com/watch?v=rJ5ytd2dvpA)

![Licencia: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)
![Placa: Waveshare ESP32-S3-LCD-1.54](https://img.shields.io/badge/board-Waveshare%20ESP32--S3--LCD--1.54-informational)
![ESP-IDF v6.0.3](https://img.shields.io/badge/ESP--IDF-v6.0.3-red)

**No oficial y sin relación con Meta, Muse ni Waveshare.** (Original en inglés: *Unofficial, and not affiliated with Meta, Muse or Waveshare.*)

</div>

> **No oficial.** Este proyecto no está hecho, respaldado ni soportado por Meta, Muse ni Waveshare. Los nombres se usan solo para decir con qué funciona el parche.
> **Solo para uso personal y no comercial**, según las [Gadget SDK Terms](https://gadgets.muse.ai/sdk-terms).
>
> (Original en inglés: *Not official. This project is not made, endorsed or supported by Meta, Muse or Waveshare. Names are used only to say what the patch works with. Personal, non-commercial use only, under the Gadget SDK Terms.*)

## Contenido

- [Inicio rápido](#inicio-rápido)
- [Qué es esto](#qué-es-esto)
- [Estado](#estado)
- [Descargas](#descargas)
- [Antes de empezar: tu propio token](#antes-de-empezar-tu-propio-token)
- [Qué cambia el parche](#qué-cambia-el-parche)
- [Compilar](#compilar)
- [Grabar la imagen en la placa](#grabar-la-imagen-en-la-placa)
  - [Opción A: desde el navegador (esptool-js)](#opción-a-desde-el-navegador-esptool-js)
  - [Opción B: desde la terminal (esptool)](#opción-b-desde-la-terminal-esptool)
- [Uso](#uso)
- [Palabra de activación («Hey Muse»)](#palabra-de-activación-hey-muse)
- [Batería](#batería)
- [La pantalla](#la-pantalla)
- [Qué significan los ojos](#qué-significan-los-ojos)
- [Cosas que conviene saber](#cosas-que-conviene-saber)
- [Licencia](#licencia)

## Inicio rápido

Necesitas tu propia cuenta de Muse y tu propio token del SDK ([detalles](#antes-de-empezar-tu-propio-token)).

1. Comprueba que tu placa es la **ESP32-S3-LCD-1.54, la versión sin pantalla táctil** ([Qué placa](#qué-es-esto)).
2. Descarga los archivos del firmware desde la página de **Releases** de este repositorio ([Descargas](#descargas)).
3. Graba la placa: primera instalación con `muse-gadget-waveshare-lcd154-full.bin` en 0x0. Esto borra toda la memoria flash ([Grabar la imagen en la placa](#grabar-la-imagen-en-la-placa)).
4. Abre [gadgets.muse.ai/install](https://gadgets.muse.ai/install) y usa **"Send token to gadget"**. No pulses nunca "Connect & install" ([tu propio token](#antes-de-empezar-tu-propio-token)).
5. Empareja la placa desde la app de Muse ([tu propio token](#antes-de-empezar-tu-propio-token)).

## Qué es esto

Este repositorio es un **parche**, no una copia (fork) del SDK. Añade al SDK Muse Gadget de Meta:

- Un perfil de placa para la Waveshare ESP32-S3-LCD-1.54 (pantalla ST7789 de 240×240, 16 MB de flash, 8 MB de PSRAM, USB nativo).
- Un **avatar original**: dos ojos grandes en cian claro (`#7df0ff`) con un brillo blanco y un resplandor suave, sobre fondo negro puro, dibujados con código original (`muse_pixel.c`). Sustituye al avatar Jollybot de Meta, que no está cubierto por la licencia Apache y no se incluye aquí.
- Llamadas de voz en directo activadas (`CONFIG_MUSE_REALTIME_VOICE`, que el SDK marca como experimental).
- Actualizaciones por aire (OTA) desactivadas en este perfil.

El parche es un único commit sobre el commit `1cece7c328c8d0f56af1fad9901003b60bbe4ba1` del SDK. También se aplica sobre el siguiente commit (`b364dcb6`).

**Qué placa.** Esto es para la **ESP32-S3-LCD-1.54, la versión sin pantalla táctil**. Mira el modelo impreso en tu placa: Waveshare también fabrica la ESP32-S3-Touch-LCD-1.54, que se diferencia en la pantalla táctil y tiene su propio firmware de fábrica ([documentación de Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54)). Este parche no se ha probado en la versión táctil.

## Estado

| Probado en la placa real                                                                                       | Sin probar            |
| -------------------------------------------------------------------------------------------------------------- | ---------------------- |
| Emparejamiento, Wi-Fi, token                                                                                   | Despertar tras apagar  |
| Respuestas de texto de Muse                                                                                    | Tecla PWR              |
| Llamadas de voz en directo                                                                                     |                         |
| Estados del avatar                                                                                             |                         |
| Nivel de batería (aproximado, sin calibrar; [detalles](#batería))                                             |                         |
| Palabra de activación («Hey Muse»)                                                                             |                         |
| Tecla PLUS (abre el menú y baja por las opciones)                                                              |                         |
| Primera instalación completa desde la imagen única (borrado, escritura, token, emparejamiento, llamada de voz) |                         |

## Descargas

Los archivos del firmware están en la página de **Releases** de este repositorio, no en el repositorio en sí. Cada release trae 4 archivos `.bin`: con y sin la [palabra de activación](#palabra-de-activación-hey-muse) (apagada por defecto en los dos, también en los que la llevan compilada). Se compilaron con ESP-IDF v6.0.3.

| Archivo                                          | Para qué sirve                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `muse-gadget-waveshare-lcd154-full.bin`           | Primera instalación, sin palabra de activación: toda la memoria flash en un solo archivo, que se escribe en 0x0 |
| `muse-gadget.bin`                                 | Actualizar, sin palabra de activación: solo la aplicación, que se escribe en 0x20000 |
| `muse-gadget-waveshare-lcd154-wakeword-full.bin`  | Primera instalación, con palabra de activación: toda la memoria flash en un solo archivo, que se escribe en 0x0 |
| `muse-gadget-wakeword.bin`                        | Actualizar, con palabra de activación: solo la aplicación, que se escribe en 0x20000 |
| `SHA256.txt`                                      | Para comprobar los cuatro archivos anteriores                                       |

## Antes de empezar: tu propio token

Necesitas tu propia cuenta de Muse. Muse no está disponible en todos los países.

Cada usuario necesita su propio token del SDK, que se obtiene en [gadgets.muse.ai](https://gadgets.muse.ai). Es personal: no lo compartas nunca, no lo subas nunca a un repositorio y no lo pegues nunca en una incidencia (issue).

El orden importa: el token se envía a la placa **después** de grabar el firmware.

1. Graba el firmware (consulta [Grabar la imagen en la placa](#grabar-la-imagen-en-la-placa)).
2. Abre [gadgets.muse.ai/install](https://gadgets.muse.ai/install) en Chrome o Edge en un ordenador de escritorio (el instalador web del SDK pide uno de los dos; el autor usó Chrome) y usa **"Send token to gadget"**.
3. Empareja la placa desde la app de Muse. Activa en la app la opción "community devices" (dispositivos de la comunidad) si no ves el gadget.

- **No pulses nunca "Connect & install"** en esa página: graba el firmware predeterminado de Meta y sobrescribe este.
- Si tu token ya está en la web, no hace falta generar otro: vuelve a enviar el mismo token a la placa después de cada borrado completo.

## Qué cambia el parche

<details>
<summary>Archivos que el parche añade y cambia</summary>

Tres archivos nuevos:

- `esp32/components/muse/boards/board_waveshare_s3_lcd154.c`
- `esp32/devices/sdkconfig.muse-waveshare-s3-lcd154`
- `esp32/components/muse/avatar/muse_pixel.c`

Seis archivos del SDK de Meta, con los avisos de cambio que exige Apache-2.0:

`Kconfig`, `CMakeLists.txt`, `idf_component.yml`, `board.sh`, `ports.py`, `avatar.py`.

La compilación del SDK usa `muse_pixel.c` en lugar de su avatar predeterminado (el Jollybot) siempre que ese archivo existe. Por eso **cualquier placa con la interfaz de Muse que compiles desde este árbol** tendrá los ojos, no solo esta. Para recuperar el Jollybot, borra `esp32/components/muse/avatar/muse_pixel.c` y vuelve a compilar.

</details>

## Compilar

<details>
<summary>Compilarlo tú mismo (ESP-IDF v6.0.3)</summary>

Necesita ESP-IDF v6.0.3.

```
git clone https://github.com/meta/muse-gadget-sdk
cd muse-gadget-sdk
git checkout 1cece7c328c8d0f56af1fad9901003b60bbe4ba1
git am /path/to/ojos-waveshare-lcd154.patch
```

Después, desde una terminal de ESP-IDF v6.0.3 (PowerShell o CMD):

```
cd esp32
idf.py -B build-muse-lcd154 "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-lcd154/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd154" build
```

La compilación deja estos archivos sueltos en `build-muse-lcd154`: `bootloader/bootloader.bin`, `partition_table/partition-table.bin`, `ota_data_initial.bin` y `muse-gadget.bin` (la aplicación).

Para una primera instalación puedes unirlos en una sola imagen que se escribe en 0x0. Desde dentro de `build-muse-lcd154`:

```
python -m esptool --chip esp32s3 merge-bin --flash-mode dio --flash-size 16MB --flash-freq 80m -o muse-gadget-waveshare-lcd154-full.bin 0x0 bootloader/bootloader.bin 0x10000 partition_table/partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 muse-gadget.bin
```

Los archivos publicados ya incluyen esta imagen, hecha de esta manera.

</details>

## Grabar la imagen en la placa

[Descarga muse-gadget-waveshare-lcd154-full.bin desde la última release](https://github.com/latiddo/muse-gadget-waveshare-lcd154/releases/latest).

### Opción A: desde el navegador (esptool-js)

Para la primera instalación, sin instalar nada. **Probado con esptool-js en Chrome.**

1. Abre [esptool-js](https://espressif.github.io/esptool-js/) en Chrome (no en Safari).
2. Conecta solo la Waveshare, por su puerto USB nativo.
3. Pulsa **Connect** y elige el puerto de la placa.
4. En **Baudrate**, elige **460800**.
5. Marca la casilla **Erase all** de la sección Program, antes de pulsar Program: borra la memoria flash y graba en la misma acción. **Esto elimina tu Wi-Fi y tu emparejamiento.**
6. En **Flash Address**, pon `0x0`.
7. Elige el archivo `muse-gadget-waveshare-lcd154-full.bin`.
8. Pulsa **Program** y espera a que termine.
9. Pulsa **Disconnect** y vuelve a conectar el cable USB para que la placa arranque.

**Cierra la pestaña de esptool-js antes de enviar el token** desde [gadgets.muse.ai/install](https://gadgets.muse.ai/install): mientras esté abierta, puede mantener ocupado el puerto serie.

Para comprobar los archivos con `SHA256.txt` antes de borrar, mira los comandos de la opción B.

### Opción B: desde la terminal (esptool)

Conecta solo esta placa, por su puerto USB nativo.

Necesitas esptool: `pip install esptool` (requiere Python 3.10 o superior; consulta la [guía de instalación de Espressif](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/installation.html)). Los comandos de abajo se probaron con esptool 5.7.0.

Ejecuta los comandos desde la carpeta que contiene el archivo, o usa la ruta completa hasta él.

Antes de borrar, comprueba los archivos con `SHA256.txt`.

<details>
<summary>Comandos de comprobación para Linux, macOS y Windows</summary>

Linux:

```
sha256sum -c SHA256.txt
```

macOS:

```
shasum -a 256 -c SHA256.txt
```

Windows (PowerShell):

```
Get-Content SHA256.txt | ForEach-Object { $h,$f = $_ -split ' \*'; if ((Get-FileHash -Algorithm SHA256 $f).Hash -eq $h) { "$f OK" } else { "$f FAILED" } }
```

Windows (CMD): `certutil -hashfile muse-gadget-waveshare-lcd154-full.bin SHA256`, y compara el resultado con la línea de ese archivo en `SHA256.txt`.

</details>

**Primera instalación:** un solo archivo, `muse-gadget-waveshare-lcd154-full.bin`, que se escribe en 0x0. Une el bootloader, la tabla de particiones, los datos ota y la aplicación. **Esto borra toda la memoria flash, así que elimina tu Wi-Fi y tu emparejamiento.**

```
python -m esptool --chip esp32s3 -p COMx erase-flash
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x0 muse-gadget-waveshare-lcd154-full.bin
```

`erase-flash` reinicia la placa un instante con la memoria flash vacía. Es normal.

Mientras escribe, esptool puede mostrar `SHA digest in image updated`. Es normal si esta comprobación termina con `Verification successful (digest matched)`:

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset verify-flash 0x0 muse-gadget-waveshare-lcd154-full.bin
```

**Actualización:** solo la aplicación, `muse-gadget.bin`, en 0x20000. Conserva tu Wi-Fi, tu token y tu emparejamiento. No borres la memoria flash para actualizar.

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x20000 muse-gadget.bin
```

Con `--after no-reset` la placa se queda parada cuando termina la escritura: pulsa RESET o vuelve a conectar el cable USB para arrancarla.

<details>
<summary>Si esptool no consigue conectar</summary>

- Comprueba el puerto. En Windows, abre el Administrador de dispositivos, desconecta la placa y vuelve a conectarla: el puerto COM que desaparece y vuelve es el de la placa. En Linux, ejecuta `ls /dev/tty*` con la placa desconectada y otra vez con ella conectada; en macOS, haz lo mismo con `ls /dev/cu.*`. La entrada nueva es el puerto que debes usar en lugar de `COMx` ([guía de conexión serie de Espressif](https://docs.espressif.com/projects/esp-idf/en/v6.0.3/esp32s3/get-started/establish-serial-connection.html)).
- Entra a mano en el modo de descarga: la documentación de Waveshare dice que hay que mantener pulsado BOOT y reiniciar la alimentación de la placa ([página de Waveshare sobre grabar el firmware](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Firmware-Flashing)).

</details>

## Uso

| Acción                   | Resultado                                                                                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Una pulsación en BOOT    | Inicia o termina una llamada de voz en directo                                                                                                                           |
| Mantener pulsado BOOT    | Graba una nota de voz mientras lo mantienes pulsado (un contador de segundos la acompaña); al soltar se envía, y la respuesta llega abajo como texto/subtítulos, sin voz |
| PLUS                     | Abre el menú; cada pulsación baja a la opción siguiente                                                                                                                  |
| BOOT con el menú abierto | Elige la opción resaltada (por ejemplo, activar «Wake word»)                                                                                                             |

Mientras Muse habla, el micrófono está cerrado (no hay cancelación de eco).

## Palabra de activación («Hey Muse»)

Opcional: la placa funciona por completo sin ella. Viene **apagada de fábrica**, y solo se activa desde el propio dispositivo — no hay ningún comando remoto para encenderla, así que nadie puede hacerlo a distancia.

**Cómo se usa:** di «Hey Muse» y sigue hablando **en la misma frase**, sin pausa larga entre la palabra y lo que quieras decir. La escucha solo empieza a grabar el habla que viene después de la palabra; si tarda demasiado en llegar, la detección se descarta sin enviar nada.

**Activarla:** pulsa PLUS para abrir el menú, sigue pulsando PLUS hasta resaltar la opción de palabra de activación («Wake word») y pulsa BOOT para elegirla. (En placas con pantalla táctil y menú completo, esa misma opción está dentro de Sonido: Sonido > Wake word.) El comando de serie `>wake.on` también existe, pero es solo una opción de desarrollo para pruebas por terminal, no la forma normal de encenderla.

**Ganancia de micro.** El firmware trae 30 dB de ganancia por defecto. Si «Hey Muse» no se detecta bien, súbela desde el menú del dispositivo (Ajustes → ganancia de micro); 36 dB funcionó bien en las pruebas.

**Aviso de batería.** Mientras la escucha está activa, el micrófono y los códecs quedan encendidos: esta placa no los descansa cuando la pantalla duerme, así que la autonomía con batería baja mucho con la wake word activada.

**Compilarla tú mismo:** aplica los tres parches en este orden (el de placa y luego este) y añade el overlay `devices/sdkconfig.muse-wakeword` a la compilación (con `tools/muse/board.sh` del SDK esto es lo que hace su variable `MUSE_WAKEWORD=1`; sin él, añádelo a mano, como abajo):

```
git am /path/to/ojos-waveshare-lcd154.patch
git am /path/to/ojos-wakeword-llamada.patch
```

```
idf.py -B build-muse-lcd154-wakeword "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-lcd154-wakeword/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd154;devices/sdkconfig.muse-wakeword" build
```

Las licencias de lo que trae la wake word (ExecuTorch, ESP-NN, el frontend de TensorFlow Lite Micro y el modelo) están en la [sección 8 de THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md#8-the-wake-word-hey-muse-when-built-with-muse_wakeword1).

## Batería

El parche lee la batería: el nivel por ADC en el pin GPIO1 (`BAT_ADC`), el pin GPIO2 (`BAT_EN`) que mantiene la alimentación de la batería, y el estado de carga por el pin GPIO3 (`CHG_STAT`). Son los mismos pines que indica la [documentación de Waveshare para esta placa](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54), en su tabla de pines.

**Es un indicador aproximado y sin calibrar.** La tensión se convierte a porcentaje con una curva típica de una sola celda de Li-ion (de 3,0 V vacía a 4,2 V llena), no medida en esta placa ni en esta celda en concreto. Los extremos (0 % y 100 %) y la detección de que hay carga son orientativos, no una medida exacta. Este parche no es un proyecto oficial de Waveshare ni de Meta.

## La pantalla

<p align="center">
  <img src="docs/images/waveshare-muse-front.jpg" alt="Vista frontal de la placa en una carcasa blanca: la pantalla muestra los dos ojos, la palabra Ready arriba y Call ended abajo" width="640">
</p>

Vista frontal de la pantalla de 240×240 con el avatar. El texto de arriba dice "Ready" y el pie de abajo dice "Call ended".

## Qué significan los ojos

El avatar son dos ojos sobre fondo negro. Su forma, su color y su movimiento muestran lo que está haciendo la placa.

![Los ojos en nueve estados: idle, listening, thinking, working, speaking, error, asleep, powering off y happy](docs/images/eyes-states.svg)

La imagen congela cada pose en un instante; en la pantalla los ojos se mueven de una pose a otra, parpadean y miran a su alrededor. Los colores son los de `muse_pixel.c`: cian `#7df0ff`, verde azulado tenue `#4fa9bd` (dormido y apagándose) y rojo `#ff6b6b`.

| Estado | Qué se ve | Cuándo aparece |
|---|---|---|
| Reposo (Idle) | Ojos cian altos que parpadean cada pocos segundos. Tras unos 4 segundos en este estado, la mirada empieza a vagar. | No pasa nada, o hay una llamada en directo lista y esperándote. |
| Dormido (Asleep) | Dos líneas finas y tenues que suben y bajan ligeramente. | Tras 45 segundos de reposo, y durante los primeros 0,9 segundos del estado de arranque. |
| Escuchando (Listening) | Ojos más anchos y más redondeados. El resplandor y la altura siguen a tu voz. | Mientras mantienes pulsado BOOT para grabar una nota de voz, y mientras una llamada en directo te escucha. |
| Pensando (Thinking) | Los ojos miran hacia arriba a un lado y luego al otro, uno más estrecho que el otro. | Después de que termines de hablar, mientras Muse prepara su respuesta. |
| Trabajando (Working) | Ojos entrecerrados que recorren la pantalla de un lado a otro. | En una llamada en directo, cuando no suena nada y Muse todavía tiene trabajo abierto. |
| Hablando (Speaking) | Cuadrados suaves que rebotan y se estiran con la voz. | Mientras suena el audio de la respuesta de Muse. |
| Error | Dos cruces rojas, que tiemblan durante los primeros 0,6 segundos. | Por ejemplo, cuando el audio no arranca (la pantalla dice "Audio didn't start"). |
| Apagándose (Powering off) | Los ojos se cierran, se reducen a dos puntos y se atenúan. | Cuando la placa se apaga (el texto dice "Goodbye!"). |
| Contento (Happy) | Dos arcos cian (^ ^) que dan un saltito. | Brevemente, al final de un turno de nota de voz, cuando Muse ha terminado su respuesta. La interfaz del SDK también lo reproduce al tocar la pantalla; esta placa no tiene pantalla táctil. |

## Cosas que conviene saber

- El emparejamiento, el Wi-Fi y el chat pasan todos por los servidores de Meta. Si la placa muestra "Can't reach Muse" y la app funciona, envía un mensaje a Muse desde la app: puede que la máquina virtual estuviera dormida.
- Los registros (logs) contienen el nombre de tu Wi-Fi y el id de tu máquina virtual (VM). Bórralos antes de publicarlos en cualquier sitio.
- Mantener pulsado BOOT 5 segundos **no** borra el emparejamiento. Para borrar el emparejamiento, abre el menú con PLUS, baja con PLUS hasta «Reset pairing» y pulsa BOOT para elegirla.
- Mientras "community devices" esté activado en la app de Muse, un gadget emparejado tiene acceso completo a tu agente de Muse. Empareja solo firmware que hayas compilado tú o en el que confíes.

## Licencia

El código añadido aquí es **Apache-2.0** (consulta [LICENSE](LICENSE)). El SDK también es Apache-2.0, salvo el avatar Jollybot de Meta, que no se incluye. Los binarios del firmware incluyen componentes de terceros: consulta [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) y la carpeta `licenses/`.

No se ofrece soporte. Úsalo bajo tu propia responsabilidad.

(Original en inglés: *The code added here is **Apache-2.0** (see [LICENSE](LICENSE)). The SDK is Apache-2.0 too, except Meta's Jollybot avatar, which is not included. The firmware binaries bundle third-party components: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` folder. No support is offered. Use at your own risk.*)
