## Things to be aware of
• FreeRTOS on Arduino uses the WDT (watchdog timer) for the `SYSTICK`. This runs from a 128KHz on-chip oscillator, and default configures the fastest prescaler value (2^11 -> 2048). **This means we only have real-time resolution of 15ms!!!.** (62hz)

From a forum: _"the Arduino environment captureing all the timers
until after code startup. Makeing them unavailable to FreeRTOS when it
starts."_ Based on the spelling I am unsure how accurate this statement may be, it is worth investigating a way to reconfigure the source for the WDT OR use a higher resolution timer (i.e CPU clock) for the `SYSTICK`.
<hr />

Features | <br/>
------------ | -------------
Microcontroller | ATmega328
Operating  | 5V
Operating  | 5V
Operating  | 5V
Operating  | 5V
Operating  | 5V
## Features of the Arduino UNO:
* Microcontroller: ATmega328<br/>
* Operating Voltage: 5V<br/>
* Input Voltage (recommended): 7-12V<br/>
* Input Voltage (limits): 6-20V<br/>
* Digital I/O Pins: 14 (of which 6 provide PWM output)<br/>
* Analog Input Pins: 6<br/>
* DC Current per I/O Pin: 40 mA<br/>
* DC Current for 3.3V Pin: 50 mA<br/>
* Flash Memory: 32 KB of which 0.5 KB used by bootloader<br/>
* SRAM: 2 KB (ATmega328)<br/>
* EEPROM: 1 KB (ATmega328)<br/>
* Clock Speed: 16 MHz<br/>
