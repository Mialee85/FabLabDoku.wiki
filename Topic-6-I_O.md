# Input / Output

## Design

![Schematics](I_O_Tinkercad.png)

## Code

    #include <Servo.h>
    #include <Adafruit_NeoPixel.h>

    #define PIN_RING 2
    #define RING_PIXELS 12

    #define PIN_SERVO 3

    #define PIN_POTI 0
    
    #define PIN_BUTTON 4

    Adafruit_NeoPixel ring(RING_PIXELS, PIN_RING, NEO_GRB + NEO_KHZ800);

    Servo servomotor;

    int count = 4;

    void setup() {
        ring.begin();
        ring.clear();
  
        servomotor.attach(PIN_SERVO);
        servomotor.write(0);
  
        pinMode(PIN_BUTTON, INPUT);
    }

    void loop() {
        int valuePoti = analogRead(PIN_POTI);
        valuePoti = map(valuePoti, 0, 1023, 0, 180);
        servomotor.write(valuePoti);
  
        if (digitalRead(PIN_BUTTON)){
            count++;
        }
  
        if (count == 1){
            for (int i =0; i<RING_PIXELS; i++){
                ring.setPixelColor(i, 255, 0, 0);
            }
            ring.show();
        }
  
        if (count == 2){
            for (int i =0; i<RING_PIXELS; i++){
                ring.setPixelColor(i, 0, 255, 0);
            }
            ring.show();
        }
  
        if (count == 3){
            for (int i =0; i<RING_PIXELS; i++){
                ring.setPixelColor(i, 0, 0, 255);
            }
            ring.show();
        }
  
        if (count == 4){
            ring.clear();
            ring.show();
        }

        if (count == 5){
            count = 1;
        }
        delay(200);
    }