# Magneti Marelli Clusters

kw1281test supports several varieties of Magneti Marelli clusters that use K-line diagnostics. They can be identified by the part number info that is logged when connecting to the cluster. If it contains "M73" or "AGD", it's a Marelli cluster.

Here's a Marelli Beetle cluster (the "V" in "V23" indicates that it's a VW cluster):

```
1C0919861C  KOMBI+WEGFAHRS. M73 V23
```

Here's a Marelli Audi TT cluster (the "D" in "D10" indicates that it's an Audi cluster):

```
8N1920930E  KOMBI+WEGFAHRS. M73 D10
```

Here's a Marelli Seat Ibiza cluster:

```
6L0920823   KOMBIINSTRUMENT AGD V03
```

kw1281test can read the EEPROM of most Marelli clusters via the *GetSKC* command, but AGD clusters require a special procedure (see [below](#agd-clusters)).

For M73 clusters, there are at least 2 different variants with different EEPROM sizes and starting addresses, but the *GetSKC* command can often determine the right one automatically. If *GetSKC* returns an "Unsupported cluster version" error, you can attempt to determine the EEPROM type yourself by running the following 2 commands to see which one, if any, succeeds (replace "COM1" with the proper COM port used by your cable):

```
kw1281test.exe COM1 9600 17 DumpMarelliMem 3072 1024
kw1281test.exe COM1 9600 17 DumpMarelliMem 14336 2048
```

If *GetSKC* fails but either of the above commands succeeds, please [Open an Issue](https://github.com/gmenounos/kw1281test/issues/new) and attach your kw1281test.log so that I can add support for your cluster.

## Unsupported Clusters ##

You may run into a Marelli cluster that doesn't work with either of the above commands. In that case, you may still be able to read the EEPROM with an R270+ or other BDM hardware device, but it will require some electronics knowledge (e.g. soldering).

**Note that this is a risky procedure and you could destroy your cluster if something goes wrong. The author of this document is not responsible if you damage your cluster.**

Most of the common R270+ devices are inexpensive and come with little-to-no documentation and software. Presumably they're clones of a much more expensive device. The R270+ device has generic ribbon cable and connector. Plug in the ribbon cable (blue wire on the left when viewed from above) and separate 4 wires from the cable:
* Wire 1 - Blue (VDDX/VCC)
* Wire 7 - Black (Reset)
* Wire 19 - White (BKGD)
* Wire 26 - Brown (VSSX/GND)

![R270+ Wires](images/R270_Wires.jpg)

(You don't need to twist any wires together so ignore that in the above photo)

Strip a few mm of insulation from the end of each wire and tin the wire with a soldering iron and solder.

Then solder the 4 wires to the cluster circuit board.

Here's where they should be soldered for an Audi TT cluster:

![R270+ Audi TT](images/R270_Audi_TT.jpg)

Note that the wire colors in that photo do not match the color of R270+ wires. The actual colors and wire numbers are printed at the bottom of the photo. Ignore the crossed-out wire.

Here's where they should be soldered for a VW Beetle (1C0920803E) cluster (again, ignore the wire colors):

![VW Beetle](images/VW_Beetle.png)

**Don't plug anything into the blue and green connectors and don't apply power to the board. The processor will be powered by the R270+ wires.**

Plug the R270+ into a Windows PC and run the software.

The first thing you need to do is to choose the proper MCU Type. There is a 5 character code written on the large Motorola chip that is near where you soldered the wires. The code on my chip was 4K91D. My R270+ software did not list this device but I was still able to read the EEPROM by choosing 3K91D, which _was_ listed. Beware that in most cases you need to have an exact match or the software may be unable to read your EEPROM (best case) or destroy the cluster (worst case).

Then under "Memory", select "Eeprom".

To the right of that you'll see "8M", "4M" and "40M". None of those was selected by default in my software. I was unable to read the EEPROM unless I selected one of them. I chose "4M". I'm not sure if this is the reading speed or is supposed to be the frequency of the crystal on the board.

Then click the "Read" button. You will be asked "Do you check PIN State?" I think this just means, "Are you sure you soldered the right wires to the right place on the cluster's circuit board.

Then it will read and verify the EEPROM and allow you to save it to a file. If it doesn't save to a file automatically, click the "Save Binary File" button.

You can then inspect the binary file with a hex editor and locate the SKC using this method: https://github.com/gmenounos/kw1281test/issues/50#issuecomment-1770255129

I would also recommend that you read the Flash. If you [Open an Issue](https://github.com/gmenounos/kw1281test/issues/new) and share the Flash and EEPROM, I may be able to add support for your cluster in the future.

## AGD Clusters

Unfortunately the only way I know how to read the EEPROM on an AGD cluster is via a BDM device like the R270+ or via a CAN bus adapter connected to the cluster's green connector:

![AGD Green Connector Internals Showing CAN Bus Wires](images/Marelli_AGD_GreenConnector.jpg)

You'll need a CAN bus adapter that supports the SLCAN Protocol, which makes it behave like a serial port.

I own both of these and have tested them:

- https://www.deshide.com/product-details_SH-C31G.html
- https://openlightlabs.com/collections/frontpage/products/canable-0-4

If your adapter doesn't work, please [Open an Issue](https://github.com/gmenounos/kw1281test/issues/new) and I'll see if I can support it.

Once you get your CAN adapter hooked up and it appears as a serial port, you can use the *DumpMarelliAgdEeprom* command to retrieve the SKC:

```
.\kw1281test.exe com6 9600 17 DumpMarelliAgdEeprom ibiza.bin
KW1281Test: Yesterday's diagnostics...Today.

Version 1.0.18 (https://github.com/gmenounos/kw1281test/releases)
Command Line: kw1281test com6 9600 17 DumpMarelliAgdEeprom ibiza.bin
OSVersion: Microsoft Windows NT 10.0.26300.0
.NET Version: 11.0.1
Culture: en-US
Opening Generic serial port com6
Disconnecting...
Teaching the TP TX ID 0x7AF...
Waiting for acknowledgment...
Sending desired channel parameters...
Waiting for channel parameters acknowledgment...
Sending Security Access request...
Security Access challenge: 2D-87-7A-0A
Security Access response: EF-C2-E1-1F
Sending Security Access response...
Reading EEPROM...
Disconnecting...
EEPROM read complete. Total bytes read: 2048
SKC: 03281
```

If the above doesn't work, double-check your wiring and make sure you have CAN-H on the adapter connected to CAN-H on the cluster and verify the same for CAN-L. Also, you may need to enable the 120 ohm termination resistor on your adapter. If you still can't get this working, run a CAN bus monitor like [CANgaroo](https://github.com/Schildkroet/CANgaroo) and make sure your adapter is seeing CAN frames on the bus.
