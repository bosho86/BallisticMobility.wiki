Welcome to the BallisticMobility wiki!

This repo has the Sentaurus Device implementation of InGaAs Double gate FET, that simulates ballistic electron quantum transport by using simple drift-diffusion code.

Sentaurus Device is an advanced multidimensional device simulator capable of simulating electrical, thermal, and optical characteristics of silicon-based and compound semiconductor devices. Sentaurus Device is a new-generation device simulator for designing and optimizing current and future semiconductor devices.

https://www.synopsys.com/silicon/tcad/device-simulation/sentaurus-device.html

The derivation of both models stars from the simple first moment of the Boltzmann transport equation (BTE):

![](https://github.com/bosho86/BallisticMobility/blob/master/boltzman.png)

Taking the uni dimensional case of the x-direction:

![](https://github.com/bosho86/BallisticMobility/blob/master/moment.png)

And if we consider the kinetic limit, where the diffusive electron or hole mobility tends to infinite and we could integrate the grounded source to the drain results in an energy balance for the kinectic electrons flowing from the contacts to the channel, as shown in the following figure.

![](https://github.com/bosho86/BallisticMobility/blob/master/grafica.png)

Then the ballistic velocity of the thermionic electrons (the electrons flowing over the energy barrier) can be calculated in the following form, where the injection velocity (vinj) is the drain-source voltage divided by the thermal voltage.
![](https://github.com/bosho86/BallisticMobility/blob/master/contacts.png)

Then the electron ballistic mobility model can be expressed as the following:

![](https://github.com/bosho86/BallisticMobility/blob/master/ballisticmobility.png)


![](https://github.com/bosho86/BallisticMobility/blob/master/result.png)

For a more detailed derivation please visit:

https://www.sciencedirect.com/science/article/abs/pii/S0038110118306439

