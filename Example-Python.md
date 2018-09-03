# Example Python

The [code section of this repository](https://github.com/modmypi/PiOT-Relay-Board) includes a complete GUI based example application which can be used to drive the relay board. This code also includes handshake enable/disable. This code may be freely adapted for your own application.

### Dependencies

The application example relies on the [[Tkinter library installation|http://davidbriddock.blogspot.co.uk/2013/04/learn-python-installing-tkinter.html]], and assumes that you're using the official Raspian image.

Tkinter is a GUI package, so please ensure that you're logged into the Raspberry Pi GUI before running the python script. **The script will not work if you're running the Pi headless via SSH or from terminal.**

To install Tkinter, simply run the following (with an internet connection) from the command line:

`sudo apt-get install python-tk`

### Use

Simply clone the repository.

`git clone https://github.com/modmypi/PiOT-Relay-Board.git`

Then run the script from the command line.

`sudo python PiOT-Relay-Board/piot5.py`

[[images/piot3.png]]

This will bring up a Tkinter GUI interface for switching your Pi's GPIO pins (and their bonded relays).

You can toggle GPIO pins on/off by clicking them individually (red/off, green/on). To test a relay, simply [assign a GPIO pin to a relay](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select) and toggle that GPIO pin. You should be rewarded with a tactile click as the relay switches.

The "Toggle All" button can be used to (you guessed it!) toggle all the GPIO pins on or off!

### Handshake

If you've set your start up mode to [handshake](https://github.com/modmypi/PiOT-Relay-Board/wiki/Menu---St---Start-Up-Mode#handshake-h5), the PiOT Relay board will display two horizontal lines to indicate that the relay board is disabled. The board will stay in this state on boot until the handshake signal is received:

![](http://www.modmypi.com/image/catalog/git/piot/relay/relay-display-not-enabled.jpg)

The "Connect / Disconnect" button sends the handshake signal on pin 3 (GPIO 2) to the attached relay board. This only has an effect if the PiOT relay board is set to handshake start up mode. **If handshake mode is selected, the relay will not initiate until this signal has been received.** You can disconnect any attached relay boards by pressing this button again.

If handshake mode is enabled, Pin 3 will be disabled for use for relay assignment.

The code itself is free to use for your own application!