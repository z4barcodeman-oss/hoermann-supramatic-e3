# Gehäuse der Garagentorbox

[English](README_EN.md)

| Bauteil | Für den Slicer | Zur Bearbeitung im CAD | Außenmaße einschließlich Überständen |
|---|---|---|---|
| Deckel | [STL](Gehaeuse_Deckel.stl) | [STEP](Gehaeuse_Deckel.step) | 240 × 102 × 25 mm |
| Unterteil | [STL](Gehaeuse_Unterteil.stl) | [STEP](Gehaeuse_Unterteil.step) | 240 × 142 × 40 mm |

**Deckel von innen**

![Zwei Öffnungen für die LED-Fassungen und zwei Befestigungsdome für die Anzeigeplatine](../bilder/gehaeuse-deckel.webp)

**Unterteil von innen**

![Aufnahmen für Netzteil- und Interfaceplatine, umlaufende Dichtungsnut und seitliche Kabeldurchführungen](../bilder/gehaeuse-unterteil.webp)

**Dichtung im Unterteil**

![Schwarze EPDM-Rundschnur in der umlaufenden Nut des Unterteils](../bilder/gehaeuse-dichtung.webp)

Die [Dichtungsschnur als STEP-Körper](Dichtungsschnur_3mm.step) liegt im selben Koordinatensystem wie das Unterteil. Bei offenem Deckel steht die Rundschnur (Ø 3 mm) im Modell 0,7 mm über den Gehäuserand.

**Einbaulage der Platinen**

![Beide Platinen im offenen Gehäuseunterteil](../bilder/gehaeuse-platinen-einbaulage.webp)

In dieser Draufsicht sitzt links die Netzteilplatine und rechts die ESP32-Interfaceplatine. Die Ansicht zeigt die unbestückten Platinen, damit ihre Ausrichtung zu den Kabeldurchführungen erkennbar ist.

Der Deckel hat zwei Öffnungen mit Ø 7,8 mm für die Fassungen von LED1 (blau) und LED2 (grün). LED3 und LED4 sind Reserveplätze auf der Anzeigeplatine.

Die STL-Dateien in Millimetern mit 100 % Skalierung importieren. Die Maße in der Tabelle geben die gesamte Ausdehnung des jeweiligen STL-Modells an. Beim Unterteil zählen die Befestigungslaschen mit.

Das Projektgehäuse wurde im MJF-Verfahren gefertigt. Die Passung bei FDM-Druck ist noch offen. Für einen Probedruck lassen sich die Aufnahmen für Gewindeeinsätze und LED-Fassungen im Slicer als kleine Ausschnitte drucken. Vor der Bestückung den Sitz des Deckels auf dem Unterteil prüfen.

Für die Montage sind 14 Messing-Gewindeeinsätze M3 × 5 mm und zwei Kabelverschraubungen vorgesehen. Die Verteilung der Einsätze und die Maße der Aufnahmen stehen in der [Stückliste für das Gehäusezubehör](../BESTUECKUNG.md#gehäusezubehör).
