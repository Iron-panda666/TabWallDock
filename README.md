# TabWallDock

[Česky](README.cs.md) · [Changelog](CHANGELOG.md)

**Giving an old Blackview Tab 7 Pro a second life as a Home Assistant wall panel.**

![V0.10 frame, service opening and speaker cutouts](images/V10_frame.png)

*V0.10 STL render. I’ve printed both the frame and the wall box. Handling the print is how I noticed the sharp edges.*

## Why I made this

I had an older tablet lying around and wanted a Home Assistant dashboard by the door. Buying a new smart home panel when I already had a perfectly usable tablet didn't make much sense.

The plan was simple: print a holder, run power to it and call it a day. Several revisions later, I have a custom wall box, a magnetic service cover, removable top bars and even a version with a radar. Because why keep things simple? :D

The tablet slides in from the top. Once it's out, I can remove the magnetic service cover and get to the electronics without unscrewing the whole frame. The six mounting screws hold the frame to the box, not the cover.

## Why is that box 90 mm deep?

I want to bring a single Ethernet cable to the dock and use a PoE to USB-C splitter (5 V, up to 3 A) for power. The extra space is for the splitter, a Seeed XIAO ESP32-C3, connectors and cables, with enough room to actually work on them later. No power adapter dangling next to the tablet.

The optional radar top bar houses an HLK-LD2410 24 GHz mmWave presence sensor, with its antenna facing into the room. The idea is to use presence detection in Home Assistant to wake the display when someone approaches. There are also air channels, a honeycomb service cover and an optional 40 mm fan. I'm starting with passive cooling and will see whether the fan is really necessary.

## Compatibility

- **Tablet: Blackview Tab 7 Pro (10.1-inch), 241.3 × 160 × 8.9 mm.** Not the Tab 60 Pro, and not a universal 10-inch holder.
- The frame is 251.3 mm wide (nominal). I designed it with the Bambu Lab X1C in mind.
- Recessed box: 80 × 149 × 90 mm, or 83 × 152 × 90 mm including ribs.
- Current design: **V0.10 Alpha**.

## Which kit do I print?

Choose one of the 12 kits below. Each folder contains a matching frame oriented for flat printing, wall box, top bar and passive honeycomb cover (plus two locating pins for magnetic top bars). Click the link below a preview to open the corresponding kit folder. Import the STLs as separate objects and arrange them across print plates as needed. These are renders of the actual STL files, not Bambu Studio slicer screenshots.

**I’d print the frame flat with supports.** It’s already lying flat in all 12 kits. Enable supports in your slicer and gently pop them out once the print has cooled. If they put up a fight, take them out in smaller pieces.

I printed my frame upright with supports. Printing it flat is what I’d try next. I designed the other parts with flat printing in mind.

### 01. M3 brass inserts / Tenons / Standard

![01. M3 brass inserts / Tenons / Standard](images/kit_01.jpg)

[Open kit 01](01_M3_Brass_Inserts/Tenons/Standard/)

### 02. M3 brass inserts / Tenons / Radar

![02. M3 brass inserts / Tenons / Radar](images/kit_02.jpg)

[Open kit 02](01_M3_Brass_Inserts/Tenons/Radar/)

### 03. M3 brass inserts / Magnets + pins / Standard

![03. M3 brass inserts / Magnets + pins / Standard](images/kit_03.jpg)

[Open kit 03](01_M3_Brass_Inserts/Magnets/Standard/)

### 04. M3 brass inserts / Magnets + pins / Radar

![04. M3 brass inserts / Magnets + pins / Radar](images/kit_04.jpg)

[Open kit 04](01_M3_Brass_Inserts/Magnets/Radar/)

### 05. M3 tapped plastic / Tenons / Standard

![05. M3 tapped plastic / Tenons / Standard](images/kit_05.jpg)

[Open kit 05](02_M3_Plastic_Thread/Tenons/Standard/)

### 06. M3 tapped plastic / Tenons / Radar

![06. M3 tapped plastic / Tenons / Radar](images/kit_06.jpg)

[Open kit 06](02_M3_Plastic_Thread/Tenons/Radar/)

### 07. M3 tapped plastic / Magnets + pins / Standard

![07. M3 tapped plastic / Magnets + pins / Standard](images/kit_07.jpg)

[Open kit 07](02_M3_Plastic_Thread/Magnets/Standard/)

### 08. M3 tapped plastic / Magnets + pins / Radar

![08. M3 tapped plastic / Magnets + pins / Radar](images/kit_08.jpg)

[Open kit 08](02_M3_Plastic_Thread/Magnets/Radar/)

### 09. Self-tapping screws / Tenons / Standard

![09. Self-tapping screws / Tenons / Standard](images/kit_09.jpg)

[Open kit 09](03_Self_Tapping_Screws/Tenons/Standard/)

### 10. Self-tapping screws / Tenons / Radar

![10. Self-tapping screws / Tenons / Radar](images/kit_10.jpg)

[Open kit 10](03_Self_Tapping_Screws/Tenons/Radar/)

### 11. Self-tapping screws / Magnets + pins / Standard

![11. Self-tapping screws / Magnets + pins / Standard](images/kit_11.jpg)

[Open kit 11](03_Self_Tapping_Screws/Magnets/Standard/)

### 12. Self-tapping screws / Magnets + pins / Radar

![12. Self-tapping screws / Magnets + pins / Radar](images/kit_12.jpg)

[Open kit 12](03_Self_Tapping_Screws/Magnets/Radar/)

### Optional parts and tests

- [Upright frames](04_Optional_Parts/Upright_Frame_Alternatives) – to print it the way I did, swap the kit frame for the upright version with the same mounting holes and top bar joint. You only need one frame.
- [Active 40 mm fan cover](04_Optional_Parts/Active_Fan_Cover) or [solid cover](04_Optional_Parts/Solid_Cover): replace the included passive cover; the solid cover is for fit testing, not ventilation.
- [Accessories](04_Optional_Parts/Accessories): mounting template, XIAO holder and temperature sensor holder. Pick the holders needed for your electronics.
- [Test prints](05_Test_Prints): check magnets, service-cover fit, screws, knockouts, top-bar joints and tablet clearances before printing the full kit.

The service cover is magnetic in **every** kit. The Tenons/Magnets choice refers only to the top bar. M3 tapped plastic and self-tapping screws share the same pilot-hole box geometry but use different frame screw-head seats. Repeated STL files are intentional so each kit is self-contained. All models are unchanged from V0.10.

## Hardware and printing

| Item | Nominal size |
| --- | --- |
| Frame screws | 6 × M3 × 8 mm low socket head (DIN 7984), or matching Ø3 mm countersunk self-tapping screws |
| Box pilots | Ø4.2 × 7 mm for brass inserts; Ø2.5 × 12 mm for tapped plastic/self-tap (tap M3 × 0.5 for metric screws) |
| Service-cover magnets | 8 × Ø6 × 1.96 mm; four matching pairs, pockets Ø6.2 × 2.1 mm |
| Optional top-bar magnets | 4 × Ø2.5 × 1 mm and two Ø2.5 × 10 mm pins |
| Tenon joint | Two 10 × 2.6 mm tenons, 0.2 mm nominal side clearance |
| Cover fit | 0.25 mm nominal clearance per side; rotate 180° if polarity is installed correctly |
| Ventilation | 12 mm honeycomb, 1.2 mm webs, two 35 × 3 mm inlets and two 30 × 3 mm outlets; no filter |
| Fan | 40 × 40 mm, hole pitch 32 × 32 mm |

### Recommended wall box material

PLA is fine for a fit-test prototype, but for a box housing power electronics I recommend a flame-retardant filament with a documented UL 94 V-0 classification at the relevant thickness and print conditions. This does not certify the printed enclosure or make it suitable for permanent in-wall installation.

Start with the fit tests, especially the magnets, service-cover joint and tablet clearances. Try 0.4 mm nozzle, 0.2 mm layers and five perimeters for the prototype. The STL files are separate print parts, not an assembly in shared coordinates.

Use the V0.10 frame and service cover together. The V0.8/V0.9 box geometry is unchanged. Earlier prototype revisions are described in the [changelog](CHANGELOG.md), not bundled as competing print files. Editable CAD and STEP files are not included.

## Work in progress

I tested an earlier frame with my tablet. For V0.10 I rounded the sharp edges, cleaned up the corners and revised the service-cover contour. The latest full assembly, magnet retention, print fit, mechanical strength, cooling and support strategy still need real-world testing. Feedback and photos are welcome.

**Safety:** The printed box is an experimental low-voltage enclosure, not a certified electrical installation box. Do not use it for mains voltage, permanent in-wall installation or enclosed lithium-ion batteries. Disconnect power before servicing.

## License

The published STL models and original documentation are licensed under [CC BY-NC 4.0](LICENSE). Credit the author, link the license and indicate changes. Commercial use requires separate permission. Third-party names identify compatible equipment; no affiliation is implied.

---

Created by **[Iron-panda666](https://github.com/Iron-panda666) aka Tomket aka Jiří Veselý** · 2026
