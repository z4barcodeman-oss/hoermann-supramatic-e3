# Bestückung pro Garagentorbox

[English](ASSEMBLY_EN.md)

> **Voraussetzungen für den Nachbau.** Dieses Projekt richtet sich an Personen mit praktischer Erfahrung in der Elektronik. Wer die Box nachbaut, sollte einen Verdrahtungsplan lesen, bedrahtete Bauteile löten, Pinbelegungen und Polarität prüfen und Fehler auf der Kleinspannungsseite mit dem Multimeter eingrenzen können. Arbeiten am 230-V-Netzteil setzen die Qualifikation als Elektrofachkraft voraus.

Arbeitsstand für Revision 1.2 von Interface- und Netzteilplatine. Werte und Bezeichnungen beziehen sich jeweils auf die angegebene Platine. Grundlage sind die beiden EasyEDA-PCB-Exporte vom 06.12.2026. Die Mengen geben die bestückten Teile pro Box an.

**Die Bezugsquellen sind Beispiele.** Die Liste enthält Bezugsquellen aus dem Projekt und ergänzend recherchierte Artikel. Wer die Box nachbaut, entscheidet selbst, welches passende Bauteil er bei welchem Anbieter kauft. Bei Alternativen bitte die elektrischen Daten, das Anschlussbild und die Einbaumaße mit der jeweiligen Position vergleichen.

## Anschlussmaterial pro Garagentorbox

| Material | Bedarf | Auswahl |
|---|---|---|
| 5-V-Verbindung von Netzteil J4 zu Interface J1 | 2 konfektionierte Kabelenden für 1 Verbindung | Zweipolig, XH, Raster 2,50 mm. Beide Leitungen auf Einbaulänge kürzen, +5 V mit +5 V und GND mit GND verlöten und die beiden Lötstellen einzeln isolieren. Vor dem Einstecken die Zuordnung an beiden Steckern auf Durchgang prüfen. [VUNIVERSUM, 2er-Set mit 15-cm-Leitungen, 24 AWG](https://www.amazon.de/dp/B07PHL7D8N) |
| Hörmann-Systemleitung, 6-adrig, mit Systemstecker | 1 Leitungsabschnitt mit einem Systemstecker pro Tor | Länge passend zum Leitungsweg zwischen Antrieb und Box wählen. Bezugsbeispiel für die beidseitig konfektionierte 2-m-Ausführung: [Tor7, Art.-Nr. 637935](https://www.tor7.de/hoermann-systemleitung-mit-systemsteckern-6-adrig?number=637935). |
| Aderendhülsen | 1 pro feindrähtigem Leiterende an einer Schraubklemme | Hülse passend zum Leiterquerschnitt und zur jeweiligen Klemme auswählen. Empfohlenes Sortiment für den Einstieg: [Gorffy, 1.300 isolierte Aderendhülsen für 0,5–10 mm²](https://www.amazon.de/dp/B0C4P4SNLM). Für Adern unter 0,5 mm² passende kleinere Hülsen separat auswählen. |

**Beispiel aus dem Aufbau mit zwei Toren:** Eine 2-m-Systemleitung wurde in der Mitte geteilt. So entstanden zwei etwa 1 m lange Anschlussleitungen mit jeweils einem Systemstecker am Antrieb und einem offenen Ende für die Busklemme J2 der Interfaceplatine.

Im Projektaufbau wurden folgende Hülsen verwendet. Die Kappenfarben beziehen sich auf das verwendete Sortiment.

| Anschluss | Hülsentyp | Nennquerschnitt der Hülse | Metallhülsenlänge | Kappenfarbe laut Erbauer |
|---|---|---:|---:|---|
| Busleitung an J2 der Interfaceplatine | E0508 | 0,5 mm² | 8 mm | Weiß |
| 230-V-Netzleitung an J3 der Netzteilplatine | E7508 | 0,75 mm² | 8 mm | Grau |

Beim Nachbau die Hülse nach dem tatsächlichen Aderquerschnitt und den Angaben der Schraubklemme auswählen. Die Kappenfarbe kann je nach Sortiment abweichen.

**Werkzeug für Aderendhülsen:** Eine Crimpzange für die verwendeten Hülsenquerschnitte wird für die Montage benötigt. Wer keine passende Zange besitzt, kann beispielsweise die [BAURIX PERSEUS](https://www.amazon.de/dp/B0BD5FMG57) verwenden. Sie ist selbsteinstellend und hat eine Vierkantpressung für 0,25–10 mm². Der Bereich umfasst die hier verwendeten Hülsen mit 0,5 und 0,75 mm².

Wer bereits eine passende Crimpzange besitzt, braucht nur die fehlenden Hülsengrößen zu beschaffen. Wer beides neu anschafft, kann mit einem Kombiset gegenüber dem Einzelkauf sparen. Ein Beispiel ist das [BAURIX-PERSEUS-Set mit Vierkant-Crimpzange und 1.800 Aderendhülsen](https://www.amazon.de/dp/B07R6T4H7W).

**Montagehinweis:** An allen Schraubklemmverbindungen dieser Box die feindrähtigen Leiterenden vor dem Einsetzen mit passenden Aderendhülsen vercrimpen. Für Hülsenlänge, zulässigen Querschnitt und Anzugsmoment gelten die Angaben des jeweiligen Klemmenherstellers.

## ESP32-Interfaceplatine

![ESP32-Interface Rev. 1.2 mit aufgestecktem ESP32 und RS485-Modul](bilder/esp32-interface-3d.webp)

Der rechts neben dem RS485-Modul dargestellte Widerstand R3 (120 Ω, DNP) bleibt beim erprobten Aufbau frei. J3 („LED bl“) führt zur blauen LED1 im Deckel. Sie zeigt die Versorgung des ESP32 an.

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

Für die steckbare Montage des 30-poligen ESP32 (U1) pro Box **zwei gerade, einreihige Buchsenleisten mit je 15 Kontakten im Raster 2,54 mm** beschaffen. Fertige 1×15-Leisten sind erhältlich. Vorhandene längere, teilbare Buchsenleisten lassen sich ebenfalls auf je 15 nutzbare Kontakte kürzen. Das gilt auch für teilbare Stiftleisten: auf die Kontaktzahl des jeweiligen Anschlusses kürzen. Vor dem Einlöten Sitz und Ausrichtung am Gegenstück prüfen. Bei U2 das Raster beider Anschlussreihen am Modul prüfen. [Bezugsbeispiel für 1×15](https://www.esto.de/detail/index/sArticle/3638/number/72829)

**RS485-Modul HW-0519 (U2) steckbar montieren**

1. **Stiftleisten am Modul:** Die kurzen Stiftenden durch die Lötaugen des RS485-Moduls stecken und verlöten. Die langen Enden zeigen zur Interfaceplatine und dienen als Steckkontakte.
2. **Buchsenleisten auf der Interfaceplatine:** Zwei Abschnitte einer 2,54-mm-Buchsenleiste verwenden. Auf der TTL-Seite bleiben alle vier Kontakte für VCC, TXD, RXD und GND erhalten. Auf der Busseite einen Abschnitt mit fünf Positionen ablängen und die Metallkontakte an Position 2 und 4 herausziehen. In Richtung von A+ nach GND ergibt sich die Folge **A+ · frei · B− · frei · GND**. Die drei belegten Kontakte haben damit 5,08 mm Abstand.
3. Die Buchsenleisten am Platinenaufdruck ausrichten und einlöten. Das Modul mit den langen Stiftenden in die zugehörigen Buchsen stecken.

### Messpunkte

| Messung | Sollwert | Messstelle |
|---|---|---|
| TP2 gegen TP1 | etwa 5 V | Versorgung des ESP32 hinter U3, am Pluspol von C2 |
| TP3 gegen TP1 | etwa 3,3 V | Versorgung am VCC-Pin des RS485-Moduls |
 
TP1 ist der gemeinsame Massebezug. Die Messpunkte sind blanke Pads auf der Oberseite.

## Netzteilplatine

![Netzteilplatine Rev. 1.2 mit Netzteilmodul, Netzklemme J3 und Sicherungshalter F1](bilder/netzteil-3d.webp)

Die Ansicht zeigt F1 als leeren Halter. Zur Bestückung gehört der in der Tabelle aufgeführte Sicherungseinsatz.

| Position | Stück | Bestückung laut Layout Rev. 1.2 |
|---|---:|---|
| U4 | 1 | Mean Well IRM-10-5, Ausgang 5 V |
| F1 | 1 + 1 | Halter ESKA 508.000 und Sicherung. Platinenaufdruck: T 1 A / 250 V AC, 5 × 20 mm. |
| R1 | 1 | 2,2 kΩ für die grüne LED, auf früheren Unterlagen als R20 bezeichnet |
| C3 | 1 | 100 µF, gepolt |
| C4 | 1 | 100 nF |
| J3 | 1 | Dreipolige Netzklemme. **Vor dem Einsetzen den mittleren Lötstift der Klemme abknipsen.** Die beiden äußeren Lötstifte gemäß Platinenaufdruck an N und L einlöten. |
| J4 | 1 | Zweipoliger 5-V-Ausgang |
| J5 | 1 | Vierpoliger LED-Anschluss. Pin 3 ist LED− für Grün, Pin 4 ist +5 V. Pins 1 und 2 sind frei. |

## Beschaffung für Revision 1.2

Die LCSC-Links führen zum jeweiligen Typ. Neu recherchierte Typen sind Bestückungsvorschläge. Die tatsächlich eingesetzten Module und Steckverbinder dienen als mechanische Referenz.

| Platine und Position | Ausführung | Bezug oder Prüfstand |
|---|---|---|
| Interface R1 | 10 kΩ, axial, 1 %, 0,25 W, Raster 7,62 mm | Yageo MFR-25FBF52-10K · [C1519255](https://www.lcsc.com/product-detail/C1519255.html) |
| Interface R2 und Netzteil R1 | Je 1 × 2,2 kΩ, axial, 1 %, 0,25 W, Raster 7,62 mm | Yageo MFR-25FTE52-2K2 · [C172997](https://www.lcsc.com/product-detail/C172997.html) |
| Interface R3 | 120 Ω, DNP, Bestellmenge 0 | Der CSV-Export fasst R3 und R2 unter 2,2 kΩ zusammen. Für die Interfaceplatine wird ein einziger 2,2-kΩ-Widerstand benötigt. |
| Interface C1 und Netzteil C4 | Je 100 nF, radial, Raster 5,08 mm | Vorschlag FH CT4-0805B104K500F3, X7R, 50 V · [C385200](https://www.lcsc.com/product-detail/C385200.html). Footprintkörper 4,5 × 3,5 mm und Drahtmaß vor Bestellung abgleichen. |
| Interface C2 und Netzteil C3 | Je 1 × Frolyt E-KS3243, 100 µF / 25 V, radial, ±20 %, Ø 6,8 × 12,5 mm, Raster 2,5 mm | Der CAD-Umriss zeigt Ø 5 mm bei Raster 2,54 mm. Für den größeren Körper den Freiraum zu Nachbarbauteilen beachten. [Conrad 3046260](https://www.conrad.de/de/p/3046260.html) |
| Interface U1 | ESP-WROOM-32-Entwicklungsboard mit USB-C und CP2102, **30 Pins insgesamt (2 × 15)** | Ein Board pro Box. Bei anderen Anbietern Pinbelegung und Abstand der beiden Stiftreihen mit der Interfaceplatine abgleichen. [Heemol, verwendetes 3er-Set](https://www.amazon.de/dp/B0DBDNPZBY) |
| Interface U2 | RS485-Modul HW-0519 | Bezugsbeispiel: Pawubai, 5er-Pack. [Amazon B0H8S6CWQS](https://www.amazon.de/dp/B0H8S6CWQS) |
| Interface U3 | AOI4185, TO-251A, bedrahtet | AOS · [C7214578](https://www.lcsc.com/product-detail/C7214578.html) |
| Interface J1 | Zweipoliger XH-Anschluss | CSV nennt C9900003929. Bauform und Gegenstecker am Muster prüfen. |
| Interface J2 | KF301-5.0-3P, Raster 5,00 mm | KEFA · [C474882](https://www.lcsc.com/product-detail/C474882.html) |
| Interface J3 | LED-Anschluss, 1 × 2, Raster 2,54 mm | [C49661](https://www.lcsc.com/product-detail/C49661.html) aus dem Export ist eine Buchsenleiste. Stift- oder Buchsenausführung passend zum LED-Kabel bestätigen. |
| Netzteil U4 | IRM-10-5 | Mean Well · [C2857903](https://www.lcsc.com/product-detail/C2857903.html) |
| Netzteil F1, Halter | ESKA 508.000 für 5 × 20 mm | Mit Ausziehhilfe. [Conrad 1367476](https://www.conrad.de/de/p/eska-508-000-508-000-sicherungshalter-mit-ausziehhilfe-passend-fuer-sicherungen-feinsicherung-5-x-20-mm-6-3-a-250-v-1-s-1367476.html) |
| Netzteil F1, Einsatz | 1 × T 1 A, 250 V AC, 5 × 20 mm gemäß Aufdruck | Verwendet: [FSP 119.000](https://www.fsp-pueschel.de/seiten/feinsich/119000v.html), Keramik, hohes Ausschaltvermögen H (1.500 A), IEC 60127-2 Blatt 5. Bezugsbeispiel mit denselben Nenndaten: ESKA 522.717, 10 Stück. [Conrad 524358](https://www.conrad.de/de/p/eska-522-717-522717-feinsicherung-o-x-l-5-mm-x-20-mm-1-a-250-v-traege-t-inhalt-10-st-524358.html) |
| Netzteil J3 | Phoenix Contact MKDS 1,5/3-5,08, dreipolig, Raster 5,08 mm. Äußere Klemmen für L und N, Mitte elektrisch frei. | Hersteller-Nr. **1715734**, [Conrad 743464](https://www.conrad.de/de/p/743464.html). Der Footprint `2PAD` nimmt die beiden äußeren Lötstifte auf. [Herstellerzeichnung und Daten](https://www.phoenixcontact.com/de-de/produkte/leiterplattenklemme-mkds-15-3-508-1715734) |
| Netzteil J4 | JST XH, gerade Stiftleiste, 2-polig, Raster 2,50 mm, für den 5-V-Ausgang | [Conrad 741161](https://www.conrad.de/de/p/741161.html), Artikelkennzeichnung 800359. |
| Netzteil J5 | Stiftleiste, 1 × 4, Raster 2,54 mm | XYECONN · [C54110161](https://www.lcsc.com/product-detail/C54110161.html) |

## Anzeigeplatine im Deckel

![LED-Anzeige Rev. 1.1 mit blauer und grüner LED sowie zwei freien Reserveplätzen](bilder/led-anzeige-3d.webp)

LED1 (blau) und LED2 (grün) werden bestückt. Die beiden rechten Plätze LED3 und LED4 bleiben für spätere Funktionen frei.

**Von den vier LED-Plätzen nur LED1 und LED2 bestücken. LED3 und LED4 bleiben für spätere Funktionen frei.**

| Position | Stück pro Box | Bauteil und Funktion |
|---|---:|---|
| LED1 | 1 | Blau, 5 mm, bedrahtet. Zeigt die Versorgung des ESP32 an. Bezugsbeispiel für LED1 und LED2 siehe unten. |
| LED2 | 1 | Grün, 5 mm, bedrahtet. Zeigt die Netzteilversorgung an. Laut EasyEDA-Export Everlight 333-2SYGD/S530-E2, LCSC C88163. |
| LED3 | 0 | Reserveplatz für eine spätere Funktion, DNP. |
| LED4 | 0 | Reserveplatz für eine spätere Funktion, DNP. |
| J1 | 1 | Sechspoliger Anschluss, Leiterplattenraster 2,54 mm laut Footprint. |

Im Aufbau stammen LED1 und LED2 aus dem [Eclipzion-Sortiment mit bedrahteten 5-mm-Rundkopf-LEDs](https://www.amazon.de/dp/B0HL7P6VS1). Pro Box werden eine blaue und eine grüne LED benötigt.

Für die Bestellung gelten die Stückzahlen dieser Tabelle. Der EasyEDA-Export zählt auch die beiden Reserveplätze mit.

## Gehäusezubehör

| Teil | Stück pro Box | Auswahl und Einbau |
|---|---:|---|
| LED-Einbauclip aus Kunststoff, schwarz, für Ø 5 mm LEDs | 2 | Je ein Halter für LED1 (blau) und LED2 (grün). Deckelbohrung je Ø 7,8 mm. Im Aufbau verwendet: [Lyeteung, Variante „5 mm Kunststoff – A“](https://www.amazon.de/dp/B0B74CZSF5). Die 150er-Packung dient als Größenbeispiel. Bei anderen Haltern auf das passende Einbaumaß achten. |
| Messing-Gewindeeinsatz zum Einpressen, M3 × 5 mm | 14 | 4 je Netzteil- und Interfaceplatine, 4 für die Deckelschrauben im Unterteil, 2 für die LED-Platine im Deckel. Alle Aufnahmen haben im STEP-Modell Ø 5,0 mm. Tiefe an den Platinen 5,0 mm, an den Deckelschrauben 5,2 mm. Hersteller und Bezugsquelle frei wählen. Die empfohlene Aufnahmebohrung des Einsatzes mit dem gedruckten Teil abgleichen. |
| Kabelverschraubung für Netz- und Busleitung | 2 | Je eine pro Leitung. Beide Durchführungen im Unterteil haben Ø 16,2 mm. Beispiel: Hensel AKM 16, M16 × 1,5, für runde Leitungen von Ø 5–10 mm. Bei der flachen Busleitung einen zur Kabelkontur passenden Dichteinsatz wählen. Gleichwertige Ausführungen und Bezugsquelle frei wählbar. [Herstellerangaben](https://www.hensel-electric.de/de-de/produkt/24164/AKM-16) |
| EPDM-Vollgummi-Rundschnur, Ø 3 mm, ca. 60 Shore A | 1 Ring | Rundschnur in die Nut zwischen Deckel und Unterteil einlegen und auf die Länge des Nutverlaufs zuschneiden. [HSF, Rundschnur als Meterware, 10-m-Packung](https://www.amazon.de/dp/B07KN5Z585) |
| Klebstoff für EPDM | Für 1 Stoßstelle | Die beiden Schnittflächen der Rundschnur mit dem Gel zu einem geschlossenen Ring verkleben. [PROCREA Sekundenkleber-Gel „Gummi & EPDM“](https://www.amazon.de/dp/B0GQZPLNKB) |
