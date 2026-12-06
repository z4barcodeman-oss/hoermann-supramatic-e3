# Bestückung pro Garagentorbox

Arbeitsstand für Revision 1.2 von Interface- und Netzteilplatine. Werte und Bezeichnungen beziehen sich jeweils auf die angegebene Platine. Für die Bestellung sind bei Bauteilen ohne genaue Typangabe Gehäuse, Rastermaß und Nennwerte noch mit der EasyEDA-Stückliste abzugleichen.

## ESP32-Interfaceplatine

| Position | Stück | Bestückung |
|---|---:|---|
| U1 | 1 | ESP32 DevKit V1, 30 Pins, Ausführung mit USB-C |
| U2 | 1 | RS485-TTL-Modul HW-0519 mit automatischer Richtungsumschaltung, im Aufbau an 3,3 V betrieben |
| U3 | 1 | P-Kanal-MOSFET AOI4185 |
| R1 | 1 | 10 kΩ |
| R2 | 1 | 2,2 kΩ, Vorwiderstand der blauen LED |
| R3 | 0 | 120 Ω zwischen A+ und B−, DNP. Platz bei der erprobten Bestückung frei lassen. |
| C1 | 1 | 100 nF |
| C2 | 1 | 100 µF, gepolt. Plusmarkierung beachten. |
| J1 | 1 | Zweipoliger Versorgungsanschluss, im Plan XH-2P-2.54 |
| J2 | 1 | Dreipolige Busklemme, im Plan KF301-5.0-3P |
| J3 | 1 | Zweipoliger LED-Anschluss, Raster 2,54 mm. Pin 1 führt über R2 zur Anode der blauen LED, Pin 2 ist GND. |

Bei steckbarer Montage von U1 und U2 kommen passende Buchsenleisten hinzu. Stiftabstand und Reihenabstand mit den tatsächlich verwendeten Modulen vergleichen.

### Messpunkte

| Messung | Sollwert | Messstelle |
|---|---|---|
| TP2 gegen TP1 | etwa 5 V | Versorgung des ESP32 hinter U3, am Pluspol von C2 |
| TP3 gegen TP1 | etwa 3,3 V | Versorgung am VCC-Pin des RS485-Moduls |
 
TP1 ist der gemeinsame Massebezug. Die Messpunkte sind blanke Pads auf der Oberseite.

## Netzteilplatine

| Position | Stück | Bestückung laut Layout Rev. 1.2 |
|---|---:|---|
| U4 | 1 | Mean Well IRM-10-5, Ausgang 5 V |
| F1 | 1 + 1 | Halter ESKA 508.000 und Sicherung. Platinenaufdruck: T 1 A / 250 V AC, 5 × 20 mm. |
| R1 | 1 | 2,2 kΩ für die grüne LED, auf früheren Unterlagen als R20 bezeichnet |
| C3 | 1 | 100 µF, gepolt |
| C4 | 1 | 100 nF |
| J3 | 1 | Dreipolige Netzklemme, mittlere Position frei |
| J4 | 1 | Zweipoliger 5-V-Ausgang |
| J5 | 1 | Vierpoliger LED-Anschluss. Pin 3 ist LED− für Grün, Pin 4 ist +5 V. Pins 1 und 2 sind frei. |

## Anzeigeplatine im Deckel

Für diese Ausführung werden eine blaue LED für die ESP-Versorgung, eine grüne LED für die Netzteilversorgung und der sechspolige Anschluss verwendet. Die gelbe und rote Anzeige waren für eine frühere Spannungsüberwachung vorgesehen. Die endgültigen LED-Bestelltypen und die mechanischen Teile sind noch mit der Bestückungsliste abzugleichen.
