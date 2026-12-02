# Voice Controlled Car

A robot car that follows voice commands sent from a phone over Bluetooth, built on the TI Tiva C TM4C123GH6PM LaunchPad. University lab project for the Microprocessor Systems lab.

## What it does

- The phone sends commands to an HC-05 Bluetooth module, which passes them to the microcontroller over UART4.
- Drives four motors through an L298N dual H-bridge, with speed set by PWM (TIMER2 and TIMER3).
- Stops when an HC-SR04 ultrasonic sensor sees an obstacle closer than 5 cm.
- Optocouplers isolate the microcontroller from the motors.

## Commands

| Command | Action |
|---|---|
| Forward | Forward at 50% duty cycle |
| Backward | Reverse at 50% duty cycle |
| Go Fast | Forward at 75% duty cycle |
| Go Faster | Forward at 100% duty cycle |
| Slow Down | Forward at 25% duty cycle |
| Left | Turns left and moves forward |
| Right | Turns right and moves forward |
| Stop | Stops |

The car does not run continuously. It carries out each command and then stops (after at most 3 seconds when changing direction).

## Power

- HC-05 and HC-SR04: 9 V battery in parallel (any source of at least 5 V works)
- LaunchPad and L298N: two 9 V batteries in series (18 V)
- Optocoupler circuit: its own 9 V battery

## Files

- `Project File/VoiceControlledCar.c`: application source
- `Project File/Main.uvproj`: Keil uVision project
- `Designs/`: circuit diagram

## Build

Open `Project File/Main.uvproj` in Keil uVision, build, and flash the LaunchPad.

## Author

Aziz Haider
