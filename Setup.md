## Setup

The board will arrive with the numbering set to GPIO numbering and a start up delay of 30 seconds. This delay is there to prevent any incorrect GPIO states from unwanted activation of relays on boot of the RPi.

You can change these defaults using the menu, as outlined below.

### Accessing the Menu

To access the menu, press and hold the two outer buttons simultaneously

![](http://www.modmypi.com/image/data/git/piot/relay/relay-enter-menu.jpg)

This will enter the menu, which will first display

![](http://www.modmypi.com/image/data/git/piot/relay/relay-menu-1.jpg)


The set up menu has three options, which can be accessed by pressing the right button. To change the menu press either of the middle two buttons.

picture of board with one of the middle buttons being pressed

Using this system to navigate the menu you can access the options for

Pin number [[Pin Numbering]]
Start up mode [[Start up mode]]
Start up delay [[Start up delay]]

#### Pin Numbering

Press the right button once to enter IO menu, this allows you to change how the pin numbers are shown.

picture of board with Io displayed

There are several ways to number the pins of the GPIO header on the RPi. (see http://pi4j.com/pins/model-b-plus.html for more information). By changing this menu to GPIO

picture of board with gP displayed

you can assign the GPIO number to the relay directly, without having to work out which header pin it is. Alternatively you can set this to pin numbering

picture of board with Pn displayed

to assign the relay from the pin number of the header.

#### Start up mode

Press the right button again to access the start up menu

picture of board with St displayed

This allows you to change the behaviour of the PiOT relay board when power is first applied. If you select NA

picture of board with NA displayed

the board is active from the moment power is applied.

**!WARNING!** by default the RPi boards do not set all the pins to GPIO and therefore can cause random relay changes when booting. This may cause undesirable behaviour with your connected hardware and should only be used if you are sure of consequences.

If you select DL

picture of board with dL displayed

This deactivates all relays (and ignores the GPIO pins from RPi) for a set time period. The default time is 30 seconds (this can be changed see further down), which is usually long for the RPi to boot and for the user space programs to take control of the GPIO and set them to the appropriate states. This works well, if your RPi will always be power cycled on boot / reboot. The PiOT relay will not know if the RPi has been soft rebooted and the same warnings of above apply.

If you select HS

picture of board with HS selected

This is the most complicated but also allows ultimate control over the activation of the relays.