# Handshake

To take full control over the relay board activation, your can set it to handshake mode. This requires one GPIO to send a specific pulse train to the attached relay boards.

image of pulse train with timing

Doing this you can make sure that the relay board is only active when you want it to be.

Example python code is available in this repository