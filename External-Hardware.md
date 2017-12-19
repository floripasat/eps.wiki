## Solar Panels

![](https://github.com/floripasat/eps/blob/master/images/P110.png)

There are five [P110](https://gomspace.com/UserFiles/Subsystems/datasheet/gs-ds-nanopower-p110-26.pdf) solar panels from Gomspace and one [Top](https://www.isispace.nl/wp-content/uploads/2016/02/Solar-Panels-Brochure-v1.pdf) solar panel from ISIS. Each solar panel is composed of two Azur Space [3G30A](http://www.azurspace.com/images/products/0003401-01-01_DB_3G30A.pdf) solar cells connected in series. The solar panels are connected two-by-two in parallel. The electrical characteristics for full sunlight in LEO are as follows:

|  Parameter |          Condition          |  Min | Typical |  Max | Unit |
|:----------:|:---------------------------:|:----:|:-------:|:----:|:----:|
|   Voltage  |       Optimal Voltage       | 4.64 |         | 4.84 |   V  |
|   Current  | Current at  Optimal Voltage |  490 |         |  508 |  mA  |
|    Power   |        Maximum Power        | 2270 |         | 2400 |  mW  |
| Efficiency |                             | 29.8 |    30   | 30.2 |   %  |

[Back to Top](https://github.com/floripasat/eps/wiki/External-Hardware#)

## Batteries Board

![](https://github.com/floripasat/eps/blob/master/images/batteries_board.png)

The FloripaSat batteries are not on the EPS PCB due to size restrictions. An auxiliary PCB contains the batteries and it is connected to the the EPS PCB using a power header. The Batteries,  [ICR18650-30B](http://gamma.spb.ru/media/pdf/liion-lipolymer-lifepo4-akkumulyatory/ICR18650-30B.pdf), are two lithium-ion connected in series that supply up to 22.2 Wh. The electrical characteristics are displayed in the Table below.

|         Parameter         	| Value 	| Unit 	|
|:-----------------------------:|:-------------:|:-----:|
|      Nominal Capacity     	|  2950 	|  mAh 	|
|      Nominal Voltage      	|  3.78 	|   V  	|
|      Charging Voltage     	|  4.35 	|   V  	|
| Standard Charging Current 	|  1475 	|  mA  	|
| Max. Charging  Current    	|  2950  	|  mA  	|
| Max. Discharging Current  	|  5900  	|  mA  	|
| Discharge cut-off Voltage 	|  2.75  	|  V    |
| Operating Temperature     	|  0-45  	|  ºC   |

The batteries are fixed in the batteries PCB by a 18650 battery holder. Also, a mechanical holder is placed over the batteries and screwed to the board. One heater is placed around each battery.

[Back to Top](https://github.com/floripasat/eps/wiki/External-Hardware#)

## Batteries Charger

![](https://github.com/floripasat/eps/blob/master/images/batteries_charger_board.png)

The EPS subsystem has an external batteries charger to recharge the batteries before the flight. The board uses a [BQ2057wsn](http://www.ti.com/lit/ds/symlink/bq2057t.pdf) chip that controls the batteries charging procedure. The External Batteries Charger PCB shall be connected to the EPS PCB using wires in the headers. The Table below shows the charger parameters and procedure to perform batteries charging through this PCB.

|      Parameter     |  Min  | Typical |  Max  | Unit |
|:------------------:|:-----:|:-------:|:-----:|:----:|
|   V<sub>cc</sub>   |  4.5  |         |   15  |   V  |
|    V<sub>o</sub>   | 8.317 |   8.4   | 8.484 |   V  |
|   V<sub>sns</sub>  | 113.6 |   125   | 137.5 |  mV  |
|   I<sub>reg</sub>  | 1.385 |   1.52  | 1.677 |   A  |
|  I<sub>term</sub>  |  293  |   170   |   48  |  mA  |

[Back to Top](https://github.com/floripasat/eps/wiki/External-Hardware#)

