Odrive can be controlled over USB serial by changing the driver as below:
https://docs.odriverobotics.com/ascii-protocol.html

States of the odrive:
https://docs.odriverobotics.com/commands

By default the Odrive is idle and does not execute movement related commands. We need to set it to the state AXIS_STATE_CLOSED_LOOP_CONTROL first.

This however requires the motor and the encoder to be calibrated. The motor must be calibrated first and this can be done in the AXIS_STATE_MOTOR_CALIBRATION state. After the calibration it is a good idea to save the calibration data to the odrive's non-volatile memory so that it doesn't need to be done on each startup (can just load calibration data as we have an index signal).

https://docs.odriverobotics.com/commands#saving-the-configuration
(I think calling functions should work through the ascii interface.)

Encoder calibration is detailed here:
https://docs.odriverobotics.com/encoders

Encoder datasheet (shows X is index signal):
https://www.cui.com/product/resource/amt10.pdf

If Odrive registers but does not work with Odrive tools - reflash firmware 'odrivetools dfu' after setting RUN/DFU switch on board to DFU.

