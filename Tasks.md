* [MCU Configuration](https://github.com/floripasat/eps/wiki/Tasks#mcu-configuration)
* [Battery Monitor Configuration](https://github.com/floripasat/eps/wiki/Tasks#batteries-monitor-configuration)
* [External ADC Configuration](https://github.com/floripasat/eps/wiki/Tasks#external-adc-configuration)
* [System Initialization](https://www.youtube.com/playlist?list=PLpuDUpB0osJmZQ0a3n6imXirSu0QAZIqF)
* Batteries Monitor Measurements
* Batteries Temperatures Measurements
* Measure EPS-Beacon Current
* Measure Main Bus Voltage
* Measure Boost Output Voltage
* Measure MCU Internal Temperature
* Execute Batteries Temperature Control Algorithm
* Send Data to Beacon
* Execute Energy Level Algorithm
* Actuate on Regulators
* Send Data to OBDH
* Measure Solar Panels Currents
* Measure Solar Panels Voltage
* Calculate Solar Panels Measurements Mean
* Execute MPPT Algorithm 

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
    * 2.5 V External reference
* SPI
    * UCA1
    * Master mode
    * 1 MHz
* I<sup>2</sup>C
    * Slave mode
    * Own address 0x48
* Timers
    * TA0.0 1 second interrupt
    * TA1.0 100 milliseconds interrupt
    * TB0.1 - TB0.3 500 kHz PWM signal
    * TA1.1 - TA1.2 50 kHz PWM signal

## Batteries Monitor Configuration

This task configures the batteries monitor registers via one-wire protocol. The configuration sets thresholds and the batteries initial state of charge. The registers are configured as follows:

* Protection Register
    * Enable charge and discharge
* Protector Threshold Register
    * Set the overvoltage threshold to ~4.26 V
* Status Register
    * Clear all flags
* Control Register
    * Set the undervoltage threshold to 2.60 V
* Overcurrent Thresholds Register
    * Set the short-circuit current threshold to 15 A
    * Set the charging overcurrent threshold to 5 A
    * Set the discharging overcurrent threshold to 7.5 A
* Accumulated Current Register
    * Set initial charge to 3 Ah (fully charged). This configuration is run only once during the satellite lifetime.

## External ADC Configuration

This task configures the external ADC that reads temperatures from several RTDs placed on the batteries and other strategic points in the satellite.

* MUX0 Register
    * Turn off the burn-out current source
* Vbias Register
    * Disable Vbias
* MUX1
    * Turn internal reference generator always on
    * Select external 0 reference
    * Select normal operation mode
* SYS0 Register
    * Set PGA gain to 1
    * Set Data Ouput Rate to 40 SPS
* IDAC0 Register
    * Set DOUT/D̅R̅D̅Y̅ to only Data Out mode
    * Set excitation current sources magnitude to 100 µA

## System Initialization

This task sets the initial state for the regulators and the LMC555. The regulators are enabled/disabled based on the energy level of the batteries, and the LMC555 is kept disabled.

