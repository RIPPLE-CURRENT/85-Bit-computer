# PCB 2 — Serial, parallel I/O and keyboard

**Status (13 December 2026):** Serial console and PS/2 keyboard operational. Basic PPI output testing completed; sound and SNES interfaces not commissioned.

## I/O allocation

| Port (hex) | Device |
|---|---|
| 00 | 8251A UART data |
| 01 | 8251A status/control |
| 10 | 8255 Port A — keyboard ASCII |
| 11 | 8255 Port B — reserved for controllers |
| 12 | 8255 Port C |
| 13 | 8255 control |
| 20 | Planned SN76489AN sound |

The 8085 uses separate I/O cycles. Any additional PPI shown in earlier drawings is not part of the confirmed operational baseline.

## 8251A serial interface

19200 baud, 8 data bits, no parity, one stop bit, no flow control. A 1.8432 MHz oscillator divided by six using 74LS92 supplies 307.2 kHz TxC/RxC. The UART uses x16 mode (mode word 4Eh, command 37h). Terminal settings must match. TTL serial is not directly compatible with RS-232 voltage levels.

## 8255 and keyboard V0.4.1

Mode word 9Ah selects mode 0, PA input, PB input, PC upper input and PC lower output.

| ATtiny2313 signal | Connection |
|---|---|
| PD0 (pin 2) | PS/2 clock |
| PD1 (pin 3) | PS/2 data |
| PB0–PB7 (pins 12–19) | 8255 PA0–PA7 |
| PD3 (pin 7) | 8255 PC4 (pin 13), DATA_READY |
| PD2 (pin 6) | 8255 PC5 (pin 12), unused ACK |

Internal 8 MHz oscillator; active-high READY, nominal 20 ms high and 5 ms low; 32-byte FIFO. PC4 mask is 10h. No hardware acknowledgement: software must observe both pulse phases and may miss characters. Keyboard LED commands are not implemented. BIOS KEYREADY/KEYREAD/CONREADY are at 0121h/0124h/0127h; GETCHAR accepts serial or keyboard. Ctrl+C from both inputs has been operator-tested in BASIC.

## Planned sound and controllers

SN76489AN at I/O 20h, with proposed 74LS138 decode and LM380 amplifier. Check decoder qualification, PSG write timing/READY and amplifier supply requirements before implementation; a 5 V LM380 supply is not assumed valid.

Proposed SNES assignments PB0 clock, PB1 latch, PB2/PB3 data are not compatible with mixed input/output on one 8255 mode-0 port. Revise the pin allocation or add suitable external circuitry before wiring. No controller operation is claimed.

See [technical reference](../docs/V1.5.0-technical-reference.md).

## Original design illustration

Retained for historical reference; current text takes precedence over unvalidated allocations in the illustration.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c1e2c1ad-0509-44a0-b5e3-bd3e0b91a2b2" />

