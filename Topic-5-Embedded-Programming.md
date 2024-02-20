# Arduino

## Design
The task for this week was designing a circuit with an Arduino, that was able to control three different colored LED with a maximum of two buttons. I came up with the solution, that pressing one of the buttons would light one LED each and pressing them closely after each other would light the third LED.

Next to the obvious parts, there were also some resistors needed for this. 2x $10k\ohm$ ones for the pulldown and 3x $220\ohm$ for the LEDs. The $10k\ohm$ resistors are usual components for pull-down switches to make sure that there is a defined input at the Arduino board when the switch isn't pressed. For the LED resistors, there was some calculation needed. The voltage used from the Arduino is $5V$ and the LED needs about $2V$ with a current of $20 mA$. So the voltage had to be dropped by $5V-2V=3V$. According to Ohm's law $R = \frac{V}{I}$, this calculates to $150\ohm$. The $220\ohm$ resistors were available as it just reduces the brightness of the LED if a slightly bigger resistor is used.

The components were put into place according to the following diagram and the code was written and uploaded to the Arduino. The code first defines the ports of the Arduino. In the setup part the pins were defined as either input (buttons) or output (LEDs). And then there is a constant loop, waiting for one of the buttons to be pressed. If after the next second the other button was pressed as well then the blue LED lights up, otherwise either the yellow or green one lights up depending on which button was pressed.

![Schematics](ArduinoTinkercad.png)

## Video
Finally here is a video of the breadboard and setup in action.
- Reset of the Arduino, turning off all lights.
- Left button pressed, lights up yellow LED.
- Right button pressed, lights up green LED.
- Left button pressed, then right one, lights up blue LED.
- Left button pressed, lights up yellow LED to turn off the blue one.
- Right button pressed, then left button, lights up blue LED.
![Video](ArduinoGIF.gif)

## Material
- Arduino
- 2x 10k$\ohm$ resistors
- 3x 220$\ohm$ resistors
- 1 LED blue
- 1 LED green
- 1 LED yellow
- 2 push buttons
- Breadboard
- Wires

## Code
    const int portButton1 = 10;
    const int portButton2 = 11;
    const int portLEDGruen = 2;
    const int portLEDBlau = 3;
    const int portLEDGelb = 4;

    void setup() {
        pinMode(portButton1, INPUT);
        pinMode(portButton2, INPUT);
        pinMode(portLEDGruen, OUTPUT);
        pinMode(portLEDBlau, OUTPUT);
        pinMode(portLEDGelb, OUTPUT);
    }

    void loop() {
        if (digitalRead(portButton1)){
            delay(1000);
            if (digitalRead(portButton2)){
                LED(portLEDBlau);
            } else {
                LED(portLEDGelb);
            }
        }

        if (digitalRead(portButton2)){
            delay(1000);
            if (digitalRead(portButton1)){
                LED(portLEDBlau);
            } else {
                LED(portLEDGruen);
            }
        }

        void LED(int port){
            digitalWrite(portLEDGruen, LOW);
            digitalWrite(portLEDBlau, LOW);
            digitalWrite(portLEDGelb, LOW);
            digitalWrite(port, HIGH);
            delay(2000);
        }
    }
