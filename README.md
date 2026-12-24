# Nintendo Switch 1: hardware map

Made on 2026-12-24 with the project's console, read-only.

The console is a V2 (`Iowa`), with the Tegra X1+ SoC (T210B01, "Mariko", revision A01).

This page shows **which part** is fitted and what has been seen working. [MAP.md](MAP.md) has the whole device: every address,
interrupt, bus, pin, voltage, partition and chip.

The map crosses two things. The Linux device tree from Switchroot (L4T), hekate and the names used by Nintendo's system tell
**where** each block is. What the project measured on the console, plus what hekate, the Ubuntu on the SD card and Nintendo's
system recorded, tells **which part** is fitted.

## In this folder

| File | What it is |
|---|---|
| `MAP.md` | the full map of the V2 |
| `v2.dts`, `v2.dtb` | complete device tree of the V2: addresses, interrupts, GPIOs, clocks and power |
| `telas/` | the four hekate screenshots used here, with no serial numbers |

Only the two `.md` files go to git. The device tree derives from GPL code and can be rebuilt with the recipe below.

## Parts

In I2C, the first number is the controller and the second is the address of the part on the bus. Pins such as `X1` are the
port and the number of the GPIO, at `0x6000d000`.

| Part | Model | Where | On the console |
|---|---|---|---|
| CPU | 4× Cortex-A57 | GIC `0x50041000` | seen: 1785 MHz |
| GPU | NVIDIA GM21B | `0x57000000` | seen by Linux |
| RAM | Samsung K4U6E3S4AA-MGCL, 4 GB LPDDR4X | `0x80000000`, controller `0x7001b000` | seen |
| eMMC | Samsung BJTD4R, 32 GB, from 10/2020 | SDMMC4 `0x700b0600` | seen: HS400, 400 MB/s |
| microSD card | | SDMMC1 `0x700b0000`, detection `Z1`, power `E4` | works: SanDisk 128 GB, SDR104 |
| Game card reader | Lotus3 | SDMMC2 `0x700b0200`, detection `S3`, reset `BB3`, power from `LDO3` and `LDO5` of the PMIC | |
| Screen | InnoLux P062CCA, 6.2", ID `20 98 0F` | DC `0x54200000`, DSI `0x54300000`, reset on pin `V2` | seen |
| Screen backlight | | PWM `0x7000a000`, signal `V0`, enable `V1` | works |
| Touch | GiS GGM6 B2X, with an ST FingerTip S controller | I2C `0x7000c500`, `0x49`, interrupt `X1`, reset `J7`, power from `LDO6` of the PMIC | seen: firmware `1A01` |
| HDMI through the dock | | SOR `0x54580000`, DPAUX `0x54040000`, detection `CC1` | |
| PMIC | MAX77620 | I2C `0x7000d000`, `0x3c` | seen: version 11 |
| CPU, GPU and RAM regulator | MAX77812 | I2C `0x7000d000`, `0x33` | seen: version 5, 3 outputs |
| Battery gauge | MAX17050 | I2C `0x7000c000`, `0x36`, interrupt `Y0` | seen: 4352 mAh when full, out of 4667 (93%) |
| Charger | BQ24193 | I2C `0x7000c000`, `0x6b`, interrupt `Z0` | seen |
| USB-C | BM92T36 | I2C `0x7000c000`, `0x18`, interrupt `K4` | seen |
| USB | XUSB | host `0x70090000`, device `0x700d0000`, pads `0x7009f000` | seen: pad registers |
| USB of the boot processor | ChipIdea | `0x7d000000` | seen: the CPU reads 0, only the BPMP can reach it |
| Audio | RT5639 | I2C `0x7000c000`, `0x1c`, interrupt `BB4`, headphones `V6`, enable `Z4` (active high) | seen by Linux |
| Temperature | TMP451 | I2C `0x7000c000`, `0x4c`, interrupt `X4` | seen: 28.2 °C in hekate, on 2026-07-24 |
| Accelerometer and gyroscope | ICM-40607 | SPI `0x7000da00`, interrupt `X2` | seen: type 5 in the factory calibration |
| Light sensor | BH1730FVC | I2C `0x7000c400`, `0x29`, power from `LDO6` of the PMIC | |
| Fan | | PWM `0x7000a000`, signal `V4`, rotation `S7` | seen: Nintendo's system asked for speeds from 0 to 69 |
| Wi-Fi | BCM4356 | PCIe `0x01003000`, port 2 | seen by Linux: card on the PCIe, without the model |
| Bluetooth | same chip as the Wi-Fi | UART-D `0x70006300`, enable `H4` | seen by Linux: adapter created |
| Right Joy-Con | | UART-B `0x70006040`, power `K3`, detection `H6` | works |
| Left Joy-Con | | UART-C `0x70006200`, power `CC3`, detection `E6` | works |
| Buttons | | volume `X6` (+) and `X7` (−); power through the PMIC | |
| Fuses | | `0x7000f800` | seen |

In the last column, "seen" comes from a photo, a screenshot or a file recorded on this console; "seen by Linux" is what the
Ubuntu installed on the SD card recorded while running on it; "works" is what the project already uses on it. Empty is what
nobody has read on the device: the model comes only from the device tree or from SwitchBrew.

## How sure this is

- **Accelerometer:** the device tree accepts four models. Type `5` was written to the console at the factory (CAL0), and in the
  [SwitchBrew](https://switchbrew.org/wiki/Calibration) table it is the ICM-40607. The chip itself was not read.
- **Audio:** the Linux driver creates the `Mono Playback Switch` control on the RT5640 and not on the RT5639. The sound state
  saved on 2026-07-26 has 109 controls of the chip, and that one is not among them.
- **Still to be seen:** game card, HDMI through the dock, light sensor and buttons. Normal use is enough proof: start a game
  from a game card, connect to a TV, cover the sensor with automatic brightness on, and change the volume.
- **Fan:** the value is the requested speed, from reports dated 2026-07-12 to 2026-07-23. Nobody has read the rotation (`S7`).
- **Panel:** hekate shows `P062CCA-???` because it does not know the commercial name of revision `98` yet; it is not a defect.
  The touch shows up as the right match for this panel (`Paired`).
- **Addresses:** the device tree was written by Switchroot to run Linux on the Switch; it does not come from Nintendo's
  firmware. The one here has the same 1042 nodes, addresses, interrupts and GPIOs as the one that the Ubuntu on the SD card
  uses on this console. The block addresses also match the hekate 6.5.3 code, except for the GIC, SPI and PCIe, which it does
  not define. The ChipIdea (`0x7d000000`) is the opposite: it is only in hekate.
- **`disabled` does not mean missing:** the eMMC, the game card reader and the light sensor show up as disabled in `v2.dts`,
  but the console has all three.

## Redoing it

hekate screenshots (taken on 6.5.4): in **Console Info**, open **HW & Fuses**, **eMMC**, **microSD** and **Battery**, and touch
the screen with three fingers on each one. The images are saved on the SD card, in `bootloader/screenshots/`. Before sending
them to anyone, cut out the serial number (S/N) of the eMMC and of the microSD, and the lot and the chip coordinates on
HW & Fuses. The keys (SBK and Device Key) do not show up on this console.

Accelerometer: in hekate, **Dump Joy-Con BT** writes `switchroot/switch.cal` to the card, and the number is on the `imu_type`
line. That file and the `joycon_mac.*` files next to it hold Bluetooth addresses and keys: do not send them to anyone.

What Linux saw is on the `SWR-NOB` partition of the card: `var/lib/alsa/asound.state` (audio), `var/log/Xorg.0.log` (GPU) and
the names in `var/lib/systemd/rfkill/` (Wi-Fi and Bluetooth). `var/log/dmesg` only opens with `sudo` and has not been read yet.

Temperature and fan from Nintendo's system: `atmosphere/erpt_reports/` on the card, fields `TemperatureSoc`, `TemperaturePcb`
and `CurrentFanDuty`. The reports may hold data about the console: do not send them to anyone.

Device tree, run inside this folder (about 10 s):

```bash
sudo apt install device-tree-compiler
OUT=$PWD; cd "$(mktemp -d)"
for r in switch-l4t-platform-t210-nx l4t-hardware-soc-t210 l4t-hardware-soc-tegra l4t-hardware-t210-common l4t-hardware-tegra-common; do
  git clone -q --depth 1 https://github.com/CTCaer/$r
done
git clone -q --depth 1 --filter=blob:none --sparse https://github.com/CTCaer/switch-l4t-kernel-4.9
git -C switch-l4t-kernel-4.9 sparse-checkout set include/dt-bindings
inc="$(printf -- '-I %s ' */kernel-dts) -I l4t-hardware-soc-tegra/kernel-include -I switch-l4t-kernel-4.9/include"
cpp -nostdinc -undef -D__DTS__ -DLINUX_VERSION=409 -x assembler-with-cpp $inc \
  switch-l4t-platform-t210-nx/kernel-dts/tegra210b01-odin.dts | dtc -q -@ -I dts -O dtb -o "$OUT/v2.dtb"
dtc -q -s -I dtb -O dts -o "$OUT/v2.dts" "$OUT/v2.dtb"
```

Version used: `switch-l4t-platform-t210-nx` at `cf785c4`.

The programs that ran on this console belong to a larger project, which is not in this repository.
