We then want to reamp the signal for our GPIO, so we add another opamp before the GPIO.

We now have to balance the signal, because it's between [-Vref ; Vbatt - Vref] which is asymmetrical. So we add the right capacitor in series with the input signal. It takes 20-30 ms to the system to be stable.

![schema updated](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/schemaUpdated.png)

Vmeas is then not above the 0.6V that must not be exceeded for our GPIO.

Here is the opamp with 2 channels

![opamp 2 channels](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/opamp2chan.png)

It uses 600nA per channel => 1.2uA, with 14kHz GBW and 3.5V/us SR.

Let's try to implement this in Altium. We then have to add the processor to the library from the ground up.