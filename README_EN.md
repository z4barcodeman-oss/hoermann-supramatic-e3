# Control a Hörmann SupraMatic E3 with Home Assistant

[Deutsch](README.md)

> **You build, commission and operate this project at your own risk.** I cannot promise individual technical support for assembly or troubleshooting.
>
> **Experience required.** This project is intended for experienced electronics builders. You should be able to read a wiring diagram, solder through-hole components, check pin assignments and polarity, and use a multimeter to trace faults on the low-voltage side. Work on the 230 V mains section requires a qualified electrical professional.

One ESP32 box per door provides open, stop and close controls alongside the original pushbutton and remotes. The project is in use on two SupraMatic E3 sectional doors. Each dashboard shows the door state, with green for closed and red for open. A separate diagnostic indicates receipt of a valid bus telegram. Wi-Fi can already be connected while the opener is still silent.

If the door stays open for five minutes, Home Assistant sends a notification with the door name to the configured smartphone. Closing is manual. A second door can have its own notification, which can go to the same smartphone or to additional devices. The original installation uses Nabu Casa for remote access.

Each box contains a 5 V power board, an ESP32/RS485 interface and a lid-mounted indicator board. All three bare PCBs are available from Mario Andres on request. For availability and shipping, email me at [z4_barcodeman@me.com](mailto:z4_barcodeman@me.com). The power and interface boards are revision 1.2, including the updated labels and the interface test pads checked in the Gerber viewer.

**Before the first bus test, read the reported fault 4 and loss of local control in the [commissioning guide](dokumentation/COMMISSIONING_EN.md).**

- [Parts, assembly, suppliers and 3D views](ASSEMBLY_EN.md)
- [Printable enclosure and editable CAD](gehaeuse/README_EN.md)
- [Box wiring diagram (PDF)](dokumentation/Hoermann_Box_Wiring_EN.pdf)
- [UAP connector pinout (PDF)](dokumentation/Hoermann_UAP_Bus_Pinout_EN.pdf)
- [Single-door ESPHome configuration](esphome/garage-door.yaml)

Set `wifi_ssid`, `wifi_password`, `garage_api_key` and `garage_fallback_password` locally. For another door, choose distinct node, display and fallback hotspot names and separate device credentials. After pairing, verify ESP32 connectivity, valid bus reception and the actual door position as described in the commissioning guide.

## Software license and attribution

The ESPHome configuration uses the external components `uapbridge` and `uapbridge_esp` from [14yannick/hoermann_door](https://github.com/14yannick/hoermann_door). The upstream project is MIT-licensed (Copyright (c) 2021 stephan192). The [complete original license text](licenses/hoermann_door-MIT.txt) is included here. When redistributing the upstream code or firmware containing it, include the applicable license and copyright notices.

This MIT license applies to the identified third-party components, not automatically to this project's own hardware designs, PCBs, enclosure files or documentation. This notice grants no additional license for those materials.
