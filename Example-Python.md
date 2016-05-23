# Example Python

Included in this repository is a complete example application to drive the relay board, including handshake enable / disable and driving on / off all the relays. This code may be freely adapted for your own application.

[[images/piot3.png]]

### Dependencies

The application example relies on the [[Tkinter library installation|http://davidbriddock.blogspot.co.uk/2013/04/learn-python-installing-tkinter.html]], and assumes that you're using the official Raspian image.

To install Tkinter, simply run the following (with an internet connection) from the command line:

`sudo apt-get install python-tk`


### Use

Simply clone the repository.

`git clone https://github.com/modmypi/PiOT-Relay-Board.git`

Then run the script from the command line.

`sudo python PiOT-Relay-Board/piot5.py`

The Connect / Disconnect button sends the handshake signal on pin 3 (GPIO 2) to the attached relay board. This only has an effect if the PiOT relay board is set to handshake start up mode (see [[Start Up Mode]] for more information).

To toggle the output, press the button representing the header pin, or use the toggle all to turn them all on or off. A relay must be assigned to this pin or GPIO number (see [[Pin Numbering]] for how to assign relays to pin numbers).