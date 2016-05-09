The following changes will be essential:
* Use a larger EEPROM - 4096 bytes is sufficient for 1365 results (3 bytes per runner), a 65kByte unit costs a few cents more and stores ~20,000 times
* Design for reduced power consumption
* Monitor the battery voltage input into the DC/DC converter with an ADC - show battery voltage/percent full


### Board Layout Notes / Thoughts
* The boost converter is going to be SMD, I may as well make the whole board SMD
* I'd like to use an 'off the shelf' enclosure to make this easy to reproduce around the world
* Target is a two layer board
* I'll use standard AVR programming header pins - this will minimise difficult with flashing the ATmega
* On-board buttons are OK for everything except for the 'over the line' button
* Use digital IOs rather than the LCD shield analogue value buttons - I can then use interrupts to process the results