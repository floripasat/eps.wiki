## MCU Configuration

* Clock
    * 8 MHz master clock
    * 32 MHz sub-master clock
    * 16 MHz auxiliary clock
* Watchdog
    * 1 second timeout
* UART
    * UCA0 at 4800 bps for the beacon communication
    * UCA2 at 115200 bps for debugging
* ADC
    * 2.5 V External eeference
* SPI
    * UCA1
    * Master oode
    * 1 MHz
* I<sup>2</sup>C
    * Slave mode
    * Own address 0x48
* Timers
    * TA0.0 1 second interrupt
    * TA1.0 100 milliseconds interruot
    * TB0.1 - TB0.3 500 kHz PWM signal
    * TA1.1 - TA1.2 50 kHz PWM signal