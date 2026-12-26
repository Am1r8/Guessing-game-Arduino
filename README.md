# Guessing game

A memory game on an Arduino. Lights flash in a random order, and you press the buttons in the same order. Every round adds one more flash, up to ten. Built in April 2022 for my computer engineering class.

https://user-images.githubusercontent.com/68626539/164283953-72427a13-adae-4866-b06f-1e64bb04b1a6.mp4

![The game on a breadboard](https://user-images.githubusercontent.com/68626539/164281958-d4ccff36-ec44-4d21-b610-57e724c2b987.jpg)

The game logic is based on Sezme, a memory game by Mario Gianota from 2019. This version adds the LCD screen with a countdown and messages, and a sound for a right answer.

## Parts

- Arduino Uno and a USB cable
- 16x2 LCD screen and a potentiometer for its contrast
- 4 LEDs: yellow, blue, green and red
- 4 push buttons
- A piezo buzzer
- A resistor for each LED, each button and the LCD's backlight
- Breadboard and jumper wires

## Wiring

These are the pins in the sketch:

| Part | Yellow | Blue | Green | Red |
|---|---|---|---|---|
| LED | 10 | 11 | 12 | 13 |
| Button | 2 | 3 | 4 | 5 |

| LCD pin | Arduino pin |
|---|---|
| RS | 9 |
| E | 8 |
| D4, D5, D6, D7 | 5, 4, 3, 2 |

The buzzer is on pin 0.

![The circuit in Tinkercad](https://user-images.githubusercontent.com/68626539/164281791-8d9d9e83-f593-4647-b5e6-5df228d16968.png)

The buttons share pins 2 to 5 with the screen, as the drawing shows. The drawing also has a vibration motor that isn't on the real board.

## Upload it

1. Download this repo and open `sketch_apr18a.ino` in the [Arduino IDE](https://www.arduino.cc/en/software). If it asks to move the file into a folder of the same name, say yes.
2. Choose your board and port, then click Upload.

If the upload fails, unplug the buzzer from pin 0 and try again. The Arduino uses that pin to receive the program.

The film shows it working in 2022. It wasn't built again in 2026.

Amir Soleimanian
