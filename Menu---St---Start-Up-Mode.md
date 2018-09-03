# Menu - St - Start Up Mode

The PiOT Relay Board has multiple start up modes which allow you to change the behaviour of the PiOT relay board when power is first applied. These start-up modes are designed to combat "chatter" on the GPIO which can lead to unexpected behavior at boot.

![](http://www.modmypi.com/image/catalog/git/piot/relay/relay-menu-st.jpg)

### None (nA)

To select no start up action, choose nA from the menu

![](http://www.modmypi.com/image/catalog/git/piot/relay/relay-menu-st-na.jpg)

In this state the board is active from the moment power is applied.

**WARNING** By default, the Raspberry Pi does not set the GPIO pins at boot, which can cause random relay changes when booting. This may cause undesirable behaviour with your connected hardware and should only be used if you are sure of consequences.

### Delayed Start (dL)

To select delayed start, choose dl from the menu.

![](http://www.modmypi.com/image/catalog/git/piot/relay/relay-menu-st-dl.jpg)

This deactivates all relays (and ignores the GPIO pin states from RPi) for a set time period. The default time is 30 seconds, which is usually long enough for the RPi to boot and for the user's program to take control of the GPIO and set them to the appropriate states. This works well, if your RPi will always be power cycled on boot / reboot. The start up time can be changed:

[[Menu - dL - Start Up Delay|Menu - dL - Start Up Delay]] 

**WARNING** The PiOT relay will not know if the RPi has been soft rebooted. If this occurs the same warnings of above apply. If using the delayed start mode, ensure that your Pi is always power cycled. This ensure that the relays are disable during boot.

### Handshake (H5)

To select handshake mode, select H5 from the menu

![](http://www.modmypi.com/image/catalog/git/piot/relay/relay-menu-st-hs.jpg)

Handshake mode allows ultimate control over the activation of the relays. This requires one GPIO to send a specific pulse train to the attached relay boards. If you have multiple boards please note that only one GPIO turns on/off all attached PiOT relays boards, as the signal is shared between them. 

To use handshake mode we use a boot program to send a signal that notifies the PiOT Relay Board that it can now accept the GPIO pin setting for the relays. On shutdown this program can signal to the boards to turn off all the relays and ignore the GPIO.

The signal is four 50mS pulses sent on Pin 3 (GPIO 2) of the RPi. When in this mode, pin 3 (GPIO 2) is reserved for this purpose and can not be assigned to a relay. It is recommended that the board is power cycled after selecting this mode.

[[images/pulse_train.png]]

By doing this you can make sure that the relay board is only active when you want it to be.

Examples of how to do this in code can be found in the Python code in this repository. 

For more information on see [[Example Python]]