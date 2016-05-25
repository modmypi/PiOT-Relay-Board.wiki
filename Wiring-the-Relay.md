# Wiring the Relay

Once you've [assigned your relay pins](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select) and are [happy with your code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python), it's time to wire your circuit into the relay! This mean it's time for another warning. . . 

**WARNING: This example utilises mains voltage to switch a lamp. We wholly recommend that you fully configure your relays and assigned GPIO's before plugging in the circuits that the relays will be switching. High current and high voltage sources, such as mains electricity can and does kill. If undertaking a project of this scope, please take all the necessary precautions required to protect yourself - you have been warned.**

[Relays are just electronic switches](https://github.com/modmypi/PiOT-Relay-Board/wiki/An-Introduction-to-Relays), similar to any other switch you use every day, like those in a light switch, or a plug socket. The difference is that relays are controlled electronically, as opposed to physically pressing a button.

Each relay has three connection points:

**NO - Normally Open**  
In a normally open

**NC - Normally Closed**  
**COM - Common Point**

![](https://www.modmypi.com/image/data/rpi-products/breakout-boards/modmypi/relay/piot-board-terminal-block.jpg)

COM - Common connection--> it is the center terminal, It is hot as power to the load is connected at this terminal.

NO Normally open ---> It acts like a switch,since it is open - there will be no contact between COM and NO, When we trigger the relay module, it connects to COM by the electromagnet inside the relay and supply to the load is provided,which powers up the light.Thus the circuit is closed until we trigger the state to low in relay.

NC Normally closed---->It is always in contact with COM, even when relay is not powered.when we trigger the relay it opens the circuit, so the connection is lost. it behaves just opposite to NO.
You should only ever connected between

Each relay is electrically disconnected from the next.