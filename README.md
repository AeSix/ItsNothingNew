# ItsNothingNew 
An open modular digital storage system using standard components

(INN, Inn-Carts, {INN-Vid, INN-Gam, INN-Dat, INN-aud})

In spirit, ItsNothingNew is a cartridge-like (referred to as cartridges / carts) storage media system that will host media of various kinds.  When inserted into the reader, the media will automatically be presented, started or run (potentially)  These carts will be of a reasonable size to host a printed label which is easily readable, small enough to keep many in a shoe-box sized container, and durable enough to give NES controllers a run for their money! (hopefully!)

The project is targeting Raspberry Pi 5 systems, and will include hardware add-on boards (Calling this a HAT or HAT+ is not ideal as that has certain expectations.  I'm calling it a "Mega-HAT" - it will make various connections, not just through GPIO, to make the whole of the project have a simplified user experience, at the cost of design, engineering and implimentation complexity.  And hopefully while keeping the costs down, or at least reasonable.

WARNING: OLD MAN PROJECT!
At this point, I have to say - there is no technological advancement or purpose behind this project - it is for fun, and for a retro- or vintage experience with modern(ish) technologies. Basically, I'm tired of doom-scrolling my game lists, music apps, and streaming services. USB sticks get lost, have no label-capacity, and generally just augment the issues I'm trying to get away from. 

There is three major aspects to this project:
The software
The mega-HAT
The cartridges

Check "tech_details" file for specifics regarding each of these. 

I will be working on this project with 2 distinct objects: a DIY project anyone can tinker with and build in their own way - and a commercialized version that will allow for a standards approach.  Basically, if you DIY for your own use, you can change the hardware specs as you see fit, but if you want to make it compatible with others, using the commercilized specs will be required, for the most part. To clarify, I'm calling it commercialized, because I do intend to have readers and blank carts for sale, and hope others will publish their own content on the format at some point as well. 

Required for view:
## License

This project uses a dual-license structure to cover both software and physical hardware designs:

* **Software & Firmware (`Apache-2.0`):** All source code, firmware, scripts, and software documentation (located in `/software`, `/firmware`, etc.) are licensed under the **Apache License, Version 2.0**. See [LICENSE-SOFTWARE](LICENSE-SOFTWARE) for the full text.
* **Hardware Designs (`CERN-OHL-P-2.0`):** All schematics, PCB layouts, Gerber files, Bills of Materials (BOM), and 3D CAD/enclosure files (located in `/hardware`, `/cad`, etc.) are licensed under the **CERN Open Hardware Licence Version 2 - Permissive**. See [LICENSE-HARDWARE](LICENSE-HARDWARE) for the full text.

### Attribution Requirements
Commercial and non-commercial redistribution is permitted under both licenses provided that you:
1. Retain all original copyright, patent, trademark, and attribution notices.
2. Include a copy of the relevant license (`LICENSE-SOFTWARE` and/or `LICENSE-HARDWARE`) and the [NOTICE](NOTICE) file with any distributed software, source files, or hardware documentation.
3. Document any modifications made to the original source code or hardware design files.
