# Mission
- Practice utilizing the feature set of FreeRTOS on a friendly platform (Arduino).
- Learn the `platformio` build system and implement a basic software framework which can be ported to a variety of boards.
- Use this basic framework to quickly develop firmware for a variety of applications.
## Things to be aware of:
-  FreeRTOS on Arduino uses the WDT (watchdog timer) for the `SYSTICK`. This runs from a 128KHz on-chip oscillator, and default configures the fastest prescaler value (2^11 -> 2048). **This means we only have real-time resolution of 15ms!!!.** (62hz)

From a forum: _"the Arduino environment captureing all the timers
until after code startup. Makeing them unavailable to FreeRTOS when it
starts."_ Based on the spelling I am unsure how accurate this statement may be, it is worth investigating a way to reconfigure the source for the WDT OR use a higher resolution timer (i.e CPU clock) for the `SYSTICK`.
<hr />

## Features of the Arduino UNO:
Features | <br/>
------------ | -------------
Microcontroller | ATmega328
Operating Voltage | 5V
Input Voltage (recommended) | 7-12V
Input Voltage (limits)| 6-20V
Digital I/O Pins| 14 (of which 6 provide PWM output)
Analog Input Pins| 6
DC Current per I/O Pin | 40 mA
DC Current for 3.3V Pin | 50 mA
Flash Memory | 32 KB of which 0.5 KB used by bootloader
SRAM | 2 KB (ATmega328)
EEPROM | 1 KB (ATmega328)
Clock Speed | 16 MHz