# Startup Procedure (2024-2025 Going Merry)
## Before turning the bot on, check if:
1. The wiring is accurate
2. No stray wire/metal shavings creating shorts
3. The bot has space to calibrate (about 1 foot all around)
4. The battery is adequately charged
5. The mechanical E-Stop was engaged (if not, engage it before powering it down)

## After doing these checks, you can now safely activate the bot: 
1. Flip the switch on the rear left side
2. Turn on the buck booster closest to the 24V bus bar (Press the button labeled ON/OFF)
3. Disengage the mechanical E-Stop

When done properly, the relay should make an audible click and the ODrive's onboard green LED should be lit, indicating that it has power. The bot will also do one of the behaviors below.

## Successful startup behaviors:
### The bot turns very slightly, no beep:

This means that the ODrive was pre-calibrated. The slight turn means that the motor encoder is spinning to find its index pulse.


### One motor beeps and slowly rotates back and forth, followed by the second motor:

This means that the ODrive is running its calibration process. Usually, this behavior must be activated manually using odrivetool. Otherwise, some scripts like manual_control.py can trigger it on startup or after reconnecting to the ODrive.


### Bot does nothing, ODrive and everything else is powered on:

This is the default behavior if the ODrive was not pre-calibrated. Make sure to calibrate it before sending movement commands, or check for errors if this is not your intended startup behavior. 

## Problematic startup behavior:

Refer to the troubleshooting page.