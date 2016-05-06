
Included in this repository is a complete example application to drive the relay board, including handshake enable / disable and driving on / off all the relays. This code may be freely adapted for your own application.

[[images/piot1.jpg]]    [[images/piot2.jpg]]

### Dependencies

The application example relies on the Tkinter library, instructions for installation can be found at
[[Tkinter library installation|http://davidbriddock.blogspot.co.uk/2013/04/learn-python-installing-tkinter.html]]

### Use

Simply clone the repository.

```bash
git clone https://github.com/modmypi/PiOT-Relay-Board.git
```

Then run the script from the command line.

```bash
./piot5.py
```

The Connect / Disconnect button sends the handshake signal on pin 3 (GPIO 2) to the attached relay board. This only has an effect if the PiOT relay board is set to handshake start up mode (see [[Start Up Mode]] for more information).

To toggle the output, press the button representing the header pin, or use the toggle all to turn them all on or off. The relay must be assigned to this pin or GPIO number for the relay to trigger (see [[Pin Numbering]] for how to assign relays to pin numbers).