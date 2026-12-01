# v12-preview.1 - Apps on both CPUs, peer streams and menu API fixes

Preview build of Main, Display and wifiCPU from one source revision. An app
can now run on the Display CPU and the ESP32-C5 together, OneWili clients can
send each other datagrams through Main, and many menu commands were corrected
so that the generated OneWili bindings carry their arguments and results.

| Component | Embedded version |
| --- | --- |
| Main | v12 |
| Display | v12 |
| wifiCPU (ESP32-C5) | v11 |

**This release needs FreeWili GUI newer than 0.4.5.** wifiCPU v11 uses a new
flash layout, and the Firmware Updater in GUI 0.4.5 and earlier refuses it as
an unsupported layout before it programs anything, including Main and
Display. Update FreeWili GUI first.

## New since v11-preview.1

- **Apps on both CPUs.** A Display app's UF2 can carry a second half for the
  ESP32-C5. Launch the app as usual (`a\r`): Main writes the ESP32 half to a
  spare slot of the ESP32's flash the first time, starts it with the app, and
  returns the ESP32 to its stock firmware when the app ends.
  - The stock ESP32 firmware is never overwritten. wifiCPU v11 adds two app
    slots, a boot selection and separate settings for custom apps to the
    ESP32's flash; the stock firmware, its file storage and its saved Wi-Fi
    settings stay where they were.
  - The first launch of a new ESP32 half takes about 15 s while it is
    written; later launches start it in about a second.
  - New **Wireless > ESP32 Flasher** commands: Start App ESP32 Half
    (`w\a\u`), App Slot Status (`w\a\v`), Refresh App Slots (`w\a\x`) and
    Return ESP32 To Stock (`w\a\l`).
  - Build apps with the open-source
    [wilibsp](https://github.com/freewili/wilibsp) board support package
    (`fw bundle-esp32`); the ESP32 half is an ESP-IDF project using the
    component in [onewili](https://github.com/freewili/onewili) `esp32/`.
- **OneWili peer streams.** Main routes datagrams of up to 128 bytes between
  its OneWili clients: Main itself, a Display app, the ESP32-C5, the Linux
  CM0 and a host. Stream Write (`h\a\w`), Stream Poll (`h\a\p`) and Stream
  Status (`h\a\c`). The ESP32-C5 takes part when **Wireless > ESP32 Mode**
  (`w\e`) is OneWili API.
- **CAN FD list streaming.** A table of the latest frame and a count for each
  receive filter, with an event only when a message changes: Stream CAN(FD)
  List (`i\c\l`), Request CAN(FD) List (`i\c\a`) and Read CAN(FD) List Entry
  (`i\c\g`).
- **125 kHz RFID.** Tag emulation (`w\p\u` and an Emulate screen), and longer
  read range: weak EM4100 cards, HID and other FSK cards on noisy captures,
  37-bit HID as H10304, and Indala cards that write and emulate bit for bit.
- **Serial LEDs**: Set Pixels (`i\l\p`) writes a run of LEDs on a strip.
- **Function blocks**: a Menu Action step waits for its reply, and blocks run
  from FreeWili GUI evaluate signal expressions on the host.
- **OneWili**: command IDs 0-702 are unchanged. New commands were appended as
  703-713: CAN FD list 703-705, peer streams 706-708, Set Pixels 709 and the
  ESP32 app-slot commands 710-713. RFID Emulate Tag uses ID 537.

## Changes and fixes since v11-preview.1

- **Main no longer locks up at power-on on some boards.** Its crystal runs
  fast for about 15 ms after it reports stable; Main now waits for it to
  settle before starting the PLLs.
- Main no longer hangs when the Display CPU stops answering during an app
  launch.
- Run App On Display (`h\v\a`) no longer leaves the app stuck in an
  unhandled USB interrupt as it starts.
- Flashing the ESP32 from the SD card (an app's ESP32 half, or Flash From
  Folder) no longer fails with "SD read error" when another part of Main
  opens a file during the flash.
- The on-board debug probe's power rail is no longer switched off during a
  debug session. The programmable supply (Prog Vout) reports I2C errors and
  can be re-enabled after being switched off.
- GPIO41 is no longer driven high at the end of start-up.
- **Menu commands corrected.** These change the generated OneWili bindings
  (C, Python, Rust, WASM, rTHON); the
  [onewili](https://github.com/freewili/onewili) repository has the matching
  packages.
  - I2C Read (`i\i\r`) declares its address, register and length, so the
    bindings can call it; I2C Poll (`i\i\p`) returns the count and the
    addresses found. A read length outside 1 to 256 is refused, and the I2C
    frequency setting has a floor of 10 kHz.
  - 22 commands that print a report now return that text to the bindings,
    among them Get Zones, List Zones, Get Power State, Get Sensors, IR
    Status, the MDIO polls and read-modify-write commands, and the display
    bootloader version. What they print is unchanged.
  - NFC Saved Cards Load, Save and Play, and the MIFARE Classic Dictionary
    Attack, acted on the path from the previous call. They use the path from
    the current call. List Saved Cards lists the cards.
  - RFID Write Tag Blind, Read Block and Verify Block take their optional
    password as text, empty for none.
  - Enable Linux CPU (`l\a`) answers the state it switched to, 1 or 0.
  - A word where a command expects a number is answered Invalid. It used to
    be read as 0.
  - The RTC Day Of Week and radio AddrCheck settings refuse out-of-range
    values.

Firmware source revision: `606aee798e285ce8805df98dfd2a58a99fe6f9e3`
(branch `release/v12-preview.1`: `main` at `3a9ce545` plus the version
bump). The Display ROM asset pack is byte-identical to v10 and v11.

## Install

In FreeWili GUI newer than 0.4.5, open **Setup > Firmware Update > FreeWili
2**, choose **GitHub release > Preview**, and press **Refresh**. Confirm
**v12-preview.1 - Apps on both CPUs, peer streams and menu API fixes**, then
**Update and verify**. Keep USB power connected until completion. The
updater installs Main first, and wifiCPU needs the RP SD card in the board.

Updating wifiCPU rewrites the ESP32's partition table to add the app slots.
Saved Wi-Fi settings and the stock file storage are not touched.

## Validation

Release builds from a clean build directory, embedded versions (`FW2 v12`,
`FW2Display v12`, wifiCPU `v11`), the Display asset pack check, and complete
Display UF2 packaging (Display and absolute asset families preserved) were
run before packaging. wifiCPU was built with ESP-IDF 6.0.1. The ZIP manifest
contains sizes and SHA-256 hashes for every component, and the package passes
the Firmware Updater's package checks in FreeWili GUI built from current
source.

The exact packaged images were installed on FREE-WILi2 hardware with that
GUI's Firmware Updater, one at a time as local files:

- **Main** through its recovery loader. Afterwards Main's USB product string
  read `FW2 v12`.
- **Display**, the complete image with assets: transferred, flashed, and its
  restart and LCD power confirmed by the updater. It showed the menu and live
  battery data from Main.
- **wifiCPU**: all five regions, including the new boot selection, passed
  flash MD5 read-back, and the updater removed its temporary files from the
  SD card.

On that board afterwards:

- A two-CPU app (a Display half and an ESP32 half in one UF2) was launched
  with Run App. Main wrote the ESP32 half to a slot and started it; the two
  halves exchanged 32 pings over peer streams with none lost, at 6.3 ms round
  trip, and telemetry arrived every second. When the app ended the ESP32 was
  back on its stock firmware.
- A Wi-Fi scan started from the stock ESP32 firmware.

The release ZIP itself was not installed from GitHub before publication: the
updater only downloads published releases.

## Known limitations

- FreeWili GUI 0.4.5 and earlier cannot install this release; see the note
  at the top.
- The I2C, NFC, RFID and MDIO corrections were checked on a board with no
  I2C device, card, tag or PHY attached, so their no-device answers were
  seen and their successful transfers were not.
- An app's ESP32 half that drives the ESP32's RGB LED with the usual WS2811
  timing can show solid white on some boards; a 0.8 us zero pulse and 2.0 us
  one pulse in a 4 us bit is reliable.
