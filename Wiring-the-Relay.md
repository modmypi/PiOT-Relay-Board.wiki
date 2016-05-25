# Wiring the Relay

Once you've [assigned your relay pins](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select) and are [happy with your code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python), it's time to wire your circuit into the relay! This mean it's time for another warning. . . 

**WARNING: This example utilises mains voltage to switch a lamp. We wholly recommend that you fully configure your relays and assigned GPIO's before plugging in the circuits that the relays will be switching. High current and high voltage sources, such as mains electricity can and does kill. If undertaking a project of this scope, please take all the necessary precautions required to protect yourself - you have been warned.**

Each relay has three connection points:

NO - Normally Open  
NC - Normally Closed  
COM - Common Point

![](https://www.modmypi.com/image/data/rpi-products/breakout-boards/modmypi/relay/piot-board-terminal-block.jpg)

You should only ever connected between

Each relay is electrically disconnected from the next.
