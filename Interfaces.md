The EPS module is connected to the other modules using the PC104 connector. The solar panels, the kill-switches, the remove before flight, the RTDs, the heater, the batteries charger connector and the JTAG pins are connected using Molex Picoblade connectors. The EPS module also has a jumper that connects the MCU VCC to the JTAG VCC and a header to debug the board via UART protocol. In the following sections each connector is detailed, with a picture showing the location on the EPS PCB and a table explaining each pin function.

## Solar Panels Connectors

<table>
    <tr>
        <th rowspan="5"><img src="https://github.com/floripasat/eps/blob/master/images/solar_panels_connectors.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> PGND </td>
        <td align="center"> Power Ground </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> PGND </td>
        <td align="center"> Power Ground </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> Panel+ </td>
        <td align="center"> Solar panel positive terminal </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> Panel+ </td>
        <td align="center"> Solar panel positive terminal </td>
    </tr>

</table> 

## Kill-Switches Connectors

<table>
    <tr>
        <th rowspan="7"><img src="https://github.com/floripasat/eps/blob/master/images/kill_switches_connectors.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> Common Kill-Switch </td>
        <td align="center"> Mosfet Gate Connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> Common Kill-Switch </td>
        <td align="center"> Mosfet Gate Connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> NO Kill-Switch </td>
        <td align="center"> +V<sub>bat</sub> connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> NO Kill-Switch </td>
        <td align="center"> +V<sub>bat</sub> connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> NC Kill-Switch </td>
        <td align="center"> PGND pull-down connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> NC Kill-Switch </td>
        <td align="center"> PGND pull-down connection </td>
    </tr>
</table> 

## External Batteries Charger Connector

<table>
    <tr>
        <th rowspan="5"><img src="https://github.com/floripasat/eps/blob/master/images/external_batteries_charger_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> V<sub>charging_batteries</sub> </td>
        <td align="center"> Batteries positive charging pin </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> V<sub>charging_batteries</sub> </td>
        <td align="center"> Batteries positive charging pin </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> PGND </td>
        <td align="center"> Power Ground </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> PGND </td>
        <td align="center"> Power Ground </td>
    </tr>
</table>

## Remove Before Flight Connector

<table>
    <tr>
        <th rowspan="5"><img src="https://github.com/floripasat/eps/blob/master/images/RBF_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> +RBF </td>
        <td align="center"> Connected to +V<sub>bat</sub> </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> +RBF </td>
        <td align="center"> Connected to +V<sub>bat</sub> </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> -RBF </td>
        <td align="center"> Connected to mosfet gate </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> -RBF </td>
        <td align="center"> Connected to mosfet gate </td>
    </tr>
</table>

## RTD1 Connector

<table>
    <tr>
        <th rowspan="9"><img src="https://github.com/floripasat/eps/blob/master/images/RTD1_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> RTD6 </td>
        <td align="center"> RTD6 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> RTD2 </td>
        <td align="center"> RTD2 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> RTD3 </td>
        <td align="center"> RTD3 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> NTC </td>
        <td align="center"> Batteries charger<br> NTC connection </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
</table>

## RTD2 Connector

<table>
    <tr>
        <th rowspan="9"><img src="https://github.com/floripasat/eps/blob/master/images/RTD2_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> RTD0 </td>
        <td align="center"> RTD0 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> RTD1 </td>
        <td align="center"> RTD1 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> RTD4 </td>
        <td align="center"> RTD4 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> RTD5 </td>
        <td align="center"> RTD5 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
</table>

## External Batteries PCB Connector

<table>
    <tr>
        <th rowspan="11"><img src="https://github.com/floripasat/eps/blob/master/images/batteries_pcb_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> +V<sub>bat</sub> </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> +V<sub>bat</sub> </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> +V<sub>bat</sub> </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> +V<sub>bat</sub> </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> -V<sub>bat</sub> </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> -V<sub>bat</sub> </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> -V<sub>bat</sub> </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> -V<sub>bat</sub> </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 9 </td>
        <td align="center"> V<sub>bat_common</sub> </td>
        <td align="center"> Batteries middle connection </td>
    </tr>
    <tr>
        <td align="center"> 10 </td>
        <td align="center"> V<sub>bat_common</sub> </td>
        <td align="center"> Batteries middle connection </td>
    </tr>
</table>

## Batteries Heaters Connector

<table>
    <tr>
        <th rowspan="9"><img src="https://github.com/floripasat/eps/blob/master/images/batteries_heater_connector.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> V<sub>main_power</sub> </td>
        <td align="center"> Heater 1 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> V<sub>main_power</sub> </td>
        <td align="center"> Heater 1 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> -Heater1 </td>
        <td align="center"> Heater 1 negative connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> -Heater1 </td>
        <td align="center"> Heater 1 negative connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> V<sub>main_power</sub> </td>
        <td align="center"> Heater 2 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> V<sub>main_power</sub> </td>
        <td align="center"> Heater 2 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> -Heater2 </td>
        <td align="center"> Heater 2 negative connection </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> -Heater2 </td>
        <td align="center"> Heater 2 negative connection </td>
    </tr>
</table>

## PC104

<table>
    <tr>
        <th colspan="4"> H1 (internal) </th>
        <th colspan="4"> H2 (external) </th>
    </tr>
    <tr>
        <th> Pin Nº </th>
        <th> Pin Name </th>
        <th> Pin Nº </th>
        <th> Pin Name </th>
        <th> Pin Nº </th>
        <th> Pin Name </th>
        <th> Pin Nº </th>
        <th> Pin Name </th>
    </tr>
    <tr>
        <th> 1 </th>
        <td align="center"> GND </td>
        <th> 2 </th>
        <td align="center"> GND </td>
        <th> 1 </th>
        <td align="center"> GND </td>
        <th> 2 </th>
        <td align="center"> GND </td>
    </tr>
    <tr>
        <th> 3 </th>
        <td align="center"> GND </td>
        <th> 4 </th>
        <td align="center"> GND </td>
        <th> 3 </th>
        <td align="center"> GND </td>
        <th> 4 </th>
        <td align="center"> GND </td>
    </tr>
    <tr>
        <th> 5 </th>
        <td align="center"> </td>
        <th> 6 </th>
        <td align="center"> </td>
        <th> 5 </th>
        <td align="center"> BUS6 </td>
        <th> 6 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 7 </th>
        <td align="center"> </td>
        <th> 8 </th>
        <td align="center"> </td>
        <th> 7 </th>
        <td align="center"> </td>
        <th> 8 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 9 </th>
        <td align="center"> </td>
        <th> 10 </th>
        <td align="center"> Beacon PA regulator enable </td>
        <th> 9 </th>
        <td align="center"> </td>
        <th> 10 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 11 </th>
        <td align="center"> </td>
        <th> 12 </th>
        <td align="center"> Main Radio PA regulator enable </td>
        <th> 11 </th>
        <td align="center"> </td>
        <th> 12 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 13 </th>
        <td align="center"> </td>
        <th> 14 </th>
        <td align="center"> </td>
        <th> 13 </th>
        <td align="center"> </td>
        <th> 14 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 15 </th>
        <td align="center"> </td>
        <th> 16 </th>
        <td align="center"> </td>
        <th> 15 </th>
        <td align="center"> </td>
        <th> 16 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 17 </th>
        <td align="center"> </td>
        <th> 18 </th>
        <td align="center"> </td>
        <th> 17 </th>
        <td align="center"> </td>
        <th> 18 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 19 </th>
        <td align="center"> </td>
        <th> 20 </th>
        <td align="center"> </td>
        <th> 19 </th>
        <td align="center"> </td>
        <th> 20 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 21 </th>
        <td align="center"> </td>
        <th> 22 </th>
        <td align="center"> </td>
        <th> 21 </th>
        <td align="center"> </td>
        <th> 22 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 23 </th>
        <td align="center"> </td>
        <th> 24 </th>
        <td align="center"> </td>
        <th> 23 </th>
        <td align="center"> </td>
        <th> 24 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 25 </th>
        <td align="center"> </td>
        <th> 26 </th>
        <td align="center"> </td>
        <th> 25 </th>
        <td align="center"> Payload regulator output </td>
        <th> 26 </th>
        <td align="center"> Payload regulator output </td>
    </tr>
    <tr>
        <th> 27 </th>
        <td align="center"> </td>
        <th> 28 </th>
        <td align="center"> </td>
        <th> 27 </th>
        <td align="center"> EPS-Beacon regulator output </td>
        <th> 28 </th>
        <td align="center"> EPS-Beacon regulator output </td>
    </tr>
    <tr>
        <th> 29 </th>
        <td align="center"> GND </td>
        <th> 30 </th>
        <td align="center"> GND </td>
        <th> 29 </th>
        <td align="center"> GND </td>
        <th> 30 </th>
        <td align="center"> GND </td>
    </tr>
    <tr>
        <th> 31 </th>
        <td align="center"> GND </td>
        <th> 32 </th>
        <td align="center"> GND </td>
        <th> 31 </th>
        <td align="center"> GND </td>
        <th> 32 </th>
        <td align="center"> GND </td>
    </tr>
    <tr>
        <th> 33 </th>
        <td align="center"> </td>
        <th> 34 </th>
        <td align="center"> </td>
        <th> 33 </th>
        <td align="center"> </td>
        <th> 34 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 35 </th>
        <td align="center"> </td>
        <th> 36 </th>
        <td align="center"> </td>
        <th> 35 </th>
        <td align="center"> Antenna regulator output</td>
        <th> 36 </th>
        <td align="center"> Antenna regulator output </td>
    </tr>
    <tr>
        <th> 37 </th>
        <td align="center"> </td>
        <th> 38 </th>
        <td align="center"> </td>
        <th> 37 </th>
        <td align="center"> </td>
        <th> 38 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 39 </th>
        <td align="center"> </td>
        <th> 40 </th>
        <td align="center"> </td>
        <th> 39 </th>
        <td align="center"> </td>
        <th> 40 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 41 </th>
        <td align="center"> BUS0 SDA </td>
        <th> 42 </th>
        <td align="center"> </td>
        <th> 41 </th>
        <td align="center"> </td>
        <th> 42 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 43 </th>
        <td align="center"> BUS0 SCL </td>
        <th> 44 </th>
        <td align="center"> </td>
        <th> 43 </th>
        <td align="center"> </td>
        <th> 44 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 45 </th>
        <td align="center"> OBDH regulator output </td>
        <th> 46 </th>
        <td align="center"> OBDH regulator output </td>
        <th> 45 </th>
        <td align="center"> Main power bus </td>
        <th> 46 </th>
        <td align="center"> Main power bus </td>
    </tr>
    <tr>
        <th> 47 </th>
        <td align="center"> Payload regulator output </td>
        <th> 48 </th>
        <td align="center"> Payload regulator output </td>
        <th> 47 </th>
        <td align="center"> </td>
        <th> 48 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 49 </th>
        <td align="center"> Main radio PA regulator output </td>
        <th> 50 </th>
        <td align="center"> Main radio PA regulator output </td>
        <th> 49 </th>
        <td align="center"> </td>
        <th> 50 </th>
        <td align="center"> </td>
    </tr>
    <tr>
        <th> 51 </th>
        <td align="center"> Beacon PA regulator output </td>
        <th> 52 </th>
        <td align="center"> Beacon PA regulator output </td>
        <th> 51 </th>
        <td align="center"> </td>
        <th> 52 </th>
        <td align="center"> </td>
    </tr>
</table>


