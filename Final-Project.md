# Puzzlebox

## General idea
The idea for a puzzlebox came a one of two ideas at the start and I designed a conceptual sketch at first as a general idea, which contained a mechanical puzzle to retrieve a key for a key switch and then a second LED puzzle. The solution should be entered by a keypad and the right answer would release a prize box by turning a hook attached to a servo motor.
![1st iteration of the puzzlebox](Final_1st_try.png)

## Iterations
During the project of the eighth topic I decided to work things out on a breadboard and set things for specifics. Given that the ATTiny1614 only has 10 usable pins I quickly had to scrape the initial ideas of multiple LEDs and a keypad. Using an LED ring instead of separate LEDS freed up lots of pins, as did using a display with an I2C port instead of connecting it directly. The changes appeared gradually to the point the PCB was finalized.

From there I designed a 30x20x10 cm large box and placed parts so they won't interfere with each other and moving parts weren't close to cables. After a first test build some small changes, like increased tolerances, were added so that the box could be made.
![Build version](Final_last_iteration.png)

## BOM
- PCB from week 8
- 5mm MDF parts
- 3D printed parts
- 1x Key switch
- 1x Batteryholder for 9V block
- 1x 16x2 LCD with I2C connector
- 4x push buttons (1 each of green, yellow, red, blue)
- 1x Adafruit Neopixel ring with 12 LEDs
- 1x Servo motor
- 18x M3x40mm screws with flat head
- 30x M3 nuts

## Code
Code: See Arduino files

Used board:
- MegaTinyCore by Spence Konde

Used libraries:
- Servo by Michael Mergolis v1.2.1
- Adafruit NeoPixel by Adafruit v1.12.0
- LiquidCrystal I2c by Frank de Brabander v1.1.2