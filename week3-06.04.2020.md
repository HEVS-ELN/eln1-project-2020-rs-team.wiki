We chose a reference voltage.

We found a cheap one (74 cents) with 1.25V out and Vin 2.5V-3.2V included. It uses 140uA on load. More on this will come later.

![reference voltage](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/RefTension.PNG)

We then added an OP-AMP to the measure circuit, so that the voltage in the earth doesn't exceed 250mV (to avoid electrolysis).

![opamp](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/opamp.png)

Here is our updated LTspice.

![ltspice updated](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/AmpliReducteurSonde.PNG)

![sim updated](https://github.com/HEVS-ELN/eln1-project-2020-rs-team/blob/master/img/SimulationAmpliReducteur.PNG)

