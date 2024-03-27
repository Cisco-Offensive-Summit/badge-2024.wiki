# Badge test program checklist

Power on the badge and view the following outputs

## Stage 0: LCD

- Throughout all of the tests the LCD display the section of the test currently running

## Stage 1: Single Color LED

- Observe that the LED below the E-paper display blinks on and off 6 times
- Observe that the LED stays lit throughout the rest of the tests

## Stage 2: NeoPixels

- Observe that the Neopixels located above the E-paper display flash the following sequence:
    - Red
    - Green
    - Blue
    - White
- Observe that the NeoPixels stay lit white after the test

## Stage 3: Buttons

- Observe that NeoPixels are lit white
- Press each button individually and observe that the corresponding NeoPixels lights yellow when pressed

## Stage 4: E-Paper Display

- Observe that the E-paper display changes to an image with the text "Don't touch my garbage" on it

## Stage 5: Test cleared

- Observe that the badge NeoPixels are light solid green
- At this stage if no faults are observed the badge self test has succeeded.