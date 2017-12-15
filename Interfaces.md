The EPS module is connected to other modules using the PC104 connector. The solar panels, the kill switches, the remove before flight, the RTDs, the heater, the charging batteries connector and the JTAG pins are connected using Molex Picoblade connectors. The EPS module also has a jumper that connects the MCU VCC to the JTAG VCC and a header to debug the board via UART protocol. In the following sections each connector is detailed, with a picture showing the location on the EPS PCB and a table explaining each pin function.

## Solar Panels Connectors

<img src="https://github.com/floripasat/eps/blob/master/images/solar_panels_connectors.png" width=250>

| Number |  Name  |          Description          |
|:------:|:------:|:-----------------------------:|
|    1   | Panel+ | Solar panel positive terminal |
|    2   | Panel+ | Solar panel positive terminal |
|    3   |  PGND  |          Power ground         |
|    4   |  PGND  |          Power ground         |
