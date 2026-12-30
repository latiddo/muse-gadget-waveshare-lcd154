Leer en español: [README.md](README.md)

<div align="center">

<img src="docs/images/waveshare-muse.jpg" alt="The Waveshare ESP32-S3-LCD-1.54 in a white case, seen at an angle, with two eyes drawn on its screen" width="640">

<sub>Board shown in a case.</sub>

# muse-gadget-waveshare-lcd154

Unofficial community patch that lets the **Waveshare ESP32-S3-LCD-1.54** (non-touch version) run [Muse Gadgets](https://github.com/meta/muse-gadget-sdk), Meta's open-source SDK for connecting your own hardware to Muse.

Video (Spanish): [Muse de Meta en una placa de 16 $: Waveshare ESP32-S3 por dentro y paso a paso](https://www.youtube.com/watch?v=rJ5ytd2dvpA)

![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)
![Board: Waveshare ESP32-S3-LCD-1.54](https://img.shields.io/badge/board-Waveshare%20ESP32--S3--LCD--1.54-informational)
![ESP-IDF v6.0.3](https://img.shields.io/badge/ESP--IDF-v6.0.3-red)

**Unofficial, and not affiliated with Meta, Muse or Waveshare.**

</div>

> **Not official.** This project is not made, endorsed or supported by Meta, Muse or Waveshare. Names are used only to say what the patch works with.
> **Personal, non-commercial use only**, under the [Gadget SDK Terms](https://gadgets.muse.ai/sdk-terms).

## Contents

- [Quick start](#quick-start)
- [What this is](#what-this-is)
- [Status](#status)
- [Downloads](#downloads)
- [Before you start: your own token](#before-you-start-your-own-token)
- [What the patch changes](#what-the-patch-changes)
- [Build](#build)
- [Flash the image](#flash-the-image)
  - [Option A: from the browser (esptool-js)](#option-a-from-the-browser-esptool-js)
  - [Option B: from the terminal (esptool)](#option-b-from-the-terminal-esptool)
- [Using it](#using-it)
- [The "Hey Muse" wake word](#the-hey-muse-wake-word)
- [Battery](#battery)
- [The screen](#the-screen)
- [What the eyes mean](#what-the-eyes-mean)
- [Things to know](#things-to-know)
- [License](#license)

## Quick start

You need your own Muse account and your own SDK token ([details](#before-you-start-your-own-token)).

1. Check that your board is the **ESP32-S3-LCD-1.54, the version without touch** ([Which board](#what-this-is)).
2. Download the firmware files from the **Releases** page of this repository ([Downloads](#downloads)).
3. Flash the board: first install with `muse-gadget-waveshare-lcd154-full.bin` at 0x0. This erases the whole flash ([Flash the image](#flash-the-image)).
4. Open [gadgets.muse.ai/install](https://gadgets.muse.ai/install) and use **"Send token to gadget"**. Never press "Connect & install" ([your own token](#before-you-start-your-own-token)).
5. Pair the board from the Muse app ([your own token](#before-you-start-your-own-token)).

## What this is

This repository is a **patch**, not a fork of the SDK. It adds to Meta's Muse Gadget SDK:

- A board profile for the Waveshare ESP32-S3-LCD-1.54 (ST7789 240×240 screen, 16 MB flash, 8 MB PSRAM, native USB).
- An **original avatar**: two large eyes in light cyan (`#7df0ff`) with a white catch-light and a soft glow, on a pure black background, drawn with original code (`muse_pixel.c`). It replaces Meta's Jollybot avatar, which is not covered by the Apache license and is not included here.
- Live voice calls turned on (`CONFIG_MUSE_REALTIME_VOICE`, which the SDK marks as experimental).
- Over-the-air updates turned off in this profile.

The patch is a single commit on top of SDK commit `1cece7c328c8d0f56af1fad9901003b60bbe4ba1`. It also applies on the next commit (`b364dcb6`).

**Which board.** This is for the **ESP32-S3-LCD-1.54, the version without touch**. Check the model printed on your board: Waveshare also makes the ESP32-S3-Touch-LCD-1.54, which differs in the touch screen and has its own factory firmware ([Waveshare documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54)). This patch has not been tried on the touch version.

## Status

| Tested on the real board                                                            | Not tested             |
| ----------------------------------------------------------------------------------- | ----------------------- |
| Pairing, Wi-Fi, token                                                               | Waking from power-off   |
| Text replies from Muse                                                              | PWR key                 |
| Live voice calls                                                                    |                          |
| Avatar states                                                                       |                          |
| Battery level (approximate, uncalibrated; [details](#battery))                      |                          |
| Wake word ("Hey Muse")                                                               |                          |
| PLUS key (opens the menu and moves down the options)                                 |                          |
| First full install from the single image (erase, write, token, pairing, voice call) |                          |

## Downloads

The firmware files are on the **Releases** page of this repository, not in the repository itself. Each release has 4 `.bin` files: with and without the [wake word](#the-hey-muse-wake-word) (off by default in both, even the ones built with it in). Built with ESP-IDF v6.0.3.

| File                                             | What it is for                                              |
| ------------------------------------------------- | ------------------------------------------------------------ |
| `muse-gadget-waveshare-lcd154-full.bin`           | First install, without the wake word: the whole flash in one file, written at 0x0 |
| `muse-gadget.bin`                                 | Updating, without the wake word: only the app, written at 0x20000 |
| `muse-gadget-waveshare-lcd154-wakeword-full.bin`  | First install, with the wake word: the whole flash in one file, written at 0x0 |
| `muse-gadget-wakeword.bin`                        | Updating, with the wake word: only the app, written at 0x20000 |
| `SHA256.txt`                                      | Checking the four files above                                |

## Before you start: your own token

Requires your own Muse account. Muse is not available in every country.

Every user needs their own SDK token from [gadgets.muse.ai](https://gadgets.muse.ai). It is personal: never share it, never commit it, never paste it in an issue.

The order matters: the token is sent to the board **after** the firmware is flashed.

1. Flash the firmware (see [Flash the image](#flash-the-image)).
2. Open [gadgets.muse.ai/install](https://gadgets.muse.ai/install) in Chrome or Edge on a desktop computer (the SDK's web installer asks for one of them; the author used Chrome) and use **"Send token to gadget"**.
3. Pair the board from the Muse app. Turn on the community devices option in the app if you don't see the gadget.

- **Never press "Connect & install"** on that page: it flashes Meta's default firmware and overwrites this one.
- If your token is already on the website, you don't need to generate another one: send the same token to the board again after every full erase.

## What the patch changes

<details>
<summary>Files the patch adds and changes</summary>

Three new files:

- `esp32/components/muse/boards/board_waveshare_s3_lcd154.c`
- `esp32/devices/sdkconfig.muse-waveshare-s3-lcd154`
- `esp32/components/muse/avatar/muse_pixel.c`

Six files from Meta's SDK, with the change notices Apache-2.0 requires:

`Kconfig`, `CMakeLists.txt`, `idf_component.yml`, `board.sh`, `ports.py`, `avatar.py`.

The SDK's build uses `muse_pixel.c` instead of its default avatar (the Jollybot) whenever the file exists. So **every board with the Muse UI that you build from this tree** gets the eyes, not only this one. To get the Jollybot back, delete `esp32/components/muse/avatar/muse_pixel.c` and build again.

</details>

## Build

<details>
<summary>Build it yourself (ESP-IDF v6.0.3)</summary>

Needs ESP-IDF v6.0.3.

```
git clone https://github.com/meta/muse-gadget-sdk
cd muse-gadget-sdk
git checkout 1cece7c328c8d0f56af1fad9901003b60bbe4ba1
git am /path/to/ojos-waveshare-lcd154.patch
```

Then, from an ESP-IDF v6.0.3 terminal (PowerShell or CMD):

```
cd esp32
idf.py -B build-muse-lcd154 "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-lcd154/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd154" build
```

The build leaves these loose files in `build-muse-lcd154`: `bootloader/bootloader.bin`, `partition_table/partition-table.bin`, `ota_data_initial.bin` and `muse-gadget.bin` (the app).

For a first install you can join them into a single image to write at 0x0. From inside `build-muse-lcd154`:

```
python -m esptool --chip esp32s3 merge-bin --flash-mode dio --flash-size 16MB --flash-freq 80m -o muse-gadget-waveshare-lcd154-full.bin 0x0 bootloader/bootloader.bin 0x10000 partition_table/partition-table.bin 0x1d000 ota_data_initial.bin 0x20000 muse-gadget.bin
```

The published files already include this image, made this way.

</details>

## Flash the image

[Download muse-gadget-waveshare-lcd154-full.bin from the latest release](https://github.com/latiddo/muse-gadget-waveshare-lcd154/releases/latest).

### Option A: from the browser (esptool-js)

For the first install, with nothing to install. **Tested with esptool-js in Chrome.**

1. Open [esptool-js](https://espressif.github.io/esptool-js/) in Chrome (not Safari).
2. Connect only the Waveshare, over its native USB port.
3. Press **Connect** and pick the board's port.
4. In **Baudrate**, choose **460800**.
5. Tick the **Erase all** checkbox in the Program section, before pressing Program: it erases the flash and writes in the same action. **This deletes your Wi-Fi and your pairing.**
6. In **Flash Address**, enter `0x0`.
7. Choose the file `muse-gadget-waveshare-lcd154-full.bin`.
8. Press **Program** and wait for it to finish.
9. Press **Disconnect** and unplug and replug the USB cable so the board starts.

**Close the esptool-js tab before sending the token** from [gadgets.muse.ai/install](https://gadgets.muse.ai/install): while it is open, it may keep the serial port busy.

To check the files against `SHA256.txt` before erasing, see the commands in option B.

### Option B: from the terminal (esptool)

Connect only this board, over its native USB port.

You need esptool: `pip install esptool` (it needs Python 3.10 or newer; see [Espressif's installation guide](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/installation.html)). The commands below were tested with esptool 5.7.0.

Run the commands from the folder that holds the file, or use the full path to it.

Before erasing, check the files against `SHA256.txt`.

<details>
<summary>Checksum commands for Linux, macOS and Windows</summary>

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

Windows (CMD): `certutil -hashfile muse-gadget-waveshare-lcd154-full.bin SHA256`, and compare the result with that file's line in `SHA256.txt`.

</details>

**First install:** one file, `muse-gadget-waveshare-lcd154-full.bin`, written at 0x0. It joins the bootloader, the partition table, the ota data and the app. **This erases the whole flash, so it deletes your Wi-Fi and your pairing.**

```
python -m esptool --chip esp32s3 -p COMx erase-flash
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x0 muse-gadget-waveshare-lcd154-full.bin
```

`erase-flash` restarts the board for an instant with an empty flash. That is normal.

While writing, esptool may print `SHA digest in image updated`. That is normal if this check ends with `Verification successful (digest matched)`:

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset verify-flash 0x0 muse-gadget-waveshare-lcd154-full.bin
```

**Update:** only the app, `muse-gadget.bin`, at 0x20000. It keeps your Wi-Fi, token and pairing. Do not erase the flash for an update.

```
python -m esptool --chip esp32s3 -p COMx -b 460800 --before default-reset --after no-reset write-flash --flash-mode dio --flash-size keep --flash-freq 80m 0x20000 muse-gadget.bin
```

With `--after no-reset` the board stays stopped when the write ends: press RESET or reconnect the USB cable to start it.

<details>
<summary>If esptool cannot connect</summary>

- Check the port. On Windows, open Device Manager, unplug the board and plug it back in: the COM port that disappears and comes back is the board's. On Linux, run `ls /dev/tty*` with the board unplugged and again plugged in; on macOS, do the same with `ls /dev/cu.*`. The new entry is the port to use instead of `COMx` ([Espressif's serial connection guide](https://docs.espressif.com/projects/esp-idf/en/v6.0.3/esp32s3/get-started/establish-serial-connection.html)).
- Enter download mode by hand: Waveshare's documentation says to hold down BOOT and power cycle the board ([Waveshare firmware flashing page](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54/Firmware-Flashing)).

</details>

## Using it

| Action                  | Result                                                                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One tap on BOOT         | Starts or ends a live voice call                                                                                                                        |
| Hold BOOT               | Records a voice note while it's held (a seconds counter goes with it); letting go sends it, and the reply arrives below as text/captions, with no voice |
| PLUS                    | Opens the menu; each press moves down to the next option                                                                                                |
| BOOT with the menu open | Picks the highlighted option (for example, turning on "Wake word")                                                                                      |

While Muse is talking, the microphone is closed (no echo cancellation).

## The "Hey Muse" wake word

Optional: the board works fully without it. It ships **off**, and only turns on from the device itself — there is no remote command to turn it on, so no one can do that from a distance.

**How to use it:** say "Hey Muse" and keep talking **in the same breath**, with no long pause between the word and what you want to say. Listening only starts recording the speech that comes after the word; if it takes too long to arrive, the detection is dropped without sending anything.

**Turning it on:** press PLUS to open the menu, keep pressing PLUS until the wake-word option ("Wake word") is highlighted, and press BOOT to pick it. (On boards with a touch screen and the full menu, that same option sits inside Sound: Sound > Wake word.) The serial command `>wake.on` also exists, but it is only a development option for testing over a terminal, not the normal way to turn it on.

**Microphone gain.** The firmware ships with 30 dB of gain by default. If "Hey Muse" isn't detected well, raise it from the device's menu (Settings → microphone gain); 36 dB worked well in testing.

**Battery warning.** While listening is on, the microphone and codecs stay powered: this board doesn't rest them when its screen sleeps, so battery life is much shorter with the wake word on.

**Building it yourself:** apply the three patches in this order (the board one, then this one) and add the `devices/sdkconfig.muse-wakeword` overlay to the build (with the SDK's `tools/muse/board.sh` that's what its `MUSE_WAKEWORD=1` variable does; without it, add it by hand, as below):

```
git am /path/to/ojos-waveshare-lcd154.patch
git am /path/to/ojos-wakeword-llamada.patch
```

```
idf.py -B build-muse-lcd154-wakeword "-DIDF_TARGET=esp32s3" "-DSDKCONFIG=build-muse-lcd154-wakeword/sdkconfig" "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;devices/sdkconfig.muse;devices/sdkconfig.muse-waveshare-s3-lcd154;devices/sdkconfig.muse-wakeword" build
```

Licences for what the wake word brings in (ExecuTorch, ESP-NN, TensorFlow Lite Micro's microfrontend and the model) are in [section 8 of THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md#8-the-wake-word-hey-muse-when-built-with-muse_wakeword1).

## Battery

The patch reads the battery: the level by ADC on pin GPIO1 (`BAT_ADC`), pin GPIO2 (`BAT_EN`) which keeps the battery powered, and the charge status on pin GPIO3 (`CHG_STAT`). Those are the same pins [Waveshare's own documentation for this board](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.54) gives, in its pinout table.

**This is an approximate, uncalibrated indicator.** The voltage is converted to a percentage with a typical single-cell Li-ion curve (3.0 V empty to 4.2 V full), not measured on this board or this particular cell. The extremes (0% and 100%) and detecting that it is charging are indicative, not an exact measurement. This patch is not an official Waveshare or Meta project.

## The screen

<p align="center">
  <img src="docs/images/waveshare-muse-front.jpg" alt="Front view of the board in a white case: the screen shows the two eyes, the word Ready at the top and Call ended at the bottom" width="640">
</p>

Front view of the 240×240 screen with the avatar. The text at the top reads "Ready" and the caption at the bottom reads "Call ended".

## What the eyes mean

The avatar is two eyes on a black background. Their shape, colour and movement show what the board is doing.

![The eyes in nine states: idle, listening, thinking, working, speaking, error, asleep, powering off and happy](docs/images/eyes-states.svg)

The picture freezes each pose at one moment; on the screen the eyes move between poses, blink and look around. The colours are the ones in `muse_pixel.c`: cyan `#7df0ff`, dim teal `#4fa9bd` (asleep and powering off) and red `#ff6b6b`.

| State | What you see | When it appears |
|---|---|---|
| Idle | Tall cyan eyes that blink every few seconds. After about 4 seconds in this state the gaze starts to wander. | Nothing is going on, or a live call is ready and waiting for you. |
| Asleep | Two thin, dim lines that drift slightly up and down. | After 45 seconds of idle, and during the first 0.9 seconds of the boot state. |
| Listening | Wider, rounder eyes. The glow and the height follow your voice. | While you hold BOOT to record a voice note, and while a live call is listening to you. |
| Thinking | The eyes look up to one side, then the other, one eye narrower than the other. | After you finish speaking, while Muse prepares its reply. |
| Working | Half-lidded eyes that scan from side to side. | In a live call, when nothing is playing and Muse still has work open. |
| Speaking | Soft squares that bounce and stretch with the voice. | While Muse's reply audio plays. |
| Error | Two red crosses, shaking for the first 0.6 seconds. | For example when the audio does not start (the screen says "Audio didn't start"). |
| Powering off | The eyes close, shrink to two dots and dim. | When the board powers off (the caption says "Goodbye!"). |
| Happy | Two cyan arcs (^ ^) that hop. | Briefly, at the end of a voice-note turn, once Muse's reply is done. The SDK's interface also plays it when the screen is tapped; this board has no touch screen. |

## Things to know

- Pairing, Wi-Fi and chat all go through Meta's servers. If the board shows "Can't reach Muse" and the app works, send Muse a message from the app: the virtual machine may have been asleep.
- Logs contain your Wi-Fi name and your VM id. Remove them before posting anywhere.
- Holding the BOOT key for 5 seconds does **not** erase the pairing. To erase the pairing, open the menu with PLUS, move down with PLUS to "Reset pairing" and press BOOT to pick it.
- While "community devices" is on in the Muse app, a paired gadget has full access to your Muse agent. Only pair firmware you built or trust.

## License

The code added here is **Apache-2.0** (see [LICENSE](LICENSE)). The SDK is Apache-2.0 too, except Meta's Jollybot avatar, which is not included. The firmware binaries bundle third-party components: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the `licenses/` folder.

No support is offered. Use at your own risk.
