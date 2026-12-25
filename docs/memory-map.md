# STM32F446RE memory map

| Flash sector | Start | End inclusive | Size | Phase 1 allocation |
|---|---|---|---:|---|
| 0 | 0x08000000 | 0x08003FFF | 16 KiB | Bootloader |
| 1 | 0x08004000 | 0x08007FFF | 16 KiB | Unassigned |
| 2 | 0x08008000 | 0x0800BFFF | 16 KiB | Unassigned |
| 3 | 0x0800C000 | 0x0800FFFF | 16 KiB | Unassigned |
| 4 | 0x08010000 | 0x0801FFFF | 64 KiB | Unassigned |
| 5 | 0x08020000 | 0x0803FFFF | 128 KiB | Application |
| 6 | 0x08040000 | 0x0805FFFF | 128 KiB | Unassigned |
| 7 | 0x08060000 | 0x0807FFFF | 128 KiB | Unassigned |

Both linker scripts use 128 KiB of SRAM at 0x20000000, with the initial stack at 0x20020000.

The old 224 KiB layout spanning sectors 2–5 is superseded. The application origin, vector table, programming pointer and sector erase now agree on sector 5. The maximum linked image is 131,072 bytes. The serial receiver does not enforce that limit.

The configuration, log and OTA regions in the initial proposal have no active storage implementation. Unassigned sectors are outside both linked images.
