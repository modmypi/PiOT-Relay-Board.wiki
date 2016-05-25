# Wiring the Relay

Once you've [assigned your relay pins](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select) and are [happy with your code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python), it's time to wire your circuit into the relay! This mean it's time for another warning. . . 

**WARNING: This example utilises mains voltage to switch a lamp. We wholly recommend that you fully configure your relays and assigned GPIO's before plugging in the circuits that the relays will be switching. High current and high voltage sources, such as mains electricity can and does kill. If undertaking a project of this scope, please take all the necessary precautions required to protect yourself - you have been warned.

Please make sure that you read and understand how your relay board works, the voltage and current it is rated for, and the risks involved in your project before attempting to put it together. Seek professional and qualified assistance before undertaking any high power projects.

If you choose to follow the instructions in this tutorial, you do so at your own risk. Please check your connections and test them before turning the power on. We accept no responsibility for your project, or the risk/damage/fire/shock/injury/death/loss that it causes. You take full responsibility for your actions/project/creation, and do so at your own risk.**

[Relays are just electronic switches](https://github.com/modmypi/PiOT-Relay-Board/wiki/An-Introduction-to-Relays), similar to any other switch you use every day, like those in a light switch, or a plug socket. The difference is that relays are controlled electronically, as opposed to physically pressing a button.

Each relay has three connection points. The relay is designed to connect, and switch a circuit between two of these points only, either NO & COM or NC & COM. In most applications, you will only have two wires into each relay (unless you're switching between two common circuits).

**NO - Normally Open**  
In a normally open circuit, there is no contact between NO & COM. Therefore the circuit you are switching is "Open", and the connected circuit will be turned off. When you trigger, the relay will connect the NO and COM points, closing the circuit and turning it on.

**NC - Normally Closed**  
In a normally closed circuit, there is constant contact between NC & COM. Therefore the circuit you are switching is "Closed", and the connected circuit will be constantly turned on. when you trigger, the relay disconnects the NC and COM points, opening the circuit and turning it off.

**COM - Common Point**



![](https://www.modmypi.com/image/data/rpi-products/breakout-boards/modmypi/relay/piot-board-terminal-block.jpg)

You should only ever connected between

Each relay is electrically disconnected from the next.