# Changelog

## V1.5.0 — 2026-12-13
- ROM-resident Microsoft BASIC port V0.5 at 2000h–3FFFh.
- B cold start and W warm start; MONITOR returns to BIOS.
- 31,948 bytes free versus 23,756 in the previous RAM-resident baseline (+8,192 bytes).
- Operator-confirmed program editing, warm retention, dual-input Ctrl+C and large array test.
- VGA integration pending buffers.

## V1.4.1
- CONREADY at 0127h; BASIC V0.4 uses unified input readiness.
- PS/2 and serial Ctrl+C validated.

## V1.4.0
- PS/2 keyboard integration, KEYREADY and KEYREAD.
- Keyboard firmware V0.4.1.

## V1.3
- Stable serial monitor at 19200 baud, improved input parsing and editing.

This changelog documents development milestones; it does not imply published binary releases. BASIC redistribution terms require review before publishing firmware/source containing third-party BASIC.
