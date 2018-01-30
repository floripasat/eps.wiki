# FloripaSat EPS Wiki

The Electrical Power System has been designed to harvest, store and distribute energy for the FloripaSat I cubesat mission. The energy harvesting system is based on solar energy conversion through six solar panels attached to the FloripaSat structure. The EPS is designed to operate the solar panels at their maximum power point. The harvested solar energy is stored in two lithium-ion batteries connected in series. The energy distribution is done by several integrated DC-DC converters. The full EPS system is composed of the solar panels, the EPS PCB, the Batteries PCB and the External Batteries Charger PCB.

![](https://github.com/floripasat/eps/blob/master/images/eps_PCB.png)

## Highlighted Features

* Compatible with Gomspace Solar Panels or panel of similar characteristics
* Compliant with CubeSat standard
* Low power MSP430 MCU up to 20 MHz
* Maximum power point tracking
* Overvoltage, undervoltage, overcurrent and short circuit protection for the batteries
* Consumption measurement capability
* Solar panels power measurement capability
* Batteries electrical measurements capability
* One 3.3V/1A, two 3.3V/2A, one 5V/3A, two 5V/5A and one battery voltage supply output pins
* Seven temperature measurements with high accuracy
* Operates on five energy levels
* Low power operation capability
* Board for batteries support
* Board to control the external charging of the batteries before the flight

## General Characteristics
<table>
  <tr>
    <td>Mechanical Dimensions (LxWxH)</td>
    <td>Main Board</td>
    <td>94 mm x 90 mm x 12 mm</td>
  </tr>
  <tr>
    <td></td>
    <td>Batteries Board</td>
    <td>72 mm x 64 mm x 28 mm</td>
  </tr>
  <tr>
    <td></td>
    <td>Charger Board</td>
    <td>42 mm x 26 mm x 12 mm</td>
  </tr>
  <tr>
    <td>Mass</td>
    <td>Main Board</td>
    <td>91 g</td>
  </tr>
  <tr>
    <td></td>
    <td>Batteries Board</td>
    <td>21g</td>
  </tr>
  <tr>
    <td></td>
    <td>Charger Board</td>
    <td>5 g</td>
  </tr>
  <tr>
    <td>Operating Temperature</td>
    <td></td>
    <td>-20 ºC to +70 ºC</td>
  </tr>
  <tr>
    <td>Thermal Dissipation</td>
    <td></td>
    <td>&lt; 1.3 W</td>
  </tr>
  <tr>
    <td>Power Supply</td>
    <td>Digital Circuits</td>
    <td>3.3 V ± 0.1 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Batteries Charging</td>
    <td>4.5 V to 15 V ± 0.1 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Batteries Control</td>
    <td>4 V to 9.2 V ± 0.1 V</td>
  </tr>
  <tr>
    <td>Power Consumption</td>
    <td>Static</td>
    <td>0.43 W</td>
  </tr>
  <tr>
    <td></td>
    <td>Dynamic</td>
    <td>5.4 W</td>
  </tr>
  <tr>
    <td>Current Sensor</td>
    <td>Solar Panels</td>
    <td>up to 600 mA ± 18 mA</td>
  </tr>
  <tr>
    <td></td>
    <td>Voltage Regulator<br>TPS5420QDRQ1</td>
    <td>up to 300 mA ± 9 mA</td>
  </tr>
  <tr>
    <td>Voltage Measurement</td>
    <td>Solar Panels (+X -Y)</td>
    <td>up to 4.84 V ± 0.1452 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Solar Panels (+Y -Z)</td>
    <td>up to 4.84 V ± 0.1452 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Solar Panels (+Z -X)</td>
    <td>up to 4.84 V ± 0.1452 V</td>
  </tr>
  <tr>
    <td></td>
    <td>MPPT Boost Ouput</td>
    <td>up to 10 V ± 0.3 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Main Power Bus</td>
    <td>up to 10 V ± 0.3 V</td>
  </tr>
  <tr>
    <td>Batteries Measurements</td>
    <td>Voltage</td>
    <td>up to 4.6 V ± 0.23 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Current</td>
    <td>up to 5.12 A ± 0.256 A</td>
  </tr>
  <tr>
    <td></td>
    <td>Electrical Charge</td>
    <td>up to 40.96 Ah ± 2.048 Ah</td>
  </tr>
  <tr>
    <td></td>
    <td>Average Current</td>
    <td>up to 5.12 A ± 0.256 A</td>
  </tr>
  <tr>
    <td></td>
    <td>Temperature</td>
    <td>-128 ºC to 128 ºC ± 2 ºC</td>
  </tr>
  <tr>
    <td></td>
    <td>Charge/Discharge Cycles</td>
    <td>up to 512 cycles</td>
  </tr>
  <tr>
    <td>Batteries Protection</td>
    <td>Overvoltage</td>
    <td>8.7 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Undervoltage</td>
    <td>5.4 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Overcurrent</td>
    <td>3.3 A</td>
  </tr>
  <tr>
    <td>Temperature Measurements</td>
    <td></td>
    <td>-50 ºC to 170 ºC ± 2 ºC</td>
  </tr>
  <tr>
    <td>MPPT Efficiency</td>
    <td></td>
    <td>over 95 %</td>
  </tr>
  <tr>
    <td>I²C (slave mode)</td>
    <td>Voltage</td>
    <td>3.3 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Bit Rate</td>
    <td>up to 400 kbit/s</td>
  </tr>
  <tr>
    <td>UART</td>
    <td>Voltage</td>
    <td>3.3 V</td>
  </tr>
  <tr>
    <td></td>
    <td>Baudrate</td>
    <td>4800 bit/s</td>
  </tr>
</table>

## How to use the EPS PCB

To use the EPS PCB the board needs to be properly powered-on and the code needs to be flashed to the MCU. To accomplish this the [Build and Upload tutorial](https://github.com/floripasat/eps/wiki/Tutorials#build-and-upload) should be followed, along with one of the [Power-on tutorials](https://github.com/floripasat/eps/wiki/Tutorials#power-on-using-a-msp-fet).
