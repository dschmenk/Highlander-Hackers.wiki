The GPIO pins on the Jetson seem a little weak:

- Only a few are truly General Purpose
- Binary only (no PWM out or analog in)
- 3.3V or 1.8V
- Pain to program

Arduino has:

- Full compliment of digital and analog I/Os
- 5V
- Many shield options
- Easy to program

Having a separate motor controller board does have a few implications:

- Need communication channel between Jetson and Arduino
- Jetson does have UARTs, but are 3.3V/1.8V so still need level shifter to Arduino UART
- USB may be the easiest to interface, but Jetson only has two ports available, may need additional USB hub

Any other pro/cons?