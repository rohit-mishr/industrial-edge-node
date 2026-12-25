# Implementation status

## Phase 1 working snapshot

| Area | Status |
|---|---|
| Build | Separate bootloader and app targets with independent linker scripts and a combined CMake build |
| Memory | Application relocated to sector 5 in `6717a6b` |
| Bootloader | Button selection, LED indication, polling USART2, sector erase, word programming and application handoff implemented |
| Host | Python uploader with synchronization, padding, pacing and retries |
| Validation | Intermittent missing acknowledgements reported. Reliable recovery, bounds enforcement and image verification remain open |
| Application | Startup and placeholder main in the phase 1 target. LED test exists separately on `test/test_application` |
| Monitoring | Sensor acquisition, processing, telemetry and supervision remain proposed |

This status includes local firmware through `d0d277d`. The decision to extend the loader or move into application work remains open.

See the [architecture](architecture.md) for the system boundaries and the [engineering book](https://github.com/rohit-mishr/engineering_book/tree/main/05-Projects/Industrial-Edge-Node) for experiments and debugging history.
