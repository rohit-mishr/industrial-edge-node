# Boot sequence

1. Reset loads MSP and the reset vector from sector 0. Startup initializes RAM and enters the loader.
2. Initialize USART2 (PA2/PA3), the active-low PC13 button and the PA5 indicator.
3. Release before 500,000 polling iterations to branch directly. Hold through the loop to enter update mode. The count is clock and build dependent.
4. In update mode, light the LED, initialize the write pointer to 0x08020000, unlock flash, select x32 programming, flush caches and mask configurable interrupts.
5. Process host commands. S synchronizes, E erases sector 5, D receives four little-endian bytes and Z ends the session. A acknowledges a command. An incomplete word returns N without advancing the pointer. An unknown command also returns N.
6. After acknowledging Z, lock flash, switch off the LED, flush caches and enter the common handoff.

## Application handoff

Read MSP from 0x08020000 and the reset vector from 0x08020004. Point VTOR at 0x08020000, load MSP and branch to the application's reset handler. Application startup copies initialized data to RAM, clears BSS and calls main.

A software branch preserves peripheral and interrupt state. The update path masks interrupts and the current handoff does not restore them. The baseline application supplies only the initial stack and reset vectors. Interrupt-driven startup must account for both conditions.

CRC, signature validation, vector checks, peripheral teardown and scheduler startup were part of earlier design discussions. They are absent from this sequence. Acknowledging Z does not verify the image or confirm application execution.
