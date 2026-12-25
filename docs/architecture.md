# Industrial Edge Node architecture

The STM32F446RE project separates a resident firmware loader from a replaceable application. The implementation described here follows the phase 1 working snapshot at `d0d277d`. The default branch may contain the design before the corresponding firmware is published.

## Boot and update

```text
Reset -> sector 0 bootloader -> button decision
                                  | released -> application handoff
                                  | held     -> USART2 update loop
Host uploader <---- 115200 baud --------------------+
                                                    |
                                              sector 5 flash
                                                    |
                                              application handoff
                                                    |
                                            app startup -> main
```

The loader runs without a scheduler. Register-level drivers handle the PC13 button, PA5 indicator, USART2 and flash. The host sends a raw binary one word at a time. The application has independent startup code and a separate linker script.

See the [memory map](memory-map.md), [boot sequence](boot-sequence.md) and [implementation status](development-log.md).

## Proposed application

The intended use case is continuous machinery vibration monitoring. The proposed pipeline samples a three-axis SPI accelerometer using timer-driven acquisition and DMA. Window processing computes RMS and peak acceleration. Threshold logic produces warning and critical events. A communication service sends alarms and periodic health reports to a gateway over UART.

Keep acquisition, processing and transport separate. This permits testing with recorded samples and leaves room for a different transport. The loader's serial commands are independent of telemetry framing.

FreeRTOS scheduling, watchdog supervision, persistent node settings, fault diagnostics and offline event storage are design options. No final task model, storage allocation or implementation order has been selected. The baseline application target contains startup and a placeholder main.
