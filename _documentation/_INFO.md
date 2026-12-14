Documentation for ItsNothingNew:

==============
Hardware Docs:
--------------
Cartridge.md  - This details the SPI/SDIO/I2C channels needed for various storage chips/media. Ecludes USB.
Chassis.md  - the physical cartridge shape, dimensions, connectors, and such detailed out 
Mega-HAT.md  - details out the circuit breakouts, signal processing, and physical connections to a Pi 5
Interface.md  - includes physical circuit & connection descriptions (i.e. plug & socket, pin & header, etc)

==============
Software Docs:
--------------
Detector.md  - The program used to detect the insertion of the cartridge, hands off to th Initiator
Initiator.md  - reads the cartridge meta info, loads the appropriate program and the contents of the cart
Composer.md  - Creates the meta info file(s), writes the contents to the cart, sets various options
Mega-HAT.md  - Any software or drivers needed to control the Mega-HAT functions

===================
Firmware / Pi Docs:
-------------------
Device-Tree.md  - Any alterations to the Pi 5 device tree that may be needed
Device-Conf.md  - Any other config changes for the Pi 5 or the installed OS for INN to work as intended
Mega-HAT.md  - Describing any firmware which may be needed for the Mega-HAT. Should remain unused, hopefully!

.
