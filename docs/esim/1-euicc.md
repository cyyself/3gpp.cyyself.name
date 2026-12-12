# 1. Build an eUICC

**Goal:** an ESP32 board that a computer sees as an [eUICC](../wiki/glossary.md#euicc), ready for profiles.

This chapter follows [esp32-euicc](https://github.com/cyyself/esp32-euicc)'s documentation, which has every detail: [hardware](https://github.com/cyyself/esp32-euicc/blob/master/docs/hardware.md), [building](https://github.com/cyyself/esp32-euicc/blob/master/docs/building.md) and [usage](https://github.com/cyyself/esp32-euicc/blob/master/docs/usage.md).

```mermaid
flowchart LR
    PC["Computer, lpac"] -- "USB card reader<br>ESP32-S3 only" --> B["ESP32 board<br>esp32-euicc"]
    N["NekokoLPA2<br>on a phone"] -. "Bluetooth" .- B
    PW["USB power"] --> B
    B -- "RST, CLK, I/O, GND" --> X["SIM extender"]
    X --> T["Phone's SIM tray"]
```

## Build and flash the firmware

You need [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) v6.1 in `~/esp-idf-v6.1`, and Rust for ESP32 from [espup](https://github.com/esp-rs/espup). esp32-euicc's [building guide](https://github.com/cyyself/esp32-euicc/blob/master/docs/building.md) shows how to install both. Then connect the board: on the ESP32-S3, by its port labeled **UART**; on the ESP32-C6, by its port labeled **USB**. Build and flash it:

=== "ESP32-S3"

    ```sh
    git clone https://github.com/cyyself/esp32-euicc
    cd esp32-euicc/firmware/esp32s3
    . ../env.sh
    cargo build --release
    ../mkimage.sh
    cd ../..
    tools/flash_euicc.py -p /dev/ttyUSB0
    ```

=== "ESP32-C6"

    ```sh
    git clone https://github.com/cyyself/esp32-euicc
    cd esp32-euicc/firmware/esp32c6
    . ../env.sh
    cargo build --release
    ../mkimage.sh
    cd ../..
    tools/flash_euicc.py --chip esp32c6 -p /dev/ttyACM0
    ```

`flash_euicc.py` erases the board, flashes it, and gives it its own **[EID](../wiki/glossary.md#eid)** and Bluetooth password, signed with the [SGP.26](../wiki/glossary.md#sgp26) test certificates. Use the port your board appears as: `/dev/ttyACM0` on some Linux boards, `/dev/cu.usbserial-…` or `/dev/cu.usbmodem…` on macOS.

Open the board's console, at 115200 baud: on the ESP32-S3, the port labeled "UART"; on the ESP32-C6, the port labeled "USB". Any serial terminal works, for example `python3 -m serial.tools.miniterm /dev/ttyUSB0 115200` (`/dev/ttyACM0` for the ESP32-C6's "USB" port) (it needs pyserial: `apt install python3-serial`, or `pip install pyserial`; press Ctrl+] to leave). Check it:

```
selftest      → selftest: core PASSED
status        → the EID, and no profiles yet
```

## Manage it from a computer

The ESP32-S3's other USB port, labeled "USB", makes the board a **USB smart-card reader** with the eUICC inserted. The ESP32-C6 has no such port: manage it over Bluetooth, below, or with a card reader on its SIM contacts. Connect it to the computer, and use [lpac](https://github.com/estkme-group/lpac), an [LPA](../wiki/glossary.md#lpa) for the command line. Download it from its [releases](https://github.com/estkme-group/lpac/releases), and put `lpac` in your `PATH` (or run it as `./lpac` in its folder). On Linux, also install the smart-card service: `apt install pcscd libccid`. On Linux, pcscd then ignores the board until you add its USB IDs to libccid's list, once: see [Over USB](https://github.com/cyyself/esp32-euicc/blob/master/docs/usage.md#over-usb-built-in-ccid-reader).

```sh
lpac chip info
```

It prints the EID.

## Or from a phone, over Bluetooth

The board advertises itself as `BLE-eSIM-ESP32-…`. [NekokoLPA2](https://github.com/iebb/NekokoLPA2), on Android ([Google Play](https://play.google.com/store/apps/details?id=ee.nekoko.nlpa)) or iPhone ([App Store](https://apps.apple.com/app/nekokolpa-2/id6757540723)), finds it and manages its profiles like an eSIM card. `ble` on the console shows the password.

## Wire it to a phone

The ESP32 **is** the SIM: the phone talks to it over the SIM contacts, as to a plastic card. You can [download a profile](2-profile.md) over USB or Bluetooth first, before you solder anything.

<figure markdown>
![An ESP32-S3 board wired to a SIM adapter, with NekokoLPA2 on an iPhone managing it over Bluetooth](img/esp32-euicc-nekokolpa2.jpg){ width="600" }
<figcaption>An ESP32-S3 wired to a SIM adapter, whose SIM-shaped end goes in the phone's tray. NekokoLPA2 on the phone manages its profiles over Bluetooth. Photo from <a href="https://github.com/cyyself/esp32-euicc">esp32-euicc</a>.</figcaption>
</figure>

!!! danger "3.3 V only"
    The ESP32's pins take 3.3 V at most. Never connect it to a 5 V reader, and never power the ESP32 from the SIM's VCC.

A SIM's contacts are in two columns ([ISO/IEC 7816-2](https://www.iso.org/standard/45989.html)). The ones you wire are in color:

<figure>
<svg viewBox="0 0 420 220" width="420" role="img" aria-label="A SIM card's contacts, seen from the contact side: the left column C1 VCC, C2 RST, C3 CLK; the right column C5 GND, C6 unused, C7 I/O." style="max-width:100%;height:auto;font-family:inherit">
  <rect x="20" y="20" width="370" height="180" rx="18" fill="none" stroke="currentColor" stroke-width="3"/>
  <g font-size="15" text-anchor="middle">
    <rect x="60" y="45" width="120" height="40" rx="6" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4"/>
    <text x="120" y="70" fill="currentColor">C1 · VCC</text>
    <rect x="60" y="95" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="120" y="120" fill="#fff">C2 · RST</text>
    <rect x="60" y="145" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="120" y="170" fill="#fff">C3 · CLK</text>
    <rect x="230" y="45" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="290" y="70" fill="#fff">C5 · GND</text>
    <rect x="230" y="95" width="120" height="40" rx="6" fill="none" stroke="currentColor" stroke-width="1" opacity=".5"/>
    <text x="290" y="120" fill="currentColor" opacity=".6">C6</text>
    <rect x="230" y="145" width="120" height="40" rx="6" fill="#3f51b5" opacity=".85"/>
    <text x="290" y="170" fill="#fff">C7 · I/O</text>
  </g>
</svg>
<figcaption>The contacts, seen from the contact side. Dashed: C1 (VCC), which you leave unconnected. Grey: C6, not used here.</figcaption>
</figure>


On a real card the pads have different shapes, and on a nano-SIM they nearly touch, but they're always in this order. The figure leaves out the card's clipped corner: SIM extenders and trays differ, so go by the pad labels, not by the corner. Most SIM extenders label their pads with these names. If yours doesn't, use a multimeter's continuity test between each pad and the contacts on the extender's SIM-shaped end, before you solder.

| SIM contact | Signal | ESP32-S3 pin | ESP32-C6 pin |
|---|---|---|---|
| C2 | RST | GPIO6 | GPIO20 |
| C3 | CLK | GPIO5 | GPIO19 |
| C5 | GND | GND | GND |
| C7 | I/O | GPIO4 | GPIO18 |
| C1 | VCC | not connected | not connected |

These are the firmware's defaults. To use other pins, set `CONFIG_EUICC_RST_GPIO`, `CONFIG_EUICC_CLK_GPIO` and `CONFIG_EUICC_IO_GPIO` in `firmware/<chip>/sdkconfig.defaults` and build again. Avoid the pins the board already uses:

- **ESP32-S3:** the strapping pins (GPIO0, 3, 45, 46), USB (GPIO19, 20), UART0 (GPIO43, 44), the flash (GPIO26 to 32), and GPIO33 to 37 on modules with octal PSRAM.
- **ESP32-C6:** the strapping pins (GPIO4, 5, 8, 9, 15), USB (GPIO12, 13), UART0 (GPIO16, 17) and the flash (GPIO24 to 30).

1. Power the ESP32 from its own USB port or a power bank: the SIM tray can't supply it.
2. Solder short wires, under 10 to 15 cm, from the SIM extender's pads to the pins. A 100 Ω resistor in series on CLK and I/O helps.
3. Connect GND first. Power the ESP32 first, then put the extender in the phone's tray.

Phones start a SIM at 1.8 V. The ESP32 can't answer at 1.8 V, so the phone tries again at 3 V, which the ESP32 needs. A phone that stays at 1.8 V needs a level translator: see [Voltage levels](https://github.com/cyyself/esp32-euicc/blob/master/docs/hardware.md#voltage-levels-read-this-first).

With no profile enabled, the phone shows **No Service**, and offers the card's **SIM Toolkit** menu: on iPhone, Settings → Cellular → *the line* → SIM Applications; on Android, the *SIM Toolkit* app. From it, you can switch profiles and turn Bluetooth on or off.

[Next: download a profile](2-profile.md){ .md-button .md-button--primary }
