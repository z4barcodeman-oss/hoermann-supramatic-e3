# Parts and assembly per garage door box

[Deutsch](BESTUECKUNG.md) · [Commissioning and bus fault precautions](dokumentation/COMMISSIONING_EN.md)

> **Experience required.** This project is intended for experienced electronics builders. You should be able to read a wiring diagram, solder through-hole components, check pin assignments and polarity, and use a multimeter to trace faults on the low-voltage side. Work on the 230 V mains section requires a qualified electrical professional.

Quantities refer to one assembled box. Reference designators are local to each board. The interface and power boards are revision 1.2, the lid LED board revision 1.1. The parts lists use the EasyEDA exports of 6 December 2026. Supplier links are examples. Check electrical ratings, pin assignments and mounting dimensions when selecting alternatives.

## Wiring materials and tools

- **5 V harness, power J4 to interface J1:** Use two prewired two-pin XH connectors, 2.50 mm pitch. Cut both leads to fit, solder +5 V to +5 V and ground to ground, insulate each joint separately and check continuity end to end before plugging in. [VUNIVERSUM two-pack, 15 cm, 24 AWG](https://www.amazon.de/dp/B07PHL7D8N)
- **Opener bus cable:** One six-core Hörmann system lead with one system plug per door. Choose the length to suit the installation. For two doors, the builder cut one double-ended 2 m cable in half, yielding two leads of about 1 m each with free ends for J2. [Tor7, item 637935](https://www.tor7.de/hoermann-systemleitung-mit-systemsteckern-6-adrig?number=637935)
- **Ferrules:** Crimp one ferrule onto each fine-stranded wire end entering a screw terminal. Select by actual conductor size and terminal specifications, including length and tightening torque. The builder used white E0508 (0.5 mm², 8 mm) on bus J2 and brown E7508 (0.75 mm², 8 mm) on mains J3. Collar colours refer to that assortment. For wires below 0.5 mm² obtain the corresponding smaller size. [Gorffy insulated ferrules, 0.5–10 mm²](https://www.amazon.de/dp/B0C4P4SNLM)
- **Ferrule crimper:** The self-adjusting PERSEUS square crimper covers 0.25–10 mm². If you already own a suitable tool, buy only the ferrules you need. A combined kit may cost less if buying both. [Crimper](https://www.amazon.de/dp/B0BD5FMG57) · [Kit with 1,800 ferrules](https://www.amazon.de/dp/B07R6T4H7W)

## ESP32 interface board

![ESP32 interface with DevKit and RS485 module](bilder/esp32-interface-3d.webp)

| Ref. | Qty | Part and purchasing notes |
|---|---:|---|
| U1 | 1 | ESP-WROOM-32 DevKit V1, USB-C and CP2102, **30 pins total (2 × 15)**. Check pinout and row spacing on alternatives. [Heemol three-pack used in the project](https://www.amazon.de/dp/B0DBDNPZBY) |
| U2 | 1 | HW-0519 automatic-direction TTL/RS485 module, operated at 3.3 V. Example supplier: Pawubai, pack of five. [Amazon B0H8S6CWQS](https://www.amazon.de/dp/B0H8S6CWQS). |
| U3 | 1 | AOI4185 P-channel MOSFET, through-hole TO-251A. [AOS C7214578](https://www.lcsc.com/product-detail/C7214578.html) |
| R1 | 1 | 10 kΩ axial, 1%, 0.25 W, 7.62 mm pitch. [Yageo MFR-25FBF52-10K](https://www.lcsc.com/product-detail/C1519255.html) |
| R2 | 1 | 2.2 kΩ series resistor for the blue LED, axial, 1%, 0.25 W, 7.62 mm pitch. [Yageo MFR-25FTE52-2K2](https://www.lcsc.com/product-detail/C172997.html) |
| R3 | 0 | 120 Ω across A+ and B−. Leave empty (DNP), although the rendering shows a resistor. The CSV groups R3 with R2 in error. Order one 2.2 kΩ resistor for this board. |
| C1 | 1 | 100 nF radial, 5.08 mm pitch. Suggested X7R, 50 V. Check 4.5 × 3.5 mm body and lead dimensions. [FH CT4-0805B104K500F3](https://www.lcsc.com/product-detail/C385200.html) |
| C2 | 1 | Frolyt E-KS3243, 100 µF / 25 V, ±20 %, radial, Ø 6.8 × 12.5 mm, 2.5 mm lead pitch. Observe polarity. Allow clearance for the larger body around the Ø 5 mm CAD outline (2.54 mm pitch). [Conrad 3046260](https://www.conrad.de/de/p/3046260.html) |
| J1 | 1 | Two-pin power input, schematic XH-2P-2.54. Export lists C9900003929. Check mating connector against sample. |
| J2 | 1 | Three-pin bus terminal, KF301-5.0-3P, pitch 5.00 mm. [KEFA C474882](https://www.lcsc.com/product-detail/C474882.html) |
| J3 | 1 | Two-pin LED connector, 2.54 mm. Pin 1 feeds blue LED1 anode via R2, pin 2 is ground. J3 is marked “LED bl” and connects to the blue ESP32 power indicator (LED1) in the lid. Export part is a female header. Match header type to cable. [C49661](https://www.lcsc.com/product-detail/C49661.html) |

For a removable 30-pin ESP32 (U1), use **two straight single-row female headers with 15 contacts each and a 2.54 mm pitch** per box. Ready-made 1×15 headers are available. Longer cuttable socket strips can also be trimmed to 15 usable contacts each. Trim breakaway male headers to the pin count of the corresponding connector. Check fit and alignment with the mating part before soldering. For U2, check the pitch of both rows on the module. [Example 1×15 socket strip](https://www.esto.de/detail/index/sArticle/3638/number/72829)

**Socket mounting the HW-0519 RS485 module (U2)**

1. **Pin headers on the module:** Insert the short ends of the pins through the holes in the RS485 module and solder them. The long ends point towards the interface board and plug into its sockets.
2. **Socket headers on the interface board:** Use two lengths of 2.54 mm socket strip. Keep all four adjacent contacts on the TTL side for VCC, TXD, RXD and GND. On the bus side, cut a five-position strip and pull out the metal contacts at positions 2 and 4. From A+ towards GND the sequence is **A+ · empty · B− · empty · GND**. The three remaining contacts are 5.08 mm apart.
3. Align the socket strips with the interface board markings and solder them in place. Plug the long ends of the module pins into their matching sockets.

**Test pads:** Use TP1 as ground. TP2 at C2 positive is the ESP32 supply after U3 (about 5 V). TP3 at RS485 VCC should read about 3.3 V. All three are exposed top-side pads.

## Power supply board

![Power board with mains terminal and empty fuse holder](bilder/netzteil-3d.webp)

| Ref. | Qty | Part and assembly notes |
|---|---:|---|
| U4 | 1 | Mean Well IRM-10-5, 5 V output. [C2857903](https://www.lcsc.com/product-detail/C2857903.html) |
| F1 | 1 holder + 1 fuse | ESKA 508.000 holder with fuse extractor. [Conrad 1367476](https://www.conrad.de/de/p/eska-508-000-508-000-sicherungshalter-mit-ausziehhilfe-passend-fuer-sicherungen-feinsicherung-5-x-20-mm-6-3-a-250-v-1-s-1367476.html). Obtain fuse separately. Board marking T 1 A, 250 V AC, 5 × 20 mm. Installed fuse: [FSP 119.000](https://www.fsp-pueschel.de/seiten/feinsich/119000v.html), ceramic, high breaking capacity H (1,500 A), IEC 60127-2 sheet 5. Example with matching ratings: ESKA 522.717, pack of ten. [Conrad 524358](https://www.conrad.de/de/p/eska-522-717-522717-feinsicherung-o-x-l-5-mm-x-20-mm-1-a-250-v-traege-t-inhalt-10-st-524358.html). Rendering shows the empty holder. |
| R1 | 1 | 2.2 kΩ for green LED, previously R20. Same axial type as interface R2. |
| C3 / C4 | 1 each | C3: 100 µF polarised, observe +, same dimensions as interface C2. C4: 100 nF, same specification as interface C1. |
| J3 | 1 | Phoenix Contact MKDS 1,5/3-5,08, three positions, 5.08 mm pitch. Clip the centre solder pin before insertion. Fit the outer pins at N and L as marked on the two-pad footprint. [Conrad 743464](https://www.conrad.de/de/p/743464.html) · [Manufacturer drawing, 1715734](https://www.phoenixcontact.com/de-de/produkte/leiterplattenklemme-mkds-15-3-508-1715734) |
| J4 | 1 | 5 V output, straight two-pin JST XH header, 2.50 mm pitch, article marking 800359. [Conrad 741161](https://www.conrad.de/de/p/741161.html) |
| J5 | 1 | Four-pin header, 2.54 mm. Pin 3 green LED−, pin 4 +5 V. Pins 1 and 2 unused. [XYECONN C54110161](https://www.lcsc.com/product-detail/C54110161.html) |

## Lid indicator board

![Blue and green LEDs installed, two spare footprints empty](bilder/led-anzeige-3d.webp)

| Ref. | Qty | Part and function |
|---|---:|---|
| LED1 | 1 | Blue 5 mm through-hole LED, ESP32 supply indicator. |
| LED2 | 1 | Green 5 mm through-hole LED, power supply indicator. CAD entry: Everlight 333-2SYGD/S530-E2, LCSC C88163. |
| LED3 / LED4 | 0 | Reserved for future functions. Leave both empty even though the export counts them. |
| J1 | 1 | Six-pin header, 2.54 mm PCB pitch. |

One blue and one green LED per lid were taken from this [Eclipzion 5 mm assortment](https://www.amazon.de/dp/B0HL7P6VS1).

## Enclosure hardware

| Item | Qty | Selection and installation |
|---|---:|---|
| Black plastic clips for 5 mm LEDs | 2 | One per populated LED. Lid holes Ø 7.8 mm. Check mounting diameter for alternatives. [Lyeteung 5 mm plastic A, example pack of 150](https://www.amazon.de/dp/B0B74CZSF5) |
| M3 × 5 mm brass inserts | 14 | Four for each main board, four for lid screws in the base and two for the LED board in the lid. STEP sockets Ø 5.0 mm, depth 5.0 mm at boards and 5.2 mm for lid screws. Match the insert manufacturer's recommended bore to the print. |
| Cable glands | 2 | One each for mains and bus. Base holes Ø 16.2 mm. Example Hensel AKM 16, M16 × 1.5, for round cables Ø 5–10 mm. Use a sealing insert matching the flat bus cable. [Manufacturer](https://www.hensel-electric.de/de-de/produkt/24164/AKM-16) |
| Solid EPDM cord | 1 ring | Ø 3 mm, approx. 60 Shore A. Fit to the groove between lid and base and cut to length. [HSF, example 10 m pack](https://www.amazon.de/dp/B07KN5Z585) |
| EPDM adhesive | 1 joint | Bond the two cut faces into a closed ring. [PROCREA rubber and EPDM gel](https://www.amazon.de/dp/B0GQZPLNKB) |
