# PCB 1 — CPU, ROM, RAM and system bus

**Status (13 December 2026):** Operational with BIOS V1.5.0 and ROM BASIC V0.5. This is an as-operated documentation baseline, not a verified manufacturing schematic.

## Core hardware

| Function | Configuration |
|---|---|
| CPU | Mitsubishi M5L8085AP (8085-compatible) |
| System clock | 3 MHz |
| ROM | AT28C256, lower 16 KiB mapped |
| RAM | 32 KiB SRAM |
| Address bus | 16 bits; AD0–AD7 multiplexed with data |
| Bus control | ALE, /RD, /WR, IO/M |
| Expansion | READY and RESET OUT available for integration |

ALE permits the low address byte to be latched before AD0–AD7 are used for data. Memory and I/O cycles are distinguished by IO/M (low for memory, high for I/O). Expansion devices must release the shared data bus outside selected read cycles.

## Memory map

| Range (hex) | Size | Function |
|---|---:|---|
| 0000–1FFF | 8 KiB | BIOS, monitor and reserved driver space |
| 2000–3FFF | 8 KiB | Microsoft BASIC |
| 4000–5FFF | 8 KiB | Free expansion |
| 6000–7FFF | 8 KiB | Planned bank-switched VRAM |
| 8000–FDFF | 31.5 KiB | User RAM and BASIC workspace |
| FE00–FEFF | 256 B | BIOS workspace |
| FF00 | 1 B | Keyboard state |
| FF01–FFFF | 255 B | Reserved stack area |

Reset entry is 0000h. BIOS API starts at 0100h; BASIC cold/warm entries are 2000h/2003h. BASIC reports 31,948 bytes free.

## AT28C256 socket configuration

The earlier schematic uses a 27256 EPROM symbol. The installed AT28C256 EEPROM has different functions on pins 1 and 27.

| Pin | AT28C256 function | Current configuration / requirement |
|---|---|---|
| 1 | A14 | Grounded in the reported schematic; lower 16 KiB selected |
| 27 | /WE | Must be held high for read-only operation |
| 20 | /CE | ROM address select |
| 22 | /OE | Read enable |
| 28 | VCC | +5 V |
| 14 | GND | Ground |

For the reported J1 wiring (pin 1 GND, pin 2 to socket pin 27, pin 3 +5 V), fit the jumper across J1 pins 2–3. Verify wiring and jumper position with power removed. Do not leave /WE floating or select ground. Physical jumper position is not yet confirmed. The current jumper is not a ROM bank selector when an AT28C256 is fitted.

A future revision could permanently pull /WE high and route A14 to a bank-selection jumper; this is not implemented.

## Validation and expansion

Operator-reported tests include boot, RAM pattern/address checks, Intel HEX loading and execution, and ROM BASIC operation. These do not constitute exhaustive electrical or RAM testing. READY must have a defined idle-high state; verify the pull-up and expansion driver arrangement before connecting VGA. Do not connect 5 V outputs directly to RP2040 GPIO.

See [technical reference](../docs/V1.5.0-technical-reference.md) and [validation](../docs/V1.5.0-validation.md).
