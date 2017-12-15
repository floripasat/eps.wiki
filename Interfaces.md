The EPS module is connected to other modules using the PC104 connector. The solar panels, the kill switches, the remove before flight, the RTDs, the heater, the charging batteries connector and the JTAG pins are connected using Molex Picoblade connectors. The EPS module also has a jumper that connects the MCU VCC to the JTAG VCC and a header to debug the board via UART protocol. In the following sections each connector is detailed, with a picture showing the location on the EPS PCB and a table explaining each pin function.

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
        <td align="center"> Panel+ </td>
        <td align="center"> Solar panel positive terminal </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> Panel+ </td>
        <td align="center"> Solar panel positive terminal </td>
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

Kill-Switches Connectors

<table>
    <tr>
        <th rowspan="7"><img src="https://github.com/floripasat/eps/blob/master/images/kill_switches_connectors.png" width=250></th>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> Common Kill Switch </td>
        <td align="center"> Mosfet Gate Connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> Common Kill Switch </td>
        <td align="center"> Mosfet Gate Connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> NO Kill Switch </td>
        <td align="center"> +Vbat connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> NO Kill Switch </td>
        <td align="center"> +Vbat connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> NC Kill Switch </td>
        <td align="center"> PGND pull-down connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> NC Kill Switch </td>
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
        <td align="center"> Vcharging_batteries </td>
        <td align="center"> Batteries positive charging pin </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> Vcharging_batteries </td>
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
        <td align="center"> Connected to +Vbat </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> +RBF </td>
        <td align="center"> Connected to +Vbat </td>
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

## RTDs Connectors

<table>
    <tr>
        <th rowspan="17"><img src="https://github.com/floripasat/eps/blob/master/images/RTDs_connectors.png" width=250></th>
        <th><\th>
        <th colspan="2"> RTD1 </th>
        <th colspan="2"> RTD2 </th>
    </tr>
    <tr>
        <th> Number </th> 
        <th> Name </th>
        <th> Description </th>
        <th> Name </th>
        <th> Description </th>
    </tr>
    <tr>
        <td align="center"> 1 </td>
        <td align="center"> RTD6 </td>
        <td align="center"> RTD6 positive<br> connection </td>
        <td align="center"> RTD0 </td>
        <td align="center"> RTD0 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> RTD2 </td>
        <td align="center"> RTD2 positive<br> connection </td>
        <td align="center"> RTD1 </td>
        <td align="center"> RTD1 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> RTD3 </td>
        <td align="center"> RTD3 positive<br> connection </td>
        <td align="center"> RTD4 </td>
        <td align="center"> RTD4 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> NTC </td>
        <td align="center"> Batteries charger<br> NTC connection </td>
        <td align="center"> RTD5 </td>
        <td align="center"> RTD5 positive<br> connection </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> RTD common </td>
        <td align="center"> RTD negative<br> connection </td>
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
        <td align="center"> +Vbat </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> +Vbat </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 3 </td>
        <td align="center"> +Vbat </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 4 </td>
        <td align="center"> +Vbat </td>
        <td align="center"> Batteries positive pin </td>
    </tr>
    <tr>
        <td align="center"> 5 </td>
        <td align="center"> -Vbat </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> -Vbat </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 7 </td>
        <td align="center"> -Vbat </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 8 </td>
        <td align="center"> -Vbat </td>
        <td align="center"> Batteries negative pin </td>
    </tr>
    <tr>
        <td align="center"> 9 </td>
        <td align="center"> Vbat_common </td>
        <td align="center"> Batteries middle connection </td>
    </tr>
    <tr>
        <td align="center"> 10 </td>
        <td align="center"> Vbat_common </td>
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
        <td align="center"> Vmain_power </td>
        <td align="center"> Heater 1 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 2 </td>
        <td align="center"> Vmain_power </td>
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
        <td align="center"> Vmain_power </td>
        <td align="center"> Heater 2 positive connection </td>
    </tr>
    <tr>
        <td align="center"> 6 </td>
        <td align="center"> Vmain_power </td>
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


