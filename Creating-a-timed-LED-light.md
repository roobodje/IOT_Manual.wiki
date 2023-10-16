## Introduction
Welcome to this manual. In this manual I will teach you step by step how to create a LED light with a timer. For instance, let the LEDs become red every day at 18.00 for exactly 1 minute. 

## Step 1: requirements
* Arduino ESP8266 
* LED-strip
* Breadboard and jumper wires
* Computer with the Arduino IDE installed
![Add a heading-7](https://github.com/roobodje/IOT_Manual/assets/118179204/49fabd9a-6407-43e0-a2a9-745426b45128)


## Step 2: connecting LED-strip
Connect the Neopixel LED strip to the digital pin on the Arduino in the D5 pin. Make sure to connect the power (VCC), ground (GND), and data (DI) wires correctly.
![Add a heading-6](https://github.com/roobodje/IOT_Manual/assets/118179204/56d401d0-723f-436b-97e1-cfdc7127ee18)

## Step 3: install Neopixel libraries
To connect your code with the lights on the LED-strip, we have to install the "Neopixel Library"
* Open the Arduino IDE and go to "Sketch" > "Include Library" > "Manage Libraries."
* Search for "Adafruit Neopixel" and install it.
![Add a heading-8](https://github.com/roobodje/IOT_Manual/assets/118179204/71db900a-2dd1-49f3-9fb7-2dc23f408a86)

## Step 4: install Time libraries
To let the Arduino know when to flash the LED's, we have to install the "Time"
* Open the Arduino IDE and go to "Sketch" > "Include Library" > "Manage Libraries."
* Search for "Time" and install it.
![Add a heading-9](https://github.com/roobodje/IOT_Manual/assets/118179204/be48901f-edc0-4324-a4d4-35fc694e1401)


## Step 5: write the Arduino code
To let the LED know what to do, we have to write the Arduino code. First create a new Arduino file, then paste the code below.

```

#include <Adafruit_NeoPixel.h>
#include <TimeLib.h>

#define PIN            D5  // De pin waaraan de NeoPixel-strip is aangesloten
#define NUM_PIXELS     18  // Het aantal pixels op de strip

Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUM_PIXELS, PIN, NEO_GRB + NEO_KHZ800);

// Tijd voor in- en uitschakelen van de ledstrip
const int ON_HOUR = 18;   // Het uur waarop de strip moet inschakelen (0-23)
const int ON_MINUTE = 0;   // De minuut waarop de strip moet inschakelen (0-59)
const int OFF_MINUTE = 1;  // Het aantal minuten dat de strip aan blijft

void setup() {
  strip.begin();
  strip.show();  // Initialisatie, schakelt alle pixels uit
}

void loop() {
  // Haal de huidige tijd op
  int currentHour = hour();
  int currentMinute = minute();
  
  if (currentHour == ON_HOUR && currentMinute >= ON_MINUTE && currentMinute < (ON_MINUTE + OFF_MINUTE)) {
    // Het is tijd om de ledstrip in te schakelen
    setColor(strip.Color(255, 0, 0)); // Rood
  } else {
    // Het is buiten de inschakelperiode, schakel de ledstrip uit
    setColor(strip.Color(0, 0, 0)); // Uit
  }
}

void setColor(uint32_t color) {
  for(int i=0; i<strip.numPixels(); i++) {
    strip.setPixelColor(i, color);
  }
  strip.show();
}

```
![Add a heading-10](https://github.com/roobodje/IOT_Manual/assets/118179204/280b5f88-6454-4730-b97d-19dd444c9953)

## Step 6: uploading the code
Connect the Arduino to your computer and upload the code.
![Add a heading-11](https://github.com/roobodje/IOT_Manual/assets/118179204/df13e1fb-841d-44ed-9984-8d6c082ce7ee)

## Step 7: testing
Good work! You are done. You can now wait for the time you typed in, and see the LED turn red for 1 minute. Make sure to keep the Arduino connected to a power source.

![IMG_4783](https://github.com/roobodje/IOT_Manual/assets/118179204/a68b17c6-21c8-47e6-8dcf-c79c8d7d7af5)
