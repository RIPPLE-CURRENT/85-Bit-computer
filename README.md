# Modular Intel 8085 Computer
<p align="center">
<img width="1395" height="650" alt="github-original-logo" src="https://github.com/user-attachments/assets/e8988773-652f-4a6a-8cf0-3520545f9e69" />
</p>
A modular 8-bit homebrew computer built around the Intel 8085, with a working serial console, PS/2 keyboard and ROM-resident Microsoft BASIC. RP2040 VGA, sound and game controllers are planned expansion hardware.

## Current milestone — V1.5.0 (13 December 2026)

The 3 MHz CPU, 16 KiB mapped ROM, 32 KiB SRAM, 8251A serial interface (19200 baud, 8N1) and basic 8255 I/O are operational. BIOS V1.5.0 runs Microsoft BASIC port V0.5 directly from ROM, with **31,948 bytes free**. Keyboard firmware V0.4.1 provides PS/2 input alongside serial. The monitor supports memory inspection/editing, Intel HEX loading, and BASIC cold (`B`) and warm (`W`) starts.

See [technical reference](docs/V1.5.0-technical-reference.md), [hardware validation](docs/V1.5.0-validation.md) and [changelog](CHANGELOG.md).


## System architecture
<p align="center">
<img width="770" height="334" alt="image" src="https://github.com/user-attachments/assets/40f3316c-780f-4d07-b410-e2983e4f82bc" />
</p>

## Fixed 8085 memory map

All addresses hexadecimal. The 8085 has a 16-bit memory address bus and an independent 8-bit I/O address space.
<p align="center">
<img width="458" height="336" alt="image" src="https://github.com/user-attachments/assets/1d9182b7-a357-40f5-85d2-852dab6e0b5b" />
</p>
The 8 KiB VRAM window is **not** the full video memory size. The RP2040 has 264 KiB internal SRAM in total; a preliminary target is **192 KiB shared video allocation**, equivalent to 24 × 8 KiB banks. Actual available capacity depends on firmware, framebuffers, tilemaps, sprites, and audio buffers.

### Current RAM conventions

| Address | Use |
|---|---|
| `8000–FDFF` | User RAM and BASIC workspace |
| `FE00–FEFF` | BIOS workspace |
| `FF00` | Keyboard state |
| `FF01–FFFF` | Reserved BIOS stack area |

ROM: `0000–1FFF` BIOS and reserved expansion; `2000–3FFF` BASIC. Expansion: `4000–5FFF`; planned VRAM window: `6000–7FFF`.

## Historical video / audio design diagrams (not yet validated)
<p align="center">
<img width="435" height="218" alt="image" src="https://github.com/user-attachments/assets/90cbc19c-c615-4357-9e50-d34d729b9969" />
</p>
<p align="center">
<img width="418" height="213" alt="image" src="https://github.com/user-attachments/assets/0b8d56b7-28bc-4cc4-b100-341976df0698" />
</p>

These diagrams show earlier design proposals. The planned SN76489AN sound generator is I/O-mapped at `20h`; VGA register assignments remain provisional.

## I/O allocations (historical diagram)
<p align="center">

 <img width="1536" height="1024" alt="8085 Monitor System Infographic (1)" src="https://github.com/user-attachments/assets/40150d1f-bed4-480e-8c5f-bcf5b7160e02" />
 

</p>

Current tested I/O: 8251A at `00–01h`, 8255 at `10–13h`. Additional PPI and controller interfaces are not commissioned. VGA bus testing awaits 5 V/3.3 V interface buffers. Do not connect the 5 V bus directly to RP2040 GPIO.

## Board documentation

- [PCB 1 — CPU, ROM, RAM, reset and bus](01-cpu-board/01-cpu-board.md)
- [PCB 2 — Serial, 8255s, keyboard and SNES](02-io-board/02-io-board.md)
- [PCB 3 — RP2040 VGA, audio and VRAM](03-video-audio/03-video-audio.md)


