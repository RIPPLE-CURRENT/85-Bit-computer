# PCB 3 — RP2040 VGA and video memory

**Status (13 December 2026):** Design and firmware development stage. Hardware integration is pending suitable 5 V/3.3 V interface buffers. No VGA bus operation is claimed.

## Architecture and allocation

The RP2040 is intended to generate VGA independently of the 8085, with an 8 KiB bank-switched CPU-visible VRAM window at 6000h–7FFFh. The RP2040 has 264 KiB SRAM in total; a 192 KiB video allocation (24 banks) is a preliminary target, not a guaranteed capacity. Firmware, framebuffers and other data share SRAM. The 4000h–5FFFh range remains free expansion in the current map; any register mapping there requires explicit allocation.

Planned functions include text display, cursor, scrolling, graphics and eventual sprites. Text geometry, colour format, register protocol and bank-selection mechanism remain provisional.

## 8085 bus interface

| Signal | Intended role |
|---|---|
| AD0–AD7 | Multiplexed low address and bidirectional data |
| A8–A15 | High address / window decoding |
| ALE | Latch low address during address phase |
| /RD | Selected read strobe |
| /WR | Selected write strobe |
| IO/M | Qualify memory versus I/O cycles |
| READY | Wait-state control, proposed Pico-generated |
| RESET OUT | Peripheral reset coordination |

Use /RD and /WR with IO/M and address qualification rather than requiring separate derived memory/I/O strobes. S0 and S1 are not required by the intended interface. Preserve the existing Pico GPIO wiring; verify the exact GP0–GP9 assignments against the hardware before firmware or schematic changes. No pin-level wiring table is asserted here.

During a selected read, enable the card-to-CPU data path only when valid data is available. During writes, capture CPU data without driving the CPU bus. Outside selected reads the card must be high impedance. Verify ALE latch timing, direction control and bus turnaround with a logic analyser.

## Voltage and READY requirements

RP2040 GPIO is not 5 V tolerant. Use suitable level translation on all CPU-to-Pico signals, including control and address signals. Verify Pico-to-CPU logic thresholds and use appropriate output buffering. A defined idle-high READY state is required; confirm pull-up value, driver topology, reset behavior and wait-state timing. Avoid contention between READY drivers. The Pico must be able to meet READY setup timing; software response alone is not assumed adequate.

## Integration sequence

1. Verify level translators, power rails, common ground and idle states.
2. Test Pico firmware and VGA output independently.
3. Use a separate test controller or logic analyser to verify ALE, address decode and strobes.
4. Verify selected read/write direction and high impedance when unselected.
5. Test READY wait states and reset recovery.
6. Test VRAM read/write and bank boundaries.
7. Integrate BIOS text output and console routing without changing existing API entry points.

## Audio

Earlier drawings may show RP2040 memory-mapped audio. The current separate sound proposal is SN76489AN at I/O 20h; it is not commissioned. No fixed VGA/audio register protocol is confirmed.

See [technical reference](../docs/V1.5.0-technical-reference.md).

## Original design illustration

Retained for historical reference; it is not a verified wiring schematic.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c6017448-f655-4c27-9e32-128e99c01ba5" />
