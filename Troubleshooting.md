# Help! ___ Doesn't Work!

You've come to the right place! Here are some useful troubleshooting tips for the problems the team has ran into so far.

## ODrive troubles

* ### If the ODrive isn't working or acting very strange:

    After every command type `dump_errors(odrv0)` in odrivetool to see if anything is wrong. If any of the categories display red text, you've got a problem! You can either search for the specific error in the [ODrive V3.6 error codes](https://docs.odriverobotics.com/v/0.5.6/fibre_types/com_odriverobotics_ODrive.html#ODrive.Controller.Error) continue reading this troubleshooting guide, which goes over the most common errors the team had.

* ### If you are getting DC_BUS_OVER_REGEN_CURRENT:

    Set `odrv0.config.dc_max_negative_current` and `odrv0.config.max_regen_current` to the max current the battery could realistically absorb.
dc_max_negative_current should be a negative value, and max_regen_current is a positive value.

* ### If you are getting usb connectivity issues (odrive isnt showing up on tool, giving error codes) on Windows only:

1. Install zadig utility 
2. Open and click "view all devices"
3. Click odrive 3.6 native interface (interface 2)
4. Change driver to libusb-win32

* ### If ODrive wont show up on usb and/or it isn't fixed with Zadig drivers:
1. There should be a small white switch near the corner of the board with the labels RUN and DFR. Switch the board to from RUN to DFR mode. 
2. Select stm32 bootloader in zadig (Windows Only)
3. Change driver to libusb-win32 (Windows Only)
4. Reflash firmware with this [guide](https://docs.odriverobotics.com/v/latest/guides/legacy-dfu.html#legacy-dfu) for legacy ODrive V3.6
5. Switch back and install proper drivers again

* ### Upon receiving power & starting up, if a motor is spinning too far while trying to find the encoder pulse or calibrating:
   Check the encoder cable and see if its faulty! One wire might not be making a good connection, or broke somewhere along the cable.