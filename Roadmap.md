# Roadmap

## Basic Building Blocks
After completing the tasks in this section we should have a good understanding of the various components we plan to use for our project: 
- [x] Construct car chassis with motor wiring accessible
- [x] Mount micro-controller unit (MCU)
- [x] Setup for Programming the MCU
  - [x] Install MCU development environment ([Arduino IDE](https://www.arduino.cc/en/software))
  - [x] Compile and upload a basic project to verify everything is working correctly ([Blink Example](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink))
- [x] Learn how to use serial monitor to receive and print data from MCU ([Serial Monitor](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-monitor))
- [x] Infrared Receiver
  - [x] Connect IR receiver to a free digital I/O pin on MCU
  - [x] Install IR library ([IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote)) ([API](https://arduino-irremote.github.io/Arduino-IRremote/classIRrecv.html))
  - [x] Figure out how to receive signals from the IR remote and print the data to serial monitor for display
  - [x] Write a program that blinks the onboard LED a different number of times depending on which button is pressed on the remote
  - [x] Figure out how to handle repeats of the same signal. E.g., holding the button down on the remote
  - [x] Demonstrate proper treatment of repeats with a program that counts up from zero as long as the button is pressed and prints the counter value to serial monitor
- [x] Motor Control
  - [x] Install motor control shield or otherwise connect motor controller to MCU
  - [x] Connect motor wires to motor controller
  - [x] Connect motor batteries
  - [x] Install motor control library ([AFMotor](https://github.com/adafruit/Adafruit-Motor-Shield-library))
  - [x] Write a simple program to control each of the motors forward and backward and vary the speed of the motors from slow to fast ([Example Code](https://github.com/adafruit/Adafruit-Motor-Shield-library/blob/master/examples/MotorTest/MotorTest.ino))
- [ ] Reflectance Sensor Array
  - [x] Fabricate mount for sensor array and mount to front of robot car
  - [x] Connect sensor array to power and to 8-channel MUX ([Sparkfun 74HC4051 8-channel multiplexer](https://www.sparkfun.com/sparkfun-multiplexer-breakout-8-channel-74hc4051.html))
  - [ ] Write code to read reflectance values by setting the address the on multiplexe
  - [ ] Install library to interface with sensor ([Guide](https://www.pololu.com/docs/0J19/all)) ([Library](https://github.com/pololu/qtr-sensors-arduino))
  - [ ] Write simple prototype code to demonstrate sensor functionality

