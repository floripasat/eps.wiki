**1. What is EPS? What is for?**  
Electrical Power System is a subsytem of satellite responsible to collect stored and distribute for another modules the energy received from six solar panels. The energy received by solar panel is stored in two lithium-ion
batteries connected is series. To distribute, has integrated DC-DC for each module, this is important because each ones need different voltage and current.

**2. How much energy is harvested with solar panels? How EPS know the current of the solar painels?**  
The energy is approximately 2,4 W, with Vmpp = 4800 mV; Impp = 500 mA; at Spectrum: AMO WRC = 1367 W/m². To know the current, EPS use a Shunt Resistor of 0.05 ohm and a High Precision, Low Voltage, Current-Sense Amplifier.

**3. How much energy is stored in batteries?**  
The batteries has a nominal voltage of 7.4 V (3.7 V each battery) and electrical charge capacity of 3Ah.

**4. How it control the charger of batteries?**   
The board uses a BQ2057wsn chip that controls the batteries charging procedure.

**5. How much power can be sourced to the satellite?**  
The Power Consumption Dynamic maximum is approximately 5.4 W. But, each module can sourced a different value for voltage and current:
* Main power bus: batteries voltage/3A;
* EPS/Beacon: 3V3/2A;
* PA Transceiver Radio: 3V3/5A;
* PA Beacon: 3V3/5A;
* Antenna Module: 3V3/2A;
* OBDH/Transceiver radio/solar panel sensors: 3V3/1A;
* RUSH: 5V/3A.  


**6. What if there is no batteries?**  
The consume of all system will depend directly from the satellite positioning as well as solar panels.

**7. Why the module use Crystals?**  
Porque é necessário gerar um sinal PWM em alta frequência para que com este sinal seja possível controlar os conversores dos paineis solares. É importante também porque, com a frequencia dividida, seja possível ulilizar no clock no microcontroladore.  

**8. Why use microcontroller MSP430?**  
Because, has Ultra-low-power design, a robust and flexible system (I2C interfaces, SPI, UART, internal flash memory, timers, ADC ...) and a step-by-step debugging interface through JTAG. Because the timer generate PWM signal.

**9. Why is there a temperature gauge?**
Como a bateria não funciona em temperaturas muito baixas, é necessário aquecê-las. Para isso, é medido a temperatura para contorar seu aquecimento.

**10. What is the function of the 555 timer?**
Para controlar os paineis, caso o microcontrolador MSP430 falhar. 


