# Dual-Slot Bootloader for STM32F429ZI

A bootloader for the STM32F429ZI (Arm Cortex-M4F, 2 MB flash, 256 KB RAM) on a NUCLEO-F429ZI board, written from scratch in C.
It starts an application, updates it over UART, checks each image with a CRC, and keeps two
application slots so it can roll back to the last good image if an update fails.

> **Status:** work in progress. The table below shows what is finished.

## Roadmap

| Part | Topic | Status |
|------|-------|--------|
| 1 | Foundations: memory map, reset sequence, vector table, startup code | In progress |
| 2 | Splitting flash, linker scripts, relocating the vector table, the jump to the application | Not started |
| 3 | Firmware update over UART, flash programming, CRC-32 image check | Not started |
| 4 | CAN, CAN-TP and UDS (theory, studied alongside) | Not started |
| 5 | Dual slots, boot metadata, rollback | Not started |
| 6 | Over-the-air update via ESP32 and AWS S3, SHA-256 image check | Planned |

## Repository layout

```
.
├── my_bootloader/   STM32CubeIDE project: the bootloader, runs first after reset
├── my_app/          STM32CubeIDE project: the application the bootloader starts and updates
└── docs/            Design notes and progress log
```

`tools/` (the PC-side upload script) is added in Part 3.

## Memory map

To be filled in during Part 2.

## Build and flash

1. Open STM32CubeIDE and import `my_bootloader` and `my_app` (File > Import > Existing Projects into Workspace).
2. Build both projects.
3. Flash the bootloader first, then the application.

Details are added as each part is finished.

## Documentation

- [docs/PROGRESS.md](docs/PROGRESS.md): dated log of what was built and learned.
