# Eine SupraMatic-E3-Box in Betrieb nehmen

[English](COMMISSIONING_EN.md)

> **Voraussetzungen für den Nachbau.** Dieses Projekt richtet sich an Personen mit praktischer Erfahrung in der Elektronik. Wer die Box nachbaut, sollte einen Verdrahtungsplan lesen, bedrahtete Bauteile löten, Pinbelegungen und Polarität prüfen und Fehler auf der Kleinspannungsseite mit dem Multimeter eingrenzen können. Arbeiten am 230-V-Netzteil setzen die Qualifikation als Elektrofachkraft voraus.

**Nachbau und Inbetriebnahme erfolgen in eigener Verantwortung. Als Autor übernehme ich keine Garantie für die Funktion des jeweiligen Nachbaus.**

Diese Anleitung führt vom neuen ESP32 bis zur ersten Bedienung in Home Assistant. Sie bezieht sich auf das USB-C-DevKit mit insgesamt 30 Pins (2 × 15), das RS485-Modul HW-0519 und die englischen Entitätsnamen der [ESPHome-Vorlage](../esphome/garage-door.yaml).

**Vor dem Bustest:** Buskabel nur bei spannungsfreiem Antrieb und spannungsfreier Box stecken oder abziehen. Beim Abziehen während eines Tests zeigte der Antrieb „4“ an und ließ sich anschließend nicht mehr bedienen. Die Ursache wurde nicht eindeutig festgestellt.

**Falls der Antrieb „4“ anzeigt oder auf den örtlichen Taster nicht reagiert:** Fahrversuche beenden. Antrieb und Box spannungsfrei schalten. Steckersitz, die drei benutzten Busadern und die Einzelisolierung der freien Adern anhand der Busbelegung prüfen. Beim dokumentierten Aufbau funktionierte der Antrieb nach ordnungsgemäßer Wiederverdrahtung wieder. Bleibt die Störung bestehen, die Anzeige anhand der Anleitung des konkreten Antriebs prüfen und den Hörmann-Fachbetrieb hinzuziehen. Bis zur Klärung keine weiteren Fahrbefehle senden.

## 1. ESP32 am Arbeitsplatz programmieren

1. Das einzelne DevKit vor dem Einsetzen in die Interfaceplatine über ein USB-Datenkabel anschließen.
2. Im ESPHome Device Builder ein neues Gerät anlegen. Im YAML-Editor den erzeugten Inhalt durch die vollständige Projektvorlage ersetzen. Für ein einzelnes Tor passen die Vorgaben `garage-door-1` und `Garage Door 1`.
3. In der lokalen ESPHome-Datei `secrets.yaml` die vier von der Vorlage verwendeten Einträge hinterlegen. `wifi_ssid` und `wifi_password` gehören zum eigenen WLAN. `garage_api_key` ist der eigene Base64-kodierte 32-Byte-Schlüssel für Home Assistant. `garage_fallback_password` ist ein eigenes Passwort für den Ersatz-Hotspot. [API-Schlüssel erzeugen](https://esphome.io/components/api/#configuration-variables)
4. Speichern, validieren und über **Install** die Erstinstallation per USB ausführen. Im Protokoll prüfen, ob der ESP32 das WLAN erreicht und eine IP-Adresse erhält. Diese Adresse für den nächsten Schritt bereithalten. [ESPHome-Einstieg](https://esphome.io/install/getting-started/)

## 2. In Home Assistant einbinden

Unter **Einstellungen → Geräte & Dienste** das entdeckte ESPHome-Gerät konfigurieren. Falls es dort fehlt, **Integration hinzufügen → ESPHome** wählen und die IP-Adresse eingeben. Bei der Schlüsselabfrage den Wert von `garage_api_key` einfügen. Auf der Geräteseite sollten **ESP32 Connection** und **Wi-Fi Signal Strength** verfügbar sein. Der Bustest folgt nach dem Einbau. [ESPHome-Integration](https://www.home-assistant.io/integrations/esphome/)

## 3. Box anschließen und Versorgung prüfen

USB abziehen. Box und Antrieb zum Verdrahten spannungsfrei schalten. Arbeiten am 230-V-Teil gehören in die Hände einer Elektrofachkraft. Das programmierte DevKit einsetzen und Netzteil-, Interface- und Deckelplatine nach dem [Verdrahtungsplan](Hoermann_Box_Wiring_DE.pdf) verbinden. Auf der Interfaceplatine Rev. 1.2 führt J3/1 LED+ und J3/2 LED−. Auf Rev. 1.1 heißt dieser Anschluss H1-LED. Für den Busanschluss an J2 gilt die [UAP-Pinbelegung](Hoermann_UAP_Bus_Pinout_DE.pdf). Bus-Pin 5 (+24 V) bleibt frei. Die Box erhält ihre 5 V vom eigenen Netzteil.

Bei berührungssicher abgedecktem Netzteil die Versorgung an den Messpads der **Interfaceplatine** prüfen. TP1 ist der gemeinsame Massebezug.

| Messung | Erwarteter Wert |
|---|---|
| TP2 gegen TP1 | ca. 5 V am ESP32-Versorgungseingang |
| TP3 gegen TP1 | ca. 3,3 V am RS485-Modul |

## 4. Empfang prüfen und eine Torfahrt beobachten

1. Auf der ESPHome-Geräteseite **Valid Bus Telegram** prüfen. Ein aktiver Sensor zeigt, dass die Box ein gültiges Telegramm empfangen hat.
2. **Door Status** mit der sichtbaren Torstellung vergleichen. Das Tor mit dem gewohnten Taster bedienen und beobachten, ob Home Assistant die Bewegung und die neue Endlage meldet. Damit lässt sich auch bei einem bereits zuvor empfangenen Telegramm prüfen, ob aktuelle Daten eintreffen.
3. Bei freiem, einsehbarem Torbereich über **Door Control** Öffnen, Stoppen und Schließen testen. Anschließend die angezeigte Endlage mit dem Tor vergleichen und **Opener Fault** prüfen.

**Wenn der ESP32 erreichbar ist, aber kein gültiges Telegramm ankommt:** Zuerst die 3,3-V-Versorgung des HW-0519 kontrollieren. Danach bei spannungsfreiem Aufbau J2 und die Busleitung anhand der Pinnummern auf A+, B− und GND prüfen. R3 bleibt beim erprobten Aufbau unbestückt. [Bestückung und Messpunkte](../BESTUECKUNG.md)

In der englischen Gerätevorlage bedeutet **ESP32 Connection** „ESP32-Verbindung“, **Wi-Fi Signal Strength** „WLAN-Signalstärke“, **Valid Bus Telegram** „Gültiges Bustelegramm“, **Door Status** „Torzustand“, **Door Control** „Torsteuerung“ und **Opener Fault** „Antriebsstörung“.

## Optional: eine Bedienkarte fürs Dashboard

Für den Funktionstest reicht die Geräteseite. Wer das Tor später direkt auf dem Dashboard bedienen möchte, kann dort im Bearbeitungsmodus eine Kachel für die Cover-Entität **Door Control** hinzufügen. **Door Status** und **Valid Bus Telegram** eignen sich als separate Diagnoseanzeigen. Die genaue Entitäts-ID vergibt die jeweilige Home-Assistant-Installation.
