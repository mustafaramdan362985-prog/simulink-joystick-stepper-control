# Joystick to stepper motor control in MATLAB/Simulink

Simulink models I built for joystick-based 3-axis motion control of three NEMA 17 stepper motors on an Arduino Mega 2560 with a RAMPS 1.6 shield and DRV8825 drivers. This was the control side of my graduation project, *Improvement of a Robotic Arm with Adaptive Gripper for Dynamic Environment Manipulation* (rated Excellent).

The models read an analog joystick, condition the signal in Simulink and drive the step/direction inputs of the stepper drivers from the Arduino's digital outputs. No code is generated here by hand: the models use the Arduino Analog Input and Digital Output blocks from the Simulink Support Package for Arduino Hardware.

## How each axis is controlled

1. **Analog input.** The Arduino ADC reads the joystick between 0 and 1023, with 512 at the physical rest position.
2. **Centring.** A Subtract block takes 512 off the raw reading, so rest becomes 0, forward is positive and backward is negative.
3. **Dead zone.** A Dead Zone block forces small values around zero to 0, so electrical noise and mechanical play in the joystick do not make the motor jitter while it is at rest.
4. **Direction.** The sign of the conditioned value goes through a Switch block to the driver's direction pin.
5. **Step pulses.** The absolute value of the conditioned signal is compared with 0, and while the joystick is off centre that Switch lets a Pulse Generator through to the step pin; at rest the pin gets a constant 0. The Pulse Generator runs at amplitude 5, period 10, pulse width 5 and sample time 0.0001 s.

The Mega model adds a third digital output per axis, an enable line driven through a NOT block.

## Files

| File | What it is |
| --- | --- |
| `models/mustafa.slx` | Single axis. Joystick on A0, step and direction on pins 2 and 5, with a further digital output on pin 8. |
| `models/mustafa_uno.slx` | Three axes on an Arduino Uno. Joysticks on A0, A1, A2; step and direction on 5/2, 6/3 and 7/4. |
| `models/mustafa_mega.slx` | Three axes on the Arduino Mega 2560 used in the robot. Joysticks on A3, A4, A5; driver outputs on 55/54, 61/60 and 36/34, with enable lines on 38, 56 and 30. |
| `images/1.png` | Block diagram of the single-axis model. |
| `images/3.png` | Block diagram of the three-axis Uno model. |
| `images/2.png` | Block diagram of the three-axis Mega model. |
| `docs/Control-System-Design-and-Implementation.pdf` | The project presentation: hardware, architecture and the signal conditioning stages. |

## Settings that differ between the models

| Model | Dead zone | Axes |
| --- | --- | --- |
| `mustafa.slx` | -60 to 60 | 1 |
| `mustafa_uno.slx` | -200 to 200 | 3 |
| `mustafa_mega.slx` | -60 to 60 | 3 |

## Hardware

- Arduino Mega 2560 (ATmega2560, 54 I/O pins) with a RAMPS 1.6 shield
- Three DRV8825 stepper drivers
- Three NEMA 17 stepper motors
- Analog joystick

## Opening the models

MATLAB with Simulink and the Simulink Support Package for Arduino Hardware. Open a `.slx` file and the block diagram appears as in the screenshots.
