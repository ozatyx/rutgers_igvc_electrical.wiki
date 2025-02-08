# Interfacing With a Board

Each board (E-Stop PCB, ODrive, etc) has a different way of uploading code successfully. Make sure to follow these steps in order to flash a board pain-free. Make sure that your code can compile before flashing.

## E-Stop PCB (Rev 1)

1. Hold **BOOT** button  

2. While holding **BOOT**, plug in USBC cable  
**Make sure to hold BOOT before plugging it in**. This lets the board know that it should be in flashing mode.  

3. Click flash on your IDE of choice

4. Repeatedly press **EN** button until it shows that it connected and is flashing code on the IDE.

5. Power cycle the PCB by unplugging the cable and plugging it in, or by turning the bot on and off again.
  

After rebooting, the board should now be running the newly flashed code. If not, refer to the troubleshooting page.

## E-Stop Remote (Protoboard/Perfboard)

1. Hold BOOT while flashing


## ODrive (v3.6)

1. Connect micro USB cable securely  
Some cables are too wide to fit through the ODrive casing. Make sure to find a micro USB cable that can fit securely.

2. Ensure that the board has power, LED is on  
The board will only turn on if given power to the DC +/- terminal. **It will not turn on with micro USB alone**.

4. Check odrivetool to see if board connects properly, otherwise visit [troubleshooting](https://github.com/ozatyx/rutgers_igvc_electrical/wiki/Troubleshooting)
3. Close odrivetool and run code



