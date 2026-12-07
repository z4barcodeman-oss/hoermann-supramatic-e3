# Garage door box enclosure

[Deutsch](README.md)

| Part | Slicer | Editable CAD | Overall dimensions including projections |
|---|---|---|---|
| Lid | [STL](Gehaeuse_Deckel.stl) | [STEP](Gehaeuse_Deckel.step) | 240 × 102 × 25 mm |
| Base | [STL](Gehaeuse_Unterteil.stl) | [STEP](Gehaeuse_Unterteil.step) | 240 × 142 × 40 mm |

**Lid interior**

![Two openings for the LED holders and two mounting bosses for the indicator board](../bilder/gehaeuse-deckel.webp)

**Base interior**

![Mounting bosses for the power supply and interface boards, perimeter gasket groove and side cable entries](../bilder/gehaeuse-unterteil.webp)

**Gasket in the enclosure base**

![Black EPDM cord seated in the perimeter groove of the base](../bilder/gehaeuse-dichtung.webp)

The [gasket cord STEP solid](Dichtungsschnur_3mm.step) uses the same coordinate system as the base. With the lid open, the 3 mm round cord projects 0.7 mm above the rim in the model.

**Board placement**

![Both boards in the open enclosure base](../bilder/gehaeuse-platinen-einbaulage.webp)

In this top view, the power supply board is on the left and the ESP32 interface board is on the right. The boards are shown without components so their orientation relative to the cable entries is visible.

The lid has two Ø 7.8 mm holes for the blue LED1 and green LED2 holders. LED3 and LED4 are spare positions on the indicator board. Import STL files in millimetres at 100% scale. Base dimensions include the mounting tabs.

The original enclosure was made by MJF. FDM fit is unverified. For a test print, crop the insert and LED sockets in the slicer. Check the lid fit before installing the boards. Allow 14 M3 × 5 mm brass inserts and two cable glands. [Enclosure hardware and socket dimensions](../ASSEMBLY_EN.md#enclosure-hardware)
