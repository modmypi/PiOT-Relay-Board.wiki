There are a number of ways to interface your Raspberry Pi with the PiOT Relay board. The one you select depends on your personal preference and set-up! Each relay board is supplied with the following mounting hardware:

* [Extra Tall 40 Pin GPIO Header](http://www.modmypi.com/raspberry-pi/gpio-and-breadboarding/40-pin-gpio-connectors/40-pin-gpio-connector-header-extender-extra-tall/)
* 4 x M2.5 x 18mm Male to Female Stand-off's
* 4 x M2.5 Bolts
* 4 x M2.5 Nuts

**Always ensure that your Raspberry Pi is turned off before adding or removing breakout boards**

## RPi 2 / 3

There are two ways to connect your B+/2/3 to the relay, either by using an IDC ribbon cable (not included), or by mounting the board on top of the Pi. Use the later if you wish to stack multiple relay boards.

### Stacking on Top

Using an extended 40 pin header, connect the relay board to the Pi. Make sure pin 1 of the relay matches up with pin 1 of the RPi.

![](http://www.modmypi.com/image/data/git/piot/relay/pi3-top-mount.jpg)

Connecting the relay in this manner allows multiple relays to be stacked on top of each other.

## RPi Zero

Solder the pin header to the underside of the of the board

![](http://www.modmypi.com/image/data/git/piot/relay/zero-header.jpg)

then plug the RPi Zero directly into the board (no need for mounting kit, its nice and secure just from the header)

![](http://www.modmypi.com/image/data/git/piot/relay/zero-relay.jpg)

### IDC Connection

Using the included IDC cable, connect the relay board to the RPi 2 / 3. Making sure pin 1 of the relay board matches up with pin 1 of the RPi.

![](http://www.modmypi.com/image/data/git/piot/relay/pi3-idc-mount.jpg)

![](http://www.modmypi.com/image/data/git/piot/relay/pi3-idc-pin1.jpg)

## PiOT Node

Coming soon....