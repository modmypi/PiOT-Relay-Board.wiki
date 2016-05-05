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