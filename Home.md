# FloripaSat EPS Wiki

The Electrical Power System has been designed to harvest, store and distribute energy for the FloripaSat I cubesat mission. The energy harvesting system is based on solar energy conversion through six solar panels attached to the FloripaSat structure. The EPS is designed to operate the solar panels at their maximum power point. The solar energy harvested is stored in two lithium-ion batteries connected in series. The energy distribution is done by several integrated DC-DC converters. The full EPS system is composed of the solar panels, the EPS PCB, the Batteries PCB and the External Batteries Charger PCB.

![](https://github.com/floripasat/eps/blob/master/images/eps_PCB.png)

## How to use the EPS PCB

To use the EPS PCB the board needs to be properly powered-on and the code needs to be flashed to the MCU. To accomplish this the [Build and Upload tutorial](https://github.com/floripasat/eps/wiki/Tutorials#build-and-upload) should be followed, along with one of the [Power-on tutorials](https://github.com/floripasat/eps/wiki/Tutorials#power-on-using-a-msp-fet).
