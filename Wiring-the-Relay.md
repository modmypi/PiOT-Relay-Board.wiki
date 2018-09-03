# Wiring the Relay

Once you've [assigned your relay pins](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select) and are [happy with your code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python), it's time to wire your circuit into the relay! This mean it's time for another warning. . . 

**WARNING: This example utilises mains voltage to switch a lamp. We wholly recommend that you fully configure your relays and assigned GPIO's before plugging in the circuits that the relays will be switching. High current and high voltage sources, such as mains electricity can and does kill. If undertaking a project of this scope, please take all the necessary precautions required to protect yourself.**

**Please make sure that you read and understand how your relay board works, the voltage and current it is rated for, and the risks involved in your project before attempting to put it together.**

**If you choose to follow the instructions in this Wiki, you do so at your own risk. Please check your connections and test them before turning the power on. We accept no responsibility for your project, or the injury that it causes. You take full responsibility for your actions, and undertake any projects at your own risk.**

**Please be careful.**

Now. . .

[Relays are just electronic switches](https://github.com/modmypi/PiOT-Relay-Board/wiki/An-Introduction-to-Relays), similar to any other switch you use every day, like those in a light switch, or a plug socket. The difference is that relays are controlled electronically, as opposed to physically pressing or switching a button.

Each relay has three connection points. The relay is designed to connect, and switch a circuit between these connection points. Most circuits will use two of these points only: either NO & COM or NC & COM. In most applications, you will only have two wires into each relay (unless you're switching between two common circuits).

Each relay is electrically disconnected from the next, so you can wire in multiple discreet circuits into to a single PiOT relay board.

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-board-terminal-block2.jpg)

**NO - Normally Open**  
In a normally open circuit, there is no contact between NO & COM. Therefore the circuit you are switching will be "Open", and the connected circuit will be turned off. When you trigger, the relay will connect the NO and COM points, closing the circuit and turning it on.

**NC - Normally Closed**  
In a normally closed circuit, there is constant contact between NC & COM. Therefore the circuit you are switching is "Closed", and the connected circuit will be constantly turned on. when you trigger, the relay disconnects the NC and COM points, opening the circuit and turning it off.

**COM - Common Point**
The common point is your Ground, or common point - the switching point of your circuit.

## The Lamp Example

Again - this example uses mains voltage. Because of this, we need to take a number of precautions:

1. The PiOT relay board will be encased at all times.
2. All configuration will be completed prior to connecting the circuit.

So, this is a typical desktop lamp! It's connected to the power supply via the mains, and it's on/off switching is achieved using the rocker switch. We're going to remove that switch and replace it with a Raspberry Pi and PiOT Relay Board, turning our regular desktop lamp into a super-cyborg ultimate lamp!

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/relay-lamp-1.JPG)

Ensuring that the lamp isn't plugged in, I've trimmed out the rocker switch and spliced the wires. It's a simple circuit, two wires (positive - brown, and negative - blue).

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/relay-lamp-3.JPG)

We want our circuit to be "Normally Open", e.g. we want the lamp to be turned off, until we switch it on with our Raspberry Pi. We therefore need to create a break in our circuit, and we'll use or relay to connect the two broken points. I've therefore reconnected the negative line, re-soldered and wrapped it. We'll switch across the break in the positive line.

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-5.JPG)

Tidying up ready to insert into the Relay Board

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-6.JPG)

Wiring into the relay is simple, we need to connect the circuit across the NO & COM pins. **However, before we wire in our circuit, we need to configure the relay.**

I'm going to set the board to [handshake mode](https://github.com/modmypi/PiOT-Relay-Board/wiki/Menu---St---Start-Up-Mode#handshake-h5) to ensure our light doesn't accidentally switch when the Pi boots.

I'm then going to [assign a relay to a GPIO pin](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#assign-gpio-to-relay-pin-select). As I'm only using one relay, I'm going to turn the remaining four relays off by setting them to NC. Use the on board tactile buttons to cycle through until NC is displayed. Next, I'm going to assign my Relay 1 to GPIO pin 3, by cycling that relays button through to "3".

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-2.JPG)

Before wiring, we need to test that the relay is firing correctly. Using the [example code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python), we first need to use the "Connect/Disconnect" button to send the handshake signal and connect the PiOT Relay Board to the Pi. Next, try toggling your Relay with your chosen GPIO pin, in this case I've selected GPIO03:

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-8.jpg)

You can check that the relay has toggled by the [relay switch signal](https://github.com/modmypi/PiOT-Relay-Board/wiki/Basics#relay-switching) on the display.

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-3.JPG)

As I'm happy that the PiOT Relay Board is functioning correctly, I'm going to **turn everything off** and wire in my circuit to the relay. We want the circuit to be open (lamp off), so I've connected the break across the NO and COM pins.

![](https://www.modmypi.com/image/catalog/rpi-products/breakout-boards/modmypi/relay/piot-relay-wiring-7.JPG)

Now the lid can go onto the PiOT Relay board case to ensure that there are no "bare" live wires, and we can turn our Raspberry Pi on. Once it's switched on, we can load up our [example code](https://github.com/modmypi/PiOT-Relay-Board/wiki/Example-Python).

Next, switch the power on to the lamp! If you haven't got our warnings yet, here's another - this is a live mains voltage - be careful. Ensure that any live wires are fully enclosed/covered/sleeved and secured to ensure they can't be pulled out.

As the relay is currently in handshake mode the lamp will remain off. You then use the connect/disconnect button to send the handshake signal to the PiOT Relay board, turning it on.

Finally, you can now switch the lamp by toggling GPIO003 - this is demonstrated in the video below:

<a href="http://www.youtube.com/watch?v=ArB1vpQuW00
" target="_blank"><img src="http://img.youtube.com/vi/ArB1vpQuW00/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>

When you're finished, remember to switch off the mains voltage before making any changes, or moving the set up to deployment.