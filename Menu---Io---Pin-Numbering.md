# Menu - Io - Pin Numbering

There are a couple of ways to number the pins of the GPIO header on the RPi, and which you choose is usually a personal preference! The PiOT Relay Board enables the selection between both sets of numbering system:

* GPIO numbering (gP), also known as BCM, refers to the channel numbers of the GPIO pins.
* Pin numbering (Pn), refers to the physical layout of the RPi GPIO pins.

See http://pi4j.com/pins/model-b-plus.html for more information.

To change how the numbers appear on the PiOT relay board you need to access the IO menu. 

When you are assigning the relay, the numbering system will be displayed first (see [[Basics]]).

![](http://www.modmypi.com/image/data/git/piot/relay/relay-menu-io.jpg)

By changing this menu to GPIO

![](http://www.modmypi.com/image/data/git/piot/relay/relay-menu-io-gp.jpg)

you can assign the GPIO number to the relay directly, without having to work out which header pin it is. 

Alternatively you can set this to pin numbering

![](http://www.modmypi.com/image/data/git/piot/relay/relay-menu-io-pn.jpg)

to assign the relay from the pin number of the header.