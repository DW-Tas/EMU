# EMU CAN/Power Outlet (CNLinko LP12)

This usermod adds a cable outlet for CAN H/L and power (V+/GND) to the EMU. It holds a 4-pin CNLinko LP12 panel-mount connector, which screws directly into the printed part.

This lets you route the CAN bus signal and supply voltage out of the EMU through a single detachable connector, for example to feed your toolhead board. The cable can be unplugged at any time for maintenance or for moving the EMU.

**Required hardware**
- 1x CNLinko LP12 connector set, 4-pin ([Amazon.de](https://www.amazon.de/dp/B0B2WMC8LX))
- 4-core cable (CAN H, CAN L, V+, GND)

**Notes**
- Always power off the printer before plugging or unplugging the connector.
- Check the pinout on both ends before powering up. Swapping power and CAN lines can damage your boards.
- Make sure the connector and wire gauge are rated for the current draw of your toolhead.
