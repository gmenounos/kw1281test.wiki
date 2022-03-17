# KW1281Test Wiki Contribution

## KW1281Test Wiki Contribution
## Introduction
kw1281test is a command-line utility created by user @gmenounos at the TDIclub.com message board. Versions are available for Windows, Mac, and Linux.
With this tool and a generic OBD2 scan tool (KKL), users can read and make modifications to various electronic control systems on numerous vehicles from VWAG (roughly translated as "Volkswagen Auto Group") for vehicles manufactured from approximately 1998 to 2010, depending on market and models.

## OBDII Cable
The interface cable needs to be a “dumb” serial—>KKL or USB—>KKL cable.
Legacy cables from Ross-Tech (makers of VCDS) can most likely be used but will require the installation of Virtual COM Port drivers. See https://www.ross-tech.com/vag-com/usb/virtual-com-port.php for details on how to do that.

The cheap blue KKL cables (Example: https://www.amazon.com/gp/product/B00K6498D0) usually use a CH340 chip. kw1281test only supports CH340 cables on Windows. Sometimes a small white driver CD is included with the cable but it's better to download the drivers. Here are installation instructions and download links for the CH340 drivers: https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all

A USB—>serial adapter can be used with a (very) old serial KKL cable on more modern computers, but the adapter cable needs to have an FTDI controller chip, (as opposed to e.g., PL2303 chip).

## Vehicle Controllers (electronic modules):

* 01 - Engine (ECU) - ? baud
* 17 - Instruments (instrument cluster - speedometer, tachometer et al.) - ? baud
* 46 - Comfort Module (CCM) - door locking, window operation - ? baud
* 56 - Radio (stereo head unit) - ? baud

## OBDII Cable Identification (?)

### Windows:
In Device Manager, look under PORTS and take note of which COM port is being used by your KKL cable.

### Mac:
- Click the Apple menu top left of display, 
- hold down OPTION 
- ABOUT THIS MAC will turn to SYSTEM INFORMATION - click that.
- Under HARDWARE, 
 - click USB, 
 - then find your cable in the DEVICE TREE (top window, right-hand side). 
 - Take note of serial number of your cable (eight-character number - e.g., A12JCDR4)

### Linux (ARM):

Like on a Mac, you will have to take note of your serial number of your cable.
Instructions to locate your serial number on linux are here:

[Find FTDI cable serial number on Linux](https://github.com/gmenounos/kw1281test/wiki/Find-FTDI-cable-serial-number-on-linux)

## Installation
### Windows:

### Mac:

### Linux:

## Vehicle Controllers (electronic modules):

* 01 - Engine (ECU) - ? baud
* 17 - Instruments (instrument cluster - speedometer, tachometer et al.) - ? baud
* 46 - Comfort Module (CCM) - door locking, window operation - ? baud
* 56 - Radio (stereo head unit) - ? baud

## Usage

### Windows:
```
KW1281Test PORT BAUD ADDRESS COMMAND [args]
```
### Mac: 
```
KW1281Test SERIAL BAUD ADDRESS COMMAND [args]
```
(where SERIAL = serial number of cable, as determined from SYSTEM INFORMATION as described above)

### Linux: 
```
kw1281test SERIAL BAUD ADDRESS COMMAND [args]
```
(where SERIAL = serial number of cable, as determined from the D2xx driver example "read" program)


## Parameters:
    PORT = COM1|COM2|etc.
    BAUD = 10400|9600|etc.
    ADDRESS = The controller address, e.g. 1 (ECU), 17 (cluster), 46 (CCM), 56 (radio)
    COMMAND =
        ActuatorTest
        AdaptationRead CHANNEL [LOGIN]
            CHANNEL = Channel number (0-99)
            LOGIN = Optional login (0-65535)
        AdaptationSave CHANNEL VALUE [LOGIN]
            CHANNEL = Channel number (0-99)
            VALUE = Channel value (0-65535)
            LOGIN = Optional login (0-65535)
        AdaptationTest CHANNEL VALUE [LOGIN]
            CHANNEL = Channel number (0-99)
            VALUE = Channel value (0-65535)
            LOGIN = Optional login (0-65535)
        BasicSetting GROUP
            GROUP = Group number (0-255)
            (Group 0: Raw controller data)
        ClarionVWPremium4SafeCode
        ClearFaultCodes
        DelcoVWPremium5SafeCode
        DumpEdc15Eeprom [FILENAME]
            FILENAME = Optional filename
        DumpEeprom START LENGTH [FILENAME]
            START = Start address in decimal (e.g. 0) or hex (e.g. $0)
            LENGTH = Number of bytes in decimal (e.g. 2048) or hex (e.g. $800)
            FILENAME = Optional filename
        DumpMarelliMem START LENGTH [FILENAME]
            START = Start address in decimal (e.g. 3072) or hex (e.g. $C00)
            LENGTH = Number of bytes in decimal (e.g. 1024) or hex (e.g. $400)
            FILENAME = Optional filename
        DumpMem START LENGTH [FILENAME]
            START = Start address in decimal (e.g. 8192) or hex (e.g. $2000)
            LENGTH = Number of bytes in decimal (e.g. 65536) or hex (e.g. $10000)
            FILENAME = Optional filename
        DumpRB8Eeprom START LENGTH [FILENAME]
            START = Start address in decimal (e.g. 66560) or hex (e.g. $10400)
            LENGTH = Number of bytes in decimal (e.g. 1024) or hex (e.g. $400)
            FILENAME = Optional filename
        GetSKC
        GroupRead GROUP
            GROUP = Group number (0-255)
            (Group 0: Raw controller data)
        LoadEeprom START FILENAME
            START = Start address in decimal (e.g. 0) or hex (e.g. $0)
            FILENAME = Name of file containing binary data to load into EEPROM
        MapEeprom
        ReadFaultCodes
        ReadIdent
        ReadEeprom ADDRESS
            ADDRESS = Address in decimal (e.g. 4361) or hex (e.g. $1109)
        ReadSoftwareVersion
        Reset
        SetSoftwareCoding CODING WORKSHOP
            CODING = Software coding in decimal (e.g. 4361) or hex (e.g. $1109)
            WORKSHOP = Workshop code in decimal (e.g. 4361) or hex (e.g. $1109)
        WriteEeprom ADDRESS VALUE
            ADDRESS = Address in decimal (e.g. 4361) or hex (e.g. $1109)
            VALUE = Value in decimal (e.g. 138) or hex (e.g. $8A)

## Examples:
Identify manufacturer / model of instrument cluster in your car:
**### Windows with COM4:**###

KW1281Test COM4 10400 17 ReadIdent

**### Mac with cable serial # **### A12JCDR4**### :**###

KW1281Test A12JCDR4 10400 17 ReadIdent