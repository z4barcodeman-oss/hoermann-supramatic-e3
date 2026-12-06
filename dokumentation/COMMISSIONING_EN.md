# Commissioning one SupraMatic E3 box

[Deutsch](INBETRIEBNAHME.md)

> **Experience required.** This project is intended for experienced electronics builders. You should be able to read a wiring diagram, solder through-hole components, check pin assignments and polarity, and use a multimeter to trace faults on the low-voltage side. Work on the 230 V mains section requires a qualified electrical professional.

**Anyone building and commissioning a box does so on their own responsibility. The author gives no guarantee that an individual build will function.**

**Before testing the bus:** Switch off power to both the opener and the box before plugging in or unplugging the bus cable. During one test, unplugging the cable was followed by a “4” on the opener display and loss of door control. The underlying cause was not established.

**If the display shows “4” or the local pushbutton stops working:** Stop movement tests. Disconnect power to the opener and the box. Check the plug, the three connected conductors and the individual insulation of unused wires against the pinout. In the reported installation, operation returned after the wiring was properly reassembled. If the fault persists, consult the manual for the exact opener model and contact a Hörmann service technician. Suspend further movement commands until the fault is resolved.

## 1. Program the ESP32 on the bench

1. Connect the bare 30-pin (2 × 15) USB-C DevKit to the computer with a USB data cable before fitting it to the interface board.
2. Create a device in ESPHome Device Builder. Replace its YAML with the complete [single-door configuration](../esphome/garage-door.yaml). The defaults are `garage-door-1` and `Garage Door 1`.
3. Set `wifi_ssid`, `wifi_password`, `garage_api_key` and `garage_fallback_password` in your local ESPHome secrets.yaml. Use a unique Base64-encoded 32-byte API key and a separate fallback hotspot password. [API key generator](https://esphome.io/components/api/#configuration-variables)
4. Save, validate and select **Install** for the initial USB upload. Check the logs for a Wi-Fi connection and note the IP address. [ESPHome setup](https://esphome.io/install/getting-started/)

## 2. Add the device to Home Assistant

Open **Settings → Devices & services** and configure the discovered device. If needed, choose **Add integration → ESPHome** and enter its IP address. Enter the value of `garage_api_key` when prompted. Check **ESP32 Connection** and **Wi-Fi Signal Strength** on the device page. [ESPHome integration](https://www.home-assistant.io/integrations/esphome/)

## 3. Wire the box and check the supply

Disconnect USB. Isolate both the box and the opener before wiring. Mains-side work requires a qualified electrician. Install the DevKit and connect the boards according to the [wiring diagram](Hoermann_Box_Wiring_EN.pdf). Wire J2 according to the [UAP pinout](Hoermann_UAP_Bus_Pinout_EN.pdf). Leave bus pin 5 (+24 V) unused. The box has its own 5 V supply.

With the mains section protected against contact, check the exposed pads on the interface board. Use TP1 as ground. Expect about 5 V at TP2 and about 3.3 V at TP3.

## 4. Check reception before commanding movement

1. Check **Valid Bus Telegram** on the device page. An active sensor indicates that a valid telegram has been received.
2. Compare **Door Status** with the actual door position. Operate the usual local button and watch the movement and new end position in Home Assistant. This confirms fresh data is arriving.
3. With the door in sight and its path clear, test open, stop and close using **Door Control**. Verify the final position and check **Opener Fault**.

If Wi-Fi works but no valid telegram arrives, check the HW-0519's 3.3 V supply. With power isolated, verify A+, B− and GND by pin number at J2. Leave R3 unpopulated as in the tested installation. [Assembly notes](../ASSEMBLY_EN.md)

## Optional dashboard

Add a tile for the **Door Control** cover entity. Add **Door Status** and **Valid Bus Telegram** for diagnostics. Select the entity IDs created by your Home Assistant installation.
