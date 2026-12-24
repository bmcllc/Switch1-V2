# Nintendo Switch V2 hardware map

This map covers the Nintendo Switch V2 (`Iowa`) with the T210B01 SoC. Use it to look up a register address, trace a peripheral to its bus and pins, or find the regulator that powers it. The last two sections cover the eMMC layout and chip markings from published teardowns.

The [README](README.md) lists the parts we identified on our console and explains how we checked them.

## How to read the tables

The **Source** column shows where each entry comes from. For example, **LH** means both the Linux device tree and hekate list the block.

- **L** refers to Switchroot’s Linux device tree. Its addresses, interrupts, and pin assignments match the tree used by Ubuntu on this console’s SD card.
- **H** refers to the hekate 6.5.3 source code.
- **N** identifies names used by Nintendo’s operating system, as documented by SwitchBrew under [Bus services](https://switchbrew.org/wiki/Bus_services) and [PCV services](https://switchbrew.org/wiki/PCV_services).

## Memory

| Address | Size | Region | Source |
|---|---|---|---|
| `0x00100000` | 96 KB | Boot ROM | H |
| `0x12000000`, `0x13000000`, `0x20000000` | 64 KB, 208 MB, 512 MB | PCIe address windows | L |
| `0x40000000` | 256 KB | Internal RAM (IRAM) for the boot processor (BPMP) | H |
| `0x50000000` to `0x7fffffff` |  | Memory-mapped registers | LH |
| `0x7c010000` | 240 KB | Secure monitor memory (TZRAM) | H |
| `0x80000000` | 4 GB | System RAM through `0x17fffffff` | LH |
| `0xb0000000` | 2 MB | Linux crash log reserved within system RAM | LH |

## SoC blocks

**Interrupt** numbers follow the device tree and hekate. Add 32 to get the corresponding interrupt ID on the GIC shared by the four Cortex-A57 cores.

**Clock** entries give the register bank and bit position in the clock and reset controller (CAR) at `0x60006000`. The corresponding reset register uses the same bit position.

**Disabled in Linux** means the Switchroot device tree leaves the block disabled. Both the eMMC and the game card reader appear this way, even though this console has both.

### Processors, timers, and system control

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x50040000` | BPMP cache | Boot processor cache |  |  | H |
| `0x50041000`, `0x50042000` | GIC | GIC distributor and CPU interface for all four cores |  |  | L |
| `0x50060000` | MSELECT | Bridge between the CPU and lower-speed peripherals (disabled in Linux) | 175 | V3 | LH |
| `0x60000000` | PG_UP | Identifies the processor reading the register |  |  | H |
| `0x60001000` | Semaphores | CPU–BPMP messaging | 4–7 |  | LH |
| `0x60002000`, `0x60003000` | Arbiter | Hardware semaphores and bus arbitration | 28, 29 |  | H |
| `0x60004000` | ICTLR | Tegra interrupt controller with six banks of `0x100` bytes each |  |  | LH |
| `0x60005000` | TMR | Timers, including the 1 µs counter at `0x60005010` and watchdog at `0x60005100` | 0, 1, 41, 42, 121, 152–156, 176–179 |  | LH |
| `0x60006000` | CAR | SoC clock and reset control | 126 |  | LH |
| `0x60007000` | Flow controller | CPU core power and sleep states | 25 |  | LH |
| `0x6000c000` | SYSREG / AHB | AHB configuration and CPU start address register at `0x6000c230` |  |  | LH |
| `0x6000c800` | ACTMON | Monitors activity across SoC blocks | 45 | V23 | LH |
| `0x6000f000` | EXCP_VEC | BPMP exception vectors |  |  | H |
| `0x6001dc00` | IPATCH | boot ROM patches |  |  | H |
| `0x70016000` | Atomics | atomic operations between processors |  |  | LH |
| `0x700f0000`, `0x70100000` | SYSCTR | system time counter |  |  | H |
| `0x72010000`, `0x72030000`, `0x72040000`, `0x72050000`, `0x72060000`, `0x72820000`, `0x72a1c000`, `0x73010000`, `0x73440000`, `0x73540000`, `0x73640000`, `0x73740000` | CoreSight | CPU trace and debug interfaces (disabled in Linux) |  |  | L |

### Memory controllers and DMA

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x70019000`, `0x7001c000`, `0x7001d000` | MC | Memory controller and IOMMU (SMMU) for both channels | 77 | H0 | LH |
| `0x7001b000`, `0x7001e000`, `0x7001f000` | EMC | DRAM signaling and timing for both channels | 78 | H25 | LH |
| `0x60020000` | APB DMA | 32-channel peripheral DMA controller | 104–119, 128–143 | H2 | LH |
| `0x60008000` | AHB DMA | BPMP DMA transfers |  | H1 | H |

### Video and GPU

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x50000000` | HOST1X | Command queue for the video engines | 65, 67 | L28 | LH |
| `0x54200000` | DC A | Display controller for the built-in LCD | 73 | L27 | LH |
| `0x54240000` | DC B | Display controller for TV output | 74 | L26 | LH |
| `0x54300000`, `0x54400000` | DSI | 4-lane display link to the LCD |  | H16, U18 | LH |
| `0x700e3000` | MIPI CAL | DSI signal calibration |  | H24 | LH |
| `0x54580000` | SOR1 | DisplayPort output to the dock, which converts it to HDMI | 75 in hekate, 76 in Linux | X23 | LH |
| `0x54040000` | DPAUX1 | DisplayPort auxiliary channel | 11 | Y15 | LH |
| `0x70015000` | CEC | HDMI device control. The V2 leaves pin `CC0` unused. | 3 | W8 | L |
| `0x70030000` | HDA | HDMI audio | 81 | V29 | L |
| `0x57000000`, `0x58000000`, `0x538f0000` | GPU | Maxwell GM21B | 157, 158 | X24 | LH |
| `0x54340000` | VIC | Image scaling and compositing | 72 | X18 | LH |
| `0x54480000` | NVDEC | Video decoding | 9 | Y2 | LH |
| `0x544c0000` | NVENC | Video encoding | 68 | Y27 | LH |
| `0x54380000` | NVJPG | JPEG acceleration | 8 | Y3 | LH |
| `0x54500000`, `0x54100000` | TSEC, TSECB | Security processors | 50, 80 | U19, Y14 | LH |
| `0x54080000`, `0x54600000`, `0x54680000`, `0x546c0000` | VI, ISP, ISPB, camera I2C | Camera interfaces and image processors (disabled in Linux). The Switch has no built-in camera. | 17, 69–71 | L20, L23, L3, Y16 | L |

### Audio (APE)

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x702c0000` | APE | Base of the audio register region | 102, 103 | Y6 | H |
| `0x702d0000`, `0x702d0800` | ADMAIF, AXBAR | Audio memory interface and routing crossbar |  |  | LH |
| `0x702d1000`, `0x702d1100`, `0x702d1200`, `0x702d1300`, `0x702d1400` | I2S1 to I2S5 | Serial audio interfaces. Linux enables only I2S1 and I2S2. |  |  | LH |
| `0x702d2000`, `0x702d2200`, `0x702d2400`, `0x702d2600` | SFC1 to SFC4 | Sample rate conversion |  |  | L |
| `0x702d3000`, `0x702d3100`, `0x702d3800`, `0x702d3900` | AMX1, AMX2, ADX1, ADX2 | Audio channel merging and splitting |  |  | L |
| `0x702d4000`, `0x702d4100`, `0x702d4200` | DMIC1 to DMIC3 | Digital microphone inputs. The console has no built-in microphone. |  |  | L |
| `0x702d7000`, `0x702d7100`, `0x702d7200`, `0x702d7300`, `0x702d7400`, `0x702d7500` | AFC1 to AFC6 | Compensation for clock drift |  |  | L |
| `0x702d8000`, `0x702d8400` | OPE1, OPE2 | Equalization and compression |  |  | L |
| `0x702d8c00` | SPKPROT | Speaker protection |  |  | L |
| `0x702da000`, `0x702da200` | MVC1, MVC2 | Volume control |  |  | L |
| `0x702dbb00` | AMIXER | Audio mixing |  |  | L |
| `0x702de000`, `0x702de200` | IQC1, IQC2 | I/Q sample input (disabled in Linux) |  |  | L |
| `0x702e2000` | ADMA | Audio DMA transfers |  |  | LH |
| `0x702ef000`, `0x702ec000`, `0x702ee000` | ADSP | audio processor (Cortex-A9) and its memory |  |  | LH |
| `0x702f9000`, `0x702fa000` | AGIC | audio interrupts | 102, 103 |  | L |

### Power, temperature, identification and pins

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x7000e400` | PMC | Power, reset, and sleep control | 24 |  | LH |
| `0x7000e000` | RTC | SoC real-time clock | 2 | L4 | LH |
| `0x700e2000`, `0x70040000` | SOC_THERM, CCROC | On-chip temperature monitoring and CPU thermal throttling | 48, 51 | U14 | LH |
| `0x70014000` | TSENSOR | On-chip temperature sensors |  | V4 | H |
| `0x70110000` | CL-DVFS | Automatic CPU voltage control | 62 | W27 | LH |
| `0x7000f800` | FUSE | Chip model, revision, and calibration fuses |  | H7 | LH |
| `0x7000fc00` | KFUSE | HDCP keys |  | H8 | LH |
| `0x70000000`, `0x70000800` | APB_MISC | chip identification at `0x70000804` |  |  | LH |
| `0x70003000`, `0x700008d4` | PINMUX | Pin function and drive strength |  |  | LH |
| `0x6000d000` | GPIO | pins A to FF, eight banks of `0x100` | 32–35, 55, 87, 89, 125 | L8 | LH |
| `0x60024000` | VGPIO | virtual GPIO | 16 |  | H |

### Security

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x70012000` | SE | AES, RSA, and SHA acceleration | 58 | V31 | LH |
| `0x70412000`, `0x70420000` | SE2, PKA1 | Additional cryptographic hardware exclusive to the T210B01 | 190, 191 |  | LH |
| `0x7c010000` | TZRAM | internal memory of the secure monitor |  |  | H |

### Communication

| Address | Block | Function | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x7000c000` | I2C1 | See [Buses](#buses) | 38 | L12 | LH |
| `0x7000c400` | I2C2 | See [Buses](#buses) | 84 | H22 | LH |
| `0x7000c500` | I2C3 | See [Buses](#buses) | 92 | U3 | LH |
| `0x7000c700` | I2C4 | No devices attached on the V2 | 120 | V7 | LH |
| `0x7000d000` | I2C5 | See [Buses](#buses) | 53 | H15 | LH |
| `0x7000d100` | I2C6 | No devices attached on the V2 | 63 | X6 | LH |
| `0x7000d400`, `0x7000d600`, `0x7000d800` | SPI1 to SPI3 | unused (disabled in Linux) | 59, 82, 83 | H9, H12, H14 | L |
| `0x7000da00` | SPI4 | See [Buses](#buses) | 93 | U4 | L |
| `0x70410000` | QSPI | unused (disabled in Linux) | 10 | Y19 | L |
| `0x70006000` | UART-A | debugging (disabled in Linux) | 36 | L6 | LH |
| `0x70006040` | UART-B | See [Buses](#buses) | 37 | L7 | LH |
| `0x70006200` | UART-C | See [Buses](#buses) | 46 | H23 | LH |
| `0x70006300` | UART-D | See [Buses](#buses) | 90 | U1 | LH |
| `0x7000a000` | PWM | Backlight on channel 0 and fan on channel 1 |  | L17 | LH |
| `0x700b0000` | SDMMC1 | microSD card | 14 | L14 | LH |
| `0x700b0200` | SDMMC2 | game card reader (disabled in Linux) | 15 | L9 | LH |
| `0x700b0400` | SDMMC3 | Unused (disabled in Linux). Pins `P0` through `P5` serve as GPIOs. | 19 | U5 | LH |
| `0x700b0600` | SDMMC4 | eMMC (disabled in Linux) | 31 | L15 | LH |
| `0x01003000`, `0x01003800`, `0x11fff000` | PCIe | Single-lane Wi-Fi link on port 2 | 98, 99 | U6, U8, U10 | L |
| `0x70090000`, `0x70098000`, `0x70099000` | XUSB host | USB host mode | 39, 40, 49 | U25 | LH |
| `0x700d0000`, `0x700d8000`, `0x700d9000` | XUSB device | USB device mode | 44 | U31 | LH |
| `0x7009f000` | XUSB PADCTL | USB and PCIe pad control | 49 | W14 | LH |
| `0x7d000000`, `0x7d004000` | Old USB (ChipIdea) | Recovery mode (RCM) USB controller, accessible only to the BPMP | 20, 21 | L22 | H |

## Buses

| Bus | Pins | Rate or width | Connected devices | Source |
|---|---|---|---|---|
| I2C1 `0x7000c000` | SCL `J1`, SDA `J0` | 100 kHz | `0x18` BM92T36, `0x1c` RT5639, `0x36` MAX17050, `0x4c` TMP451, `0x6b` BQ24193 | LHN |
| I2C2 `0x7000c400` | SCL `J2`, SDA `J3` | 400 kHz | `0x29` BH1730 | LHN |
| I2C3 `0x7000c500` | SCL `F0`, SDA `F1` | 400 kHz | `0x49` touchscreen controller (FTM3BD56 in Nintendo’s software) | LHN |
| I2C5 `0x7000d000` | SCL `Y3`, SDA `Y4` | 400 kHz | `0x33` MAX77812, `0x3c` MAX77620, `0x68` MAX77620 clock | LHN |
| SPI4 `0x7000da00` | SCK `C5`, MOSI `C7`, MISO `D0`, CS `C6` | 8 MHz | ICM-40607 accelerometer | LN |
| I2S1 `0x702d1000` | FS `B0`, DIN `B1`, DOUT `B2`, SCLK `B3`, MCLK `BB0` | 48 kHz | RT5639 | L |
| I2S2 `0x702d1100` | FS `AA0`, SCLK `AA1`, DIN `AA2`, DOUT `AA3` | 8 kHz | Linux lists mono PCM without naming the device. Bluetooth voice is a possible use. | L |
| UART-A `0x70006000` | TX `U0`, RX `U1`, RTS `U2`, CTS `U3` |  | debugging | LN |
| UART-B `0x70006040` | TX `G0`, RX `G1`, RTS `G2`, CTS `G3` |  | right Joy-Con | LHN |
| UART-C `0x70006200` | TX `D1`, RX `D2`, RTS `D3`, CTS `D4` |  | left Joy-Con | LHN |
| UART-D `0x70006300` | TX `I4`, RX `I5`, RTS `I6`, CTS `I7` | up to 3 Mbaud | Bluetooth | LN |
| PCIe `0x01003000`, port 2 | reset `A3`, clock `A4`, wake `A2` | 1 lane | Wi-Fi BCM4356 | L |
| SDMMC1 `0x700b0000` | CLK `M0`, CMD `M1`, data `M5` to `M2` | 4 bits, up to 208 MHz | microSD | LH |
| SDMMC2 `0x700b0200` | Unnumbered pins | 8 bits | Lotus3, the game card chip | LN |
| SDMMC4 `0x700b0600` | Unnumbered pins | 8 bits, up to 200 MHz | eMMC | LH |
| DSI `0x54300000` | Unnumbered pins | 4 lanes | panel | LH |
| DisplayPort `0x54580000` | Unnumbered pins, detect `CC1` |  | USB-C connection to the dock | L |
| USB `0x70090000` | Unnumbered pins | USB 2 port 0, USB 3 port 0 | USB-C port | L |
| PWM `0x7000a000` | channel 0 `V0`, channel 1 `V4` |  | screen backlight, fan | LHN |

I2C4 (`0x7000c700`) and I2C6 (`0x7000d100`) have no devices attached on the V2. The MAX77620 also uses SoC interrupt 86.

### V2 regulator variants

Nintendo’s software supports two V2 power configurations. On our console, hekate reports `max77812-3`. The MAX77812 sits at `0x33` and also supplies power to RAM.

In the other configuration, the MAX77812 sits at `0x31`. A separate FAN53528 regulator at `0x52` powers the RAM.

## Pins

The pin labels follow the GPIO controller at `0x6000d000`. See [Buses](#buses) for the signal assignments on each bus.

| Pin | Nintendo's name | Direction | Function | Source |
|---|---|---|---|---|
| `A5` | `Vdd50AEn` | out | Enables the 5 V supply for the fan and Joy-Cons on battery power | LHN |
| `E4` | `PowSdEn` | out | Enables the 3.3 V microSD supply | LHN |
| `E6` | `ExtconDetS` | in | Left Joy-Con detection (active low) | LHN |
| `H0` | `WifiRfDisable` | out | Disables the Wi-Fi radio | LN |
| `H1` | `WifiReset` | out | Wi-Fi reset | LN |
| `H2` | `WifiWakeHost` | in | Wi-Fi wakes the console | LN |
| `H3` | `ApWakeBt` | out | the console wakes Bluetooth | LN |
| `H4` | `BtRst` | out | Bluetooth reset | LN |
| `H5` | `BtWakeAp` | in | Bluetooth wakes the console | LN |
| `H6` | `ExtconDetU` | in | Right Joy-Con detection (active low) | LHN |
| `H7` | `BtGpio5` | out | Auxiliary Bluetooth signal | LN |
| `I0` | `PowLcdVddPEn` | out | Enables the +5 V LCD supply | LHN |
| `I1` | `PowLcdVddNEn` | out | Enables the −5 V LCD supply | LHN |
| `J5` | `OtgFet1ForSdev` | out | charger OTG mode, for development kits | LN |
| `J7` | `TpReset` | out | touch reset | LHN |
| `K0` | `BtGpio2` | in | Auxiliary Bluetooth signal | LN |
| `K1` | `BtGpio3` | in | Auxiliary Bluetooth signal | LN |
| `K2` | `BtGpio4` | in | Auxiliary Bluetooth signal | LN |
| `K3` | `ExtconChgU` | out | charges the right Joy-Con | LHN |
| `K4` | `CradleIrq` | in | USB-C controller interrupt | LN |
| `K5` | `PdVconnEn` | out | Enables the USB-C VCONN | LN |
| `K6` | `Max77812Irq` | in | MAX77812 interrupt | N |
| `L0` | `OtgFet2ForSdev` | out | charger OTG mode, for development kits | LN |
| `P0` | `SdevCoaxSel1` | in | coaxial cable switch of the development kit | LN |
| `P2` | `ProdType3` | in | product type | N |
| `P3` | `ProdType2` | in | product type | N |
| `P4` | `ProdType1` | in | product type | N |
| `P5` | `ProdType0` | in | product type | N |
| `S0` | `DebugControllerDet` | in | a debug controller is present | N |
| `S1` | `BattChgStatus` | in | charging status | LN |
| `S3` | `GameCardCd` | in | a game card is inserted | LN |
| `S6` | `BattChgEnableN` | out | Enables battery charging (active low) | LN |
| `S7` | `FanTach` | in | Fan tachometer feedback | LHN |
| `V0` | `LcdBacklight` | out | screen brightness (PWM, channel 0) | LHN |
| `V1` | `PowLcdBlEn` | out | Enables the screen backlight | LHN |
| `V2` | `LcdReset` | out | panel reset | LHN |
| `V4` | `CpuFan` | out | fan speed (PWM, channel 1) | LHN |
| `V5` | `PdRstN` | out | USB-C controller reset | LN |
| `V6` | `CodecHpDetIrq` | in | headphones plugged in | LN |
| `X1` | `TpIrq` | in | touch interrupt | LN |
| `X2` | `MotionInt` | in | accelerometer interrupt | LN |
| `X3` | `Vdd5V3En` | out | Enables 5 V output over USB-C | LN |
| `X4` | `TempAlert` | in | temperature sensor alert | LN |
| `X6` | `ButtonVolUp` | in | volume + button | LHN |
| `X7` | `ButtonVolDn` | in | volume − button | LHN |
| `Y0` | `BattMgicIrq` | in | battery gauge interrupt | LN |
| `Y1` | `RecoveryKey` | in | recovery key (HOME) | LHN |
| `Z0` | `Bq24190Irq` | in | charger interrupt | LN |
| `Z1` | `SdCd` | in | a microSD card is inserted | LHN |
| `Z2` | `SdevCoaxSel0` | in | coaxial cable switch of the development kit | N |
| `Z3` | `SdWp` | in | microSD write protection | LN |
| `Z4` | `CodecLdoEnTemp` | out | Enables the audio codec’s internal regulator (active high) | LN |
| `BB2` | `RamCode3` | in | boot configuration | LN |
| `BB3` | `GameCardReset` | out | reset of the game card chip (Lotus3) | LN |
| `BB4` | `CodecAlert` | in | audio chip interrupt | LN |
| `CC1` |  | in | Detects a TV connected through the dock using the DisplayPort function of this pin | L |
| `CC2` | `RamCode2` | in | boot configuration | LN |
| `CC3` | `ExtconChgS` | out | charges the left Joy-Con | LHN |
| `CC4` | `Vdd50BEn` | out | Enables the same 5 V supply when USB power is connected | LHN |

On the V2, the MAX77620 reports the power button state through bit `EN0` of its `ONOFFSTAT` register. Only the Switch Lite wires the power button to GPIO `X5`.

**Pins used only on other models (25)**

`B4`, `B5`, `C0`, `C1`, `C2`, `E0`, `E1`, `E2`, `E3`, `E5`, `E7`, `I2`, `J4`,
`J6`, `K7`, `S2`, `S5`, `T0`, `T1`, `V3`, `X5`, `Y5`, `BB1`, `CC5`, `CC6`.
`E5`, for example, powers the game card on the V1, but not on the V2.

**Unused pins (24)**

`A0`, `A1`, `A6`, `B6`, `B7`, `C3`, `C4`, `I3`, `L1`, `P1`, `S4`, `V7`, `X0`,
`Y2`, `Z5`, `CC0`, `CC7`, `DD0`, `EE0`, `EE1`, `EE2`, `EE3`, `EE4`, `EE5`.
`A0` and `A1` belong to PCIe port 1, which is disabled.

## Power

### MAX77620 (I2C5, `0x3c`)

| Output | Voltage | Load or function | Always on | Source |
|---|---|---|---|---|
| `SD0` | 0.625 to 1.4 V | SoC core | yes | LHN |
| `SD1` | 1.05 to 1.175 V | RAM | yes | LHN |
| `SD2` | 1.325 V | input of `LDO0`, `LDO1`, `LDO7` and `LDO8` | yes | LHN |
| `SD3` | 1.8 V | Audio, display, Bluetooth and board signals | yes | LHN |
| `LDO0` | 1.2 V | panel (DSI) |  | LHN |
| `LDO1` | 1 V (1.05 V on Nintendo's system) | USB 3 and PCIe |  | LHN |
| `LDO2` | 1.8 or 3.3 V | microSD signals |  | LHN |
| `LDO3` | 3.1 V | game card |  | LHN |
| `LDO4` | 0.8 V (0.85 V on Nintendo's system) | real-time clock | yes | LHN |
| `LDO5` | 1.8 V | game card signals |  | LHN |
| `LDO6` | 2.9 V | touch and light sensor |  | LHN |
| `LDO7` | 1 V (1.05 V on Nintendo's system) | USB 3 |  | LHN |
| `LDO8` | 1 V (1.05 V on Nintendo's system) | DisplayPort |  | LHN |
| `GPIO3` | 3.3 V | Shared 3.3 V rail for USB, DisplayPort and microSD | yes | L |
| `GPIO4` |  | 32 kHz clock output |  | L |

### MAX77812 (I2C5, `0x33`)

| Output | Voltage | Load or function | Always on | Source |
|---|---|---|---|---|
| `M1`, `M2` | 0.25 to 1.525 V | Two-phase GPU supply |  | LHN |
| `M3` | 0.55 to 0.65 V (0.6 V on Nintendo's system) | RAM | yes | LHN |
| `M4` | 0.25 to 1.525 V | CPU | yes | LHN |

The voltage ranges reflect the limits configured in Linux. Where Nintendo’s operating system uses a different value, it appears in parentheses. See [Pins](#pins) for the lines that switch power to the display, microSD card, fan, Joy-Cons, and USB-C port.

## eMMC

hekate read this layout from our console. It matches [SwitchBrew’s flash filesystem map](https://switchbrew.org/wiki/Flash_Filesystem). Starting offsets and lengths use 512-byte sectors. BOOT0, BOOT1, and RPMB each have their own address space, so all three start at sector zero.

| Partition | Start sector | Sectors | Size | Contents |
|---|---|---|---|---|
| `BOOT0` | `0x0` | `0x2000` | 4 MB | Boot code (separate area) |
| `BOOT1` | `0x0` | `0x2000` | 4 MB | Safe mode boot code (separate area) |
| `RPMB` | `0x0` | `0x2000` | 4 MB | Protected area unused by the Switch |
| `PRODINFO` | `0x22` | `0x1fde` | 4 MB | Factory calibration and console identifiers. **Keep this partition private.** |
| `PRODINFOF` | `0x2000` | `0x2000` | 4 MB | Additional calibration data |
| `BCPKG2-1`, `BCPKG2-2` | `0x4000`, `0x8000` | `0x4000` each | 8 MB each | System kernel and backup |
| `BCPKG2-3`, `BCPKG2-4` | `0xc000`, `0x10000` | `0x4000` each | 8 MB each | Safe mode kernel and backup |
| `BCPKG2-5`, `BCPKG2-6` | `0x14000`, `0x18000` | `0x4000` each | 8 MB each | Factory-installed repair kernel and backup |
| `SAFE` | `0x1c000` | `0x20000` | 64 MB | Safe mode files |
| `SYSTEM` | `0x3c000` | `0x500000` | 2.5 GB | Operating system files |
| `USER` | `0x53c000` | `0x3400000` | 26.0 GB | Games and save data |

## Board markings

These markings come from inspections of other units. They help identify parts that software can’t distinguish. Our console may use different components, particularly where the only reference is a V1 teardown.

| Assembly | Component or marking | Function | Source |
|---|---|---|---|
| V2 console, board `HAD-CPU-10` | NVIDIA ODNX10-A1 | SoC (T210B01) | SwitchBrew |
|  | Maxim MAX77620HEWJ and MAX77812EWB | power | SwitchBrew |
|  | Broadcom BCM4356XKUBG | Wi-Fi and Bluetooth | SwitchBrew |
|  | Realtek ALC5639 (RT5639) | audio | SwitchBrew |
|  | `B1834 GCBRG HAC STD T1439218` | game card (Lotus3) | SwitchBrew |
| V1 console | Pericom PI3USB30532 | Routes USB 3 or DisplayPort signals to USB-C. The V2 part remains unconfirmed. | iFixit |
|  | Delta, 5 V and 0.33 A | fan | iFixit |
| Both Joy-Cons | Broadcom BCM20734 | processor and Bluetooth | SwitchBrew |
|  | ST LSM6DS3H | accelerometer and gyroscope | SwitchBrew |
|  | TI BQ24072 | battery charging | SwitchBrew |
|  | Macronix MX25U4033E | flash memory | SwitchBrew |
| Right Joy-Con | ST STM32P411 | microcontroller | SwitchBrew |
|  | ST ST21NFCB | NFC | SwitchBrew |
| Dock | MegaChips STDP2550 | converts DisplayPort to HDMI | SwitchBrew |
|  | VIA VL210 or Genesys GL3510 | USB 3 hub | SwitchBrew |
|  | STM32 `32P048` | controls the converter | SwitchBrew |
|  | ROHM BM92T17 and BM92T55 | USB-C power controllers | SwitchBrew |

SwitchBrew documents the [console hardware](https://switchbrew.org/wiki/Hardware), [Joy-Con](https://switchbrew.org/wiki/Joy-Con), and [dock](https://switchbrew.org/wiki/Dock). The [iFixit teardown](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263) covers the original V1.# Switch 1 V2: full hardware map

Everything in the device and where it is: memory, SoC blocks, buses, pins, power, eMMC and the chips on the boards. It
applies to the V2 model (`Iowa`), with the T210B01 SoC. Which part is fitted in this console, and what has been seen on it, is
in the [README](README.md).

The **Source** column tells where each row appears:

- **L**: the Linux device tree from Switchroot, with the same addresses, interrupts and pins that the Ubuntu on the SD card
  uses on this console
- **H**: the hekate 6.5.3 source code
- **N**: the names used by Nintendo's system, listed by SwitchBrew in
  [Bus services](https://switchbrew.org/wiki/Bus_services) and [PCV services](https://switchbrew.org/wiki/PCV_services)

## Memory

| Address | Size | What it is | Source |
|---|---|---|---|
| `0x00100000` | 96 KB | boot ROM | H |
| `0x12000000`, `0x13000000`, `0x20000000` | 64 KB, 208 MB, 512 MB | PCIe windows | L |
| `0x40000000` | 256 KB | IRAM, the memory of the boot processor (BPMP) | H |
| `0x50000000` to `0x7fffffff` |  | block registers | LH |
| `0x7c010000` | 240 KB | TZRAM, the memory of the secure monitor | H |
| `0x80000000` | 4 GB | RAM, up to `0x17fffffff` | LH |
| `0xb0000000` | 2 MB | inside the RAM: Linux crash log | LH |

## SoC blocks

- **Interrupt** is the number used in the device tree and in hekate. On the GIC of the four A57 cores, add 32.
- **Clock** is the letter and the bit in the CAR (`0x60006000`). The reset of the block uses the same bit.
- **Off in Linux** only means that the device tree does not enable the block. The eMMC and the game card reader show up like
  this, and the console has both.

### Processors, time and control

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x50040000` | BPMP cache | cache of the boot processor |  |  | H |
| `0x50041000`, `0x50042000` | GIC | interrupts of the four cores: distributor and interface |  |  | L |
| `0x50060000` | MSELECT | bridge between the CPU and the slow blocks (off in Linux) | 175 | V3 | LH |
| `0x60000000` | PG_UP | tells which processor is reading |  |  | H |
| `0x60001000` | Semaphores | messages between the CPU and the BPMP | 4–7 |  | LH |
| `0x60002000`, `0x60003000` | Arbiter | semaphores and bus priorities | 28, 29 |  | H |
| `0x60004000` | ICTLR | Tegra interrupt controller, six banks of `0x100` |  |  | LH |
| `0x60005000` | TMR | timers; 1 µs counter at `0x60005010`; watchdog at `0x60005100` | 0, 1, 41, 42, 121, 152–156, 176–179 |  | LH |
| `0x60006000` | CAR | all clocks and resets | 126 |  | LH |
| `0x60007000` | Flow controller | turns the cores on and off and puts them to sleep | 25 |  | LH |
| `0x6000c000` | SYSREG / AHB | AHB bus; CPU start address at `0x6000c230` |  |  | LH |
| `0x6000c800` | ACTMON | measures how busy the blocks are | 45 | V23 | LH |
| `0x6000f000` | EXCP_VEC | BPMP exception vectors |  |  | H |
| `0x6001dc00` | IPATCH | boot ROM patches |  |  | H |
| `0x70016000` | Atomics | atomic operations between processors |  |  | LH |
| `0x700f0000`, `0x70100000` | SYSCTR | system time counter |  |  | H |
| `0x72010000`, `0x72030000`, `0x72040000`, `0x72050000`, `0x72060000`, `0x72820000`, `0x72a1c000`, `0x73010000`, `0x73440000`, `0x73540000`, `0x73640000`, `0x73740000` | CoreSight | core tracing, for debugging (off in Linux) |  |  | L |

### Memory and data copy

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x70019000`, `0x7001c000`, `0x7001d000` | MC | memory controller, with the IOMMU (SMMU) and both channels | 77 | H0 | LH |
| `0x7001b000`, `0x7001e000`, `0x7001f000` | EMC | RAM signals and timings, with both channels | 78 | H25 | LH |
| `0x60020000` | APB DMA | data copy for the peripherals, 32 channels | 104–119, 128–143 | H2 | LH |
| `0x60008000` | AHB DMA | data copy for the BPMP |  | H1 | H |

### Video and GPU

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x50000000` | HOST1X | command queue of the video blocks | 65, 67 | L28 | LH |
| `0x54200000` | DC A | builds the image for the console's own screen | 73 | L27 | LH |
| `0x54240000` | DC B | builds the image for the TV | 74 | L26 | LH |
| `0x54300000`, `0x54400000` | DSI | link to the panel, 4 lanes |  | H16, U18 | LH |
| `0x700e3000` | MIPI CAL | calibrates the DSI signals |  | H24 | LH |
| `0x54580000` | SOR1 | DisplayPort output, which the dock converts to HDMI | 75 in hekate, 76 in Linux | X23 | LH |
| `0x54040000` | DPAUX1 | DisplayPort auxiliary channel | 11 | Y15 | LH |
| `0x70015000` | CEC | TV control over HDMI; pin `CC0` is unused on the V2 | 3 | W8 | L |
| `0x70030000` | HDA | HDMI audio | 81 | V29 | L |
| `0x57000000`, `0x58000000`, `0x538f0000` | GPU | Maxwell GM21B | 157, 158 | X24 | LH |
| `0x54340000` | VIC | resizes and blends images | 72 | X18 | LH |
| `0x54480000` | NVDEC | decodes video | 9 | Y2 | LH |
| `0x544c0000` | NVENC | encodes video | 68 | Y27 | LH |
| `0x54380000` | NVJPG | hardware JPEG | 8 | Y3 | LH |
| `0x54500000`, `0x54100000` | TSEC, TSECB | security processors | 50, 80 | U19, Y14 | LH |
| `0x54080000`, `0x54600000`, `0x54680000`, `0x546c0000` | VI, ISP, ISPB, camera I2C | camera; the Switch has none (off in Linux) | 17, 69–71 | L20, L23, L3, Y16 | L |

### Audio (APE)

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x702c0000` | APE | start of the audio area | 102, 103 | Y6 | H |
| `0x702d0000`, `0x702d0800` | ADMAIF, AXBAR | memory input and output; crossbar that links the audio blocks |  |  | LH |
| `0x702d1000`, `0x702d1100`, `0x702d1200`, `0x702d1300`, `0x702d1400` | I2S1 to I2S5 | link to the audio chip; Linux only enables I2S1 and I2S2 |  |  | LH |
| `0x702d2000`, `0x702d2200`, `0x702d2400`, `0x702d2600` | SFC1 to SFC4 | changes the sample rate |  |  | L |
| `0x702d3000`, `0x702d3100`, `0x702d3800`, `0x702d3900` | AMX1, AMX2, ADX1, ADX2 | merges and splits channels |  |  | L |
| `0x702d4000`, `0x702d4100`, `0x702d4200` | DMIC1 to DMIC3 | digital microphone; the console has no microphone |  |  | L |
| `0x702d7000`, `0x702d7100`, `0x702d7200`, `0x702d7300`, `0x702d7400`, `0x702d7500` | AFC1 to AFC6 | evens out the difference between clocks |  |  | L |
| `0x702d8000`, `0x702d8400` | OPE1, OPE2 | equalizer and compressor |  |  | L |
| `0x702d8c00` | SPKPROT | speaker protection |  |  | L |
| `0x702da000`, `0x702da200` | MVC1, MVC2 | volume |  |  | L |
| `0x702dbb00` | AMIXER | mixes the sounds |  |  | L |
| `0x702de000`, `0x702de200` | IQC1, IQC2 | I/Q sample input (off in Linux) |  |  | L |
| `0x702e2000` | ADMA | data copy for audio |  |  | LH |
| `0x702ef000`, `0x702ec000`, `0x702ee000` | ADSP | audio processor (Cortex-A9) and its memory |  |  | LH |
| `0x702f9000`, `0x702fa000` | AGIC | audio interrupts | 102, 103 |  | L |

### Power, temperature, identification and pins

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x7000e400` | PMC | block power, reset and sleep | 24 |  | LH |
| `0x7000e000` | RTC | real-time clock of the SoC | 2 | L4 | LH |
| `0x700e2000`, `0x70040000` | SOC_THERM, CCROC | internal temperature; slows the CPU down if it gets hot | 48, 51 | U14 | LH |
| `0x70014000` | TSENSOR | temperature sensors of the chip |  | V4 | H |
| `0x70110000` | CL-DVFS | adjusts the CPU voltage by itself | 62 | W27 | LH |
| `0x7000f800` | FUSE | fuses: chip model, revision and calibration |  | H7 | LH |
| `0x7000fc00` | KFUSE | HDCP keys |  | H8 | LH |
| `0x70000000`, `0x70000800` | APB_MISC | chip identification at `0x70000804` |  |  | LH |
| `0x70003000`, `0x700008d4` | PINMUX | function of each pin; drive strength of each pin |  |  | LH |
| `0x6000d000` | GPIO | pins A to FF, eight banks of `0x100` | 32–35, 55, 87, 89, 125 | L8 | LH |
| `0x60024000` | VGPIO | virtual GPIO | 16 |  | H |

### Security

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x70012000` | SE | cryptography: AES, RSA and SHA | 58 | V31 | LH |
| `0x70412000`, `0x70420000` | SE2, PKA1 | second cryptography block, T210B01 only | 190, 191 |  | LH |
| `0x7c010000` | TZRAM | internal memory of the secure monitor |  |  | H |

### Communication

| Address | Block | What it does | Interrupt | Clock | Source |
|---|---|---|---|---|---|
| `0x7000c000` | I2C1 | see [buses](#buses) | 38 | L12 | LH |
| `0x7000c400` | I2C2 | see buses | 84 | H22 | LH |
| `0x7000c500` | I2C3 | see buses | 92 | U3 | LH |
| `0x7000c700` | I2C4 | no part on the V2 | 120 | V7 | LH |
| `0x7000d000` | I2C5 | see buses | 53 | H15 | LH |
| `0x7000d100` | I2C6 | no part on the V2 | 63 | X6 | LH |
| `0x7000d400`, `0x7000d600`, `0x7000d800` | SPI1 to SPI3 | unused (off in Linux) | 59, 82, 83 | H9, H12, H14 | L |
| `0x7000da00` | SPI4 | see buses | 93 | U4 | L |
| `0x70410000` | QSPI | unused (off in Linux) | 10 | Y19 | L |
| `0x70006000` | UART-A | debugging (off in Linux) | 36 | L6 | LH |
| `0x70006040` | UART-B | see buses | 37 | L7 | LH |
| `0x70006200` | UART-C | see buses | 46 | H23 | LH |
| `0x70006300` | UART-D | see buses | 90 | U1 | LH |
| `0x7000a000` | PWM | channel 0: screen backlight; channel 1: fan |  | L17 | LH |
| `0x700b0000` | SDMMC1 | microSD card | 14 | L14 | LH |
| `0x700b0200` | SDMMC2 | game card reader (off in Linux) | 15 | L9 | LH |
| `0x700b0400` | SDMMC3 | unused; pins `P0` to `P5` became GPIO (off in Linux) | 19 | U5 | LH |
| `0x700b0600` | SDMMC4 | eMMC (off in Linux) | 31 | L15 | LH |
| `0x01003000`, `0x01003800`, `0x11fff000` | PCIe | port 2, one lane: Wi-Fi | 98, 99 | U6, U8, U10 | L |
| `0x70090000`, `0x70098000`, `0x70099000` | XUSB host | USB with the console as the host | 39, 40, 49 | U25 | LH |
| `0x700d0000`, `0x700d8000`, `0x700d9000` | XUSB device | USB with the console as the device | 44 | U31 | LH |
| `0x7009f000` | XUSB PADCTL | USB and PCIe pins | 49 | W14 | LH |
| `0x7d000000`, `0x7d004000` | Old USB (ChipIdea) | the one used by recovery mode (RCM); only the BPMP can reach it | 20, 21 | L22 | H |

## Buses

| Bus | Pins | Speed | Parts | Source |
|---|---|---|---|---|
| I2C1 `0x7000c000` | SCL `J1`, SDA `J0` | 100 kHz | `0x18` BM92T36, `0x1c` RT5639, `0x36` MAX17050, `0x4c` TMP451, `0x6b` BQ24193 | LHN |
| I2C2 `0x7000c400` | SCL `J2`, SDA `J3` | 400 kHz | `0x29` BH1730 | LHN |
| I2C3 `0x7000c500` | SCL `F0`, SDA `F1` | 400 kHz | `0x49` touch (Nintendo calls it FTM3BD56) | LHN |
| I2C5 `0x7000d000` | SCL `Y3`, SDA `Y4` | 400 kHz | `0x33` MAX77812, `0x3c` MAX77620, `0x68` MAX77620 clock | LHN |
| SPI4 `0x7000da00` | SCK `C5`, MOSI `C7`, MISO `D0`, CS `C6` | 8 MHz | ICM-40607 accelerometer | LN |
| I2S1 `0x702d1000` | FS `B0`, DIN `B1`, DOUT `B2`, SCLK `B3`, MCLK `BB0` | 48 kHz | RT5639 | L |
| I2S2 `0x702d1100` | FS `AA0`, SCLK `AA1`, DIN `AA2`, DOUT `AA3` | 8 kHz | Linux does not say which; it is mono PCM, so probably Bluetooth voice | L |
| UART-A `0x70006000` | TX `U0`, RX `U1`, RTS `U2`, CTS `U3` |  | debugging | LN |
| UART-B `0x70006040` | TX `G0`, RX `G1`, RTS `G2`, CTS `G3` |  | right Joy-Con | LHN |
| UART-C `0x70006200` | TX `D1`, RX `D2`, RTS `D3`, CTS `D4` |  | left Joy-Con | LHN |
| UART-D `0x70006300` | TX `I4`, RX `I5`, RTS `I6`, CTS `I7` | up to 3 Mbaud | Bluetooth | LN |
| PCIe `0x01003000`, port 2 | reset `A3`, clock `A4`, wake `A2` | 1 lane | Wi-Fi BCM4356 | L |
| SDMMC1 `0x700b0000` | CLK `M0`, CMD `M1`, data `M5` to `M2` | 4 bits, up to 208 MHz | microSD | LH |
| SDMMC2 `0x700b0200` | no number | 8 bits | Lotus3, the game card chip | LN |
| SDMMC4 `0x700b0600` | no number | 8 bits, up to 200 MHz | eMMC | LH |
| DSI `0x54300000` | no number | 4 lanes | panel | LH |
| DisplayPort `0x54580000` | no number; detection `CC1` |  | USB-C port, up to the dock | L |
| USB `0x70090000` | no number | USB 2 port 0, USB 3 port 0 | USB-C port | L |
| PWM `0x7000a000` | channel 0 `V0`, channel 1 `V4` |  | screen backlight, fan | LHN |

I2C4 (`0x7000c700`) and I2C6 (`0x7000d100`) have no part on the V2. The MAX77620 also uses interrupt 86 of the SoC.

Nintendo's system supports two power layouts for the V2. On this console the MAX77812 is at `0x33` and also feeds the RAM
(hekate shows `max77812-3`). In the other one it is at `0x31`, and the RAM has its own regulator, the FAN53528, at `0x52`.

## Pins

They all belong to the GPIO block (`0x6000d000`). The bus pins are in the table above.

| Pin | Nintendo's name | Direction | What it does | Source |
|---|---|---|---|---|
| `A5` | `Vdd50AEn` | out | turns on the 5 V for the fan and the Joy-Cons, with the console on battery | LHN |
| `E4` | `PowSdEn` | out | turns on the 3.3 V for the microSD | LHN |
| `E6` | `ExtconDetS` | in | left Joy-Con attached (active low) | LHN |
| `H0` | `WifiRfDisable` | out | turns the Wi-Fi radio off | LN |
| `H1` | `WifiReset` | out | Wi-Fi reset | LN |
| `H2` | `WifiWakeHost` | in | Wi-Fi wakes the console | LN |
| `H3` | `ApWakeBt` | out | the console wakes Bluetooth | LN |
| `H4` | `BtRst` | out | Bluetooth reset | LN |
| `H5` | `BtWakeAp` | in | Bluetooth wakes the console | LN |
| `H6` | `ExtconDetU` | in | right Joy-Con attached (active low) | LHN |
| `H7` | `BtGpio5` | out | extra Bluetooth line | LN |
| `I0` | `PowLcdVddPEn` | out | turns on the +5 V for the panel | LHN |
| `I1` | `PowLcdVddNEn` | out | turns on the −5 V for the panel | LHN |
| `J5` | `OtgFet1ForSdev` | out | charger OTG mode, for development kits | LN |
| `J7` | `TpReset` | out | touch reset | LHN |
| `K0` | `BtGpio2` | in | extra Bluetooth line | LN |
| `K1` | `BtGpio3` | in | extra Bluetooth line | LN |
| `K2` | `BtGpio4` | in | extra Bluetooth line | LN |
| `K3` | `ExtconChgU` | out | charges the right Joy-Con | LHN |
| `K4` | `CradleIrq` | in | USB-C controller interrupt | LN |
| `K5` | `PdVconnEn` | out | turns on the USB-C VCONN | LN |
| `K6` | `Max77812Irq` | in | MAX77812 interrupt | N |
| `L0` | `OtgFet2ForSdev` | out | charger OTG mode, for development kits | LN |
| `P0` | `SdevCoaxSel1` | in | coaxial cable switch of the development kit | LN |
| `P2` | `ProdType3` | in | product type | N |
| `P3` | `ProdType2` | in | product type | N |
| `P4` | `ProdType1` | in | product type | N |
| `P5` | `ProdType0` | in | product type | N |
| `S0` | `DebugControllerDet` | in | a debug controller is present | N |
| `S1` | `BattChgStatus` | in | charging status | LN |
| `S3` | `GameCardCd` | in | a game card is inserted | LN |
| `S6` | `BattChgEnableN` | out | turns on battery charging (active low) | LN |
| `S7` | `FanTach` | in | fan rotation | LHN |
| `V0` | `LcdBacklight` | out | screen brightness (PWM, channel 0) | LHN |
| `V1` | `PowLcdBlEn` | out | turns on the screen backlight | LHN |
| `V2` | `LcdReset` | out | panel reset | LHN |
| `V4` | `CpuFan` | out | fan speed (PWM, channel 1) | LHN |
| `V5` | `PdRstN` | out | USB-C controller reset | LN |
| `V6` | `CodecHpDetIrq` | in | headphones plugged in | LN |
| `X1` | `TpIrq` | in | touch interrupt | LN |
| `X2` | `MotionInt` | in | accelerometer interrupt | LN |
| `X3` | `Vdd5V3En` | out | turns on the 5 V the console sends out through USB-C | LN |
| `X4` | `TempAlert` | in | temperature sensor alert | LN |
| `X6` | `ButtonVolUp` | in | volume + button | LHN |
| `X7` | `ButtonVolDn` | in | volume − button | LHN |
| `Y0` | `BattMgicIrq` | in | battery gauge interrupt | LN |
| `Y1` | `RecoveryKey` | in | recovery key (HOME) | LHN |
| `Z0` | `Bq24190Irq` | in | charger interrupt | LN |
| `Z1` | `SdCd` | in | a microSD card is inserted | LHN |
| `Z2` | `SdevCoaxSel0` | in | coaxial cable switch of the development kit | N |
| `Z3` | `SdWp` | in | microSD write protection | LN |
| `Z4` | `CodecLdoEnTemp` | out | turns on the internal regulator of the audio chip (active high) | LN |
| `BB2` | `RamCode3` | in | boot configuration | LN |
| `BB3` | `GameCardReset` | out | reset of the game card chip (Lotus3) | LN |
| `BB4` | `CodecAlert` | in | audio chip interrupt | LN |
| `CC1` |  | in | the dock connected a TV (DisplayPort function, not GPIO) | L |
| `CC2` | `RamCode2` | in | boot configuration | LN |
| `CC3` | `ExtconChgS` | out | charges the left Joy-Con | LHN |
| `CC4` | `Vdd50BEn` | out | turns on the same 5 V, with the USB cable plugged in | LHN |

The power button has no pin on the V2: it comes through the MAX77620, in bit `EN0` of the `ONOFFSTAT` register. `X5`, which
has that name, is only connected on the Lite.

**Only on other models** (25):
`B4`, `B5`, `C0`, `C1`, `C2`, `E0`, `E1`, `E2`, `E3`, `E5`, `E7`, `I2`, `J4`,
`J6`, `K7`, `S2`, `S5`, `T0`, `T1`, `V3`, `X5`, `Y5`, `BB1`, `CC5`, `CC6`.
`E5`, for example, powers the game card on the V1, but not on the V2.

**Unused** (24):
`A0`, `A1`, `A6`, `B6`, `B7`, `C3`, `C4`, `I3`, `L1`, `P1`, `S4`, `V7`, `X0`,
`Y2`, `Z5`, `CC0`, `CC7`, `DD0`, `EE0`, `EE1`, `EE2`, `EE3`, `EE4`, `EE5`.
`A0` and `A1` belong to port 1 of the PCIe, which is off.

## Power

### MAX77620 (I2C5, `0x3c`)

| Output | Voltage | Feeds | Always on | Source |
|---|---|---|---|---|
| `SD0` | 0.625 to 1.4 V | SoC core | yes | LHN |
| `SD1` | 1.05 to 1.175 V | RAM | yes | LHN |
| `SD2` | 1.325 V | input of `LDO0`, `LDO1`, `LDO7` and `LDO8` | yes | LHN |
| `SD3` | 1.8 V | general use: audio, screen, Bluetooth and board signals | yes | LHN |
| `LDO0` | 1.2 V | panel (DSI) |  | LHN |
| `LDO1` | 1 V (1.05 V on Nintendo's system) | USB 3 and PCIe |  | LHN |
| `LDO2` | 1.8 or 3.3 V | microSD signals |  | LHN |
| `LDO3` | 3.1 V | game card |  | LHN |
| `LDO4` | 0.8 V (0.85 V on Nintendo's system) | real-time clock | yes | LHN |
| `LDO5` | 1.8 V | game card signals |  | LHN |
| `LDO6` | 2.9 V | touch and light sensor |  | LHN |
| `LDO7` | 1 V (1.05 V on Nintendo's system) | USB 3 |  | LHN |
| `LDO8` | 1 V (1.05 V on Nintendo's system) | DisplayPort |  | LHN |
| `GPIO3` | 3.3 V | general 3.3 V: USB, DisplayPort and microSD | yes | L |
| `GPIO4` |  | 32 kHz clock output |  | L |

### MAX77812 (I2C5, `0x33`)

| Output | Voltage | Feeds | Always on | Source |
|---|---|---|---|---|
| `M1`, `M2` | 0.25 to 1.525 V | GPU, with two phases |  | LHN |
| `M3` | 0.55 to 0.65 V (0.6 V on Nintendo's system) | RAM | yes | LHN |
| `M4` | 0.25 to 1.525 V | CPU | yes | LHN |

The voltages are the limits set in Linux. What is switched by a pin (screen, microSD, fan, Joy-Cons and USB-C) is in the pin
table.

## eMMC

Read on this console by hekate, in sectors of 512 bytes. It is the same layout that
[SwitchBrew](https://switchbrew.org/wiki/Flash_Filesystem) describes.

| Partition | Starts at | Sectors | Size | What it holds |
|---|---|---|---|---|
| `BOOT0` | `0x0` | `0x2000` | 4 MB | boot programs (separate area) |
| `BOOT1` | `0x0` | `0x2000` | 4 MB | safe mode boot programs (separate area) |
| `RPMB` | `0x0` | `0x2000` | 4 MB | protected area, which the Switch does not use (separate area) |
| `PRODINFO` | `0x22` | `0x1fde` | 4 MB | factory calibration and console numbers: do not share it |
| `PRODINFOF` | `0x2000` | `0x2000` | 4 MB | more calibration |
| `BCPKG2-1`, `BCPKG2-2` | `0x4000`, `0x8000` | `0x4000` each | 8 MB each | system kernel and its backup |
| `BCPKG2-3`, `BCPKG2-4` | `0xc000`, `0x10000` | `0x4000` each | 8 MB each | safe mode kernel and its backup |
| `BCPKG2-5`, `BCPKG2-6` | `0x14000`, `0x18000` | `0x4000` each | 8 MB each | repair kernel, written at the factory, and its backup |
| `SAFE` | `0x1c000` | `0x20000` | 64 MB | safe mode |
| `SYSTEM` | `0x3c000` | `0x500000` | 2.5 GB | system |
| `USER` | `0x53c000` | `0x3400000` | 26.0 GB | games and saves |

## Chips on the boards

Markings read by other people on other units, so the ones in this console may differ. They cover what no software can see.

| Where | Chip | What it does | Source |
|---|---|---|---|
| V2 console, board `HAD-CPU-10` | NVIDIA ODNX10-A1 | SoC (T210B01) | SwitchBrew |
|  | Maxim MAX77620HEWJ and MAX77812EWB | power | SwitchBrew |
|  | Broadcom BCM4356XKUBG | Wi-Fi and Bluetooth | SwitchBrew |
|  | Realtek ALC5639, the same as RT5639 | audio | SwitchBrew |
|  | `B1834 GCBRG HAC STD T1439218` | game card (Lotus3) | SwitchBrew |
| V1 console | Pericom PI3USB30532 | switches the USB-C port between USB 3 and DisplayPort; no source found for the V2 | iFixit |
|  | Delta, 5 V and 0.33 A | fan | iFixit |
| Both Joy-Cons | Broadcom BCM20734 | processor and Bluetooth | SwitchBrew |
|  | ST LSM6DS3H | accelerometer and gyroscope | SwitchBrew |
|  | TI BQ24072 | battery charging | SwitchBrew |
|  | Macronix MX25U4033E | flash memory | SwitchBrew |
| Right Joy-Con | ST STM32P411 | microcontroller | SwitchBrew |
|  | ST ST21NFCB | NFC | SwitchBrew |
| Dock | MegaChips STDP2550 | converts DisplayPort to HDMI | SwitchBrew |
|  | VIA VL210 or Genesys GL3510 | USB 3 hub | SwitchBrew |
|  | STM32 `32P048` | controls the converter | SwitchBrew |
|  | ROHM BM92T17 and BM92T55 | USB-C power controllers | SwitchBrew |

Sources: SwitchBrew ([Hardware](https://switchbrew.org/wiki/Hardware), [Joy-Con](https://switchbrew.org/wiki/Joy-Con) and
[Dock](https://switchbrew.org/wiki/Dock)) and the
[iFixit teardown](https://www.ifixit.com/Teardown/Nintendo+Switch+Teardown/78263), which is of the V1.
