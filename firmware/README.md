# 85-BIT firmware V1.5.0

Publication staging: firmware files are pending upload. This document is not a firmware release.

| Component | Version | Status |
|---|---|---|
| BIOS monitor | 1.5.0 | Operator-tested |
| NASCOM BASIC port | 0.5 | Operator-tested |
| Combined ROM | 1.5.0 | 16 KiB, 0000–3FFF |
| PS/2 keyboard | 0.4.3 | Compiled; hardware validation pending |

## Build
Use the 85-BIT simulator assembler for the BIOS and z88dk-z80asm for BASIC. Preserve the supplied build and merge scripts. Keyboard firmware targets ATtiny2313 using AVR-GCC. See the supplied source packages for exact commands.

## Third-party copyright
NASCOM ROM BASIC 4.7 copyright Microsoft (1978). Grant Searle's modifications are non-commercial only; acknowledgement: https://searle.wales/. Phillip Stevens' later modifications identify MPL-2.0, https://mozilla.org/MPL/2.0/, while some upstream files have non-commercial notices. Preserve all original notices. Upstream: https://github.com/feilipu/NASCOM_BASIC_4.7/tree/master/rc2014_NascomBasic32k_8085 . Redistribution rights for the complete BASIC implementation have not been established. No project-wide licence is asserted for third-party code.

## Validation
See ../docs/V1.5.0-validation.md for operator-reported tests. Independent reproducible build verification remains pending.
