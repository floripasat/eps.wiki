# Power-on Using a MSP-FET
1. Place a jumper in the VCC_JTAG connector
1. Connect MSP-FET to PC and to the board
note: This procedure only guarantees that the Microcontroller is properly powered and should only be used in simple electrical/software tests.

# Power-on Using Voltage Source
1. Remove jumper from VCC_JTAG connector
1. Connect a structure switch to either SW1 or SW2 connectors
1. Connect 8.4 V voltage source, limited to 80 mA, from +VBat pin to -VBat pin
1. Connect 4.2 V voltage source, limited to 80 mA, from VBat_Common pin to -Vbat pin
1. Verify if the Vbus and Vbus1 leds are on

# Power-on Using Batteries
1. Remove jumper from VCC_JTAG connector
1. Connect a structure switch to either SW1 or SW2 connectors
1. Charge two batteries using a battery charger
1. Balance the batteries if necessary
1. Connect one battery to each connector in the EPS-batteries board taking caution of the polarities
1. Connect the EPS-batteries board to the EPS board
1. Verify if the Vbus and Vbus1 leds are on

# Build and Upload
1. If necessary, clone the EPS repository from github
1. If necessary, pull the changes from EPS repository
1. If necessary, import the fsat_eps project to Code Composer Studio
    1. Go to File -> Import
    1. Expand C/C++
    1. Select CCS Projects
    1. Browse to the eps\firmware
    1. Uncheck Automatically import referenced projects found in same search-directory
    1. Uncheck Copy projects into workspace
    1. Click Finish
1. Select the appropriate build configuration
    1. Click the arrow next to the hammer icon
    1. Select the appropriate build (use Debug if not specified)

        or
    1. Go to Project -> Build Configurations -> Set Active
    1. Select the appropriate build (use Debug if not specified)
1. Power-on the EPS board
1. Connect a MSP-FET to the board
1. Click Debug
    1. click the green bug icon

        or
    1. Go to Run -> Debug

        or
    1. Press F11

 