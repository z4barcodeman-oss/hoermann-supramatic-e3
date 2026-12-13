# Hörmann SupraMatic E3 mit Home Assistant bedienen

[English](README_EN.md)

> **Nachbau, Inbetriebnahme und Betrieb erfolgen auf eigene Gefahr.** Ich kann keinen persönlichen technischen Support für den Nachbau oder die Fehlersuche zusagen.
>
> **Voraussetzungen für den Nachbau.** Dieses Projekt richtet sich an Personen mit praktischer Erfahrung in der Elektronik. Wer die Box nachbaut, sollte einen Verdrahtungsplan lesen, bedrahtete Bauteile löten, Pinbelegungen und Polarität prüfen und Fehler auf der Kleinspannungsseite mit dem Multimeter eingrenzen können. Arbeiten am 230-V-Netzteil setzen die Qualifikation als Elektrofachkraft voraus.

Mit einer ESP32-Box pro Tor lässt sich der SupraMatic E3 über Home Assistant öffnen, stoppen und schließen. Taster und Handsender lassen sich weiterhin verwenden. Der Aufbau läuft an zwei Sektionaltoren mit SupraMatic E3.

## Was das Dashboard zeigt

Für jedes Tor gibt es eine eigene Bedienung und Diagnose. Die Endlagen werden als Text und mit zwei Anzeigen dargestellt: Grün steht für geschlossen, Rot für offen. Die Busdiagnose zeigt, ob die Box ein gültiges Telegramm empfangen hat. Das ist bei der Inbetriebnahme wichtig: Ein ESP32 kann bereits im WLAN erreichbar sein, während der Antrieb noch keine Daten liefert.

Bleibt das Tor fünf Minuten offen, sendet Home Assistant eine Meldung mit dem Namen des Tors an das eingerichtete Smartphone. Das Schließen erfolgt manuell. Für ein zweites Tor lässt sich die Benachrichtigung separat einrichten. Sie kann an dasselbe Smartphone oder an weitere Geräte gehen. In der erprobten Installation ist die App auch unterwegs über Nabu Casa erreichbar.

## Aufbau pro Tor

- Eine Netzteilplatine versorgt die Box mit 5 V.
- Eine Interfaceplatine trägt den ESP32 und das RS485-Modul für den Anschluss an den Antrieb.
- Eine LED-Platine im Deckel zeigt den Versorgungszustand an.

**Platinenbezug:** Alle drei unbestückten Leiterplatten (Netzteil, ESP32-Interface und LED-Anzeige) sind auf Anfrage bei Mario Andres erhältlich. Für Verfügbarkeit und Versand schreib mir an [z4_barcodeman@me.com](mailto:z4_barcodeman@me.com). Die Stückliste enthält die Bauteile für die Selbstbestückung.

Die folgenden Unterlagen beschreiben die überarbeitete Beschriftung der Netzteil- und Interfaceplatine in Revision 1.2. Die im Gerber-Viewer kontrollierten Messpads der Interfaceplatine gehören zu dieser Revision.

[Stückliste und Bestückungshinweise](BESTUECKUNG.md)

[Gehäuse für den 3D-Druck (STL und STEP)](gehaeuse/)

[Verdrahtungsplan (Deutsch, PDF)](dokumentation/Hoermann_Box_Wiring_DE.pdf) · [English PDF](dokumentation/Hoermann_Box_Wiring_EN.pdf)

[Hörmann-Busbelegung (Deutsch, PDF)](dokumentation/Hoermann_UAP_Bus_Pinout_DE.pdf) · [English PDF](dokumentation/Hoermann_UAP_Bus_Pinout_EN.pdf)

Auf der Interfaceplatine Rev. 1.2 führt J3/1 LED+ und J3/2 LED−.

**Vor dem ersten Bustest den Hinweis zu Fehler 4 in der [Inbetriebnahme](dokumentation/INBETRIEBNAHME.md) lesen.**

## ESPHome

[Kurzanleitung zur Inbetriebnahme eines Tors](dokumentation/INBETRIEBNAHME.md)

[Englische Gerätekonfiguration für ein Tor](esphome/garage-door.yaml). Die Vorlage basiert auf der Konfiguration der laufenden Box. Für einen neuen ESP32 die vier Einträge `wifi_ssid`, `wifi_password`, `garage_api_key` und `garage_fallback_password` in der lokalen ESPHome-`secrets.yaml` hinterlegen. Für den API-Schlüssel einen eigenen, Base64-kodierten 32-Byte-Schlüssel verwenden. Bei einer zweiten Box Gerätenamen, Anzeigenamen und Hotspot-Namen anpassen und eigene Geräteschlüssel verwenden.

Nach dem Einbinden in Home Assistant zuerst **ESP32 Connection**, dann **Valid Bus Telegram** prüfen. Letzteres zeigt, ob die Box ein gültiges Telegramm vom Antrieb empfangen hat. Anschließend **Door Status** mit der tatsächlichen Torstellung vergleichen.

## Software-Lizenz und Urheberhinweise

Die ESPHome-Vorlage bindet die externen Komponenten `uapbridge` und `uapbridge_esp` aus [14yannick/hoermann_door](https://github.com/14yannick/hoermann_door) ein. Das Fremdprojekt steht unter der MIT-Lizenz (Copyright (c) 2021 stephan192). Der [vollständige Original-Lizenztext](licenses/hoermann_door-MIT.txt) ist hier hinterlegt. Bei Weitergabe des Fremdcodes oder entsprechender Firmware sind die einschlägigen Lizenz- und Urheberhinweise mitzugeben.

Diese MIT-Lizenz bezieht sich auf die genannten Fremdkomponenten, nicht pauschal auf die eigenen Hardwareentwürfe, Leiterplatten, Gehäusedateien oder Dokumentationen dieses Projekts. Für diese wird durch diesen Hinweis keine zusätzliche Lizenz erteilt.
