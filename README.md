# TabWallDock

[Česky](README.cs.md) · [Changelog](CHANGELOG.md)

**Giving an old Blackview Tab 7 Pro a second life as a Home Assistant wall panel.**

## Why I made this

I had an older tablet lying around and wanted a Home Assistant dashboard by the door. Buying a new smart home panel when I already had a perfectly usable tablet didn't make much sense.

The plan was simple: print a holder, run power to it and call it a day. Several revisions later, I have a custom wall box, a magnetic service cover, removable top bars and even a version with a radar. Because why keep things simple? :D

The tablet slides in from the top. Once it's out, I can remove the magnetic service cover and get to the electronics without unscrewing the whole frame. The six mounting screws hold the frame to the box, not the cover.

## Why is that box 90 mm deep?

I want to bring a single Ethernet cable to the dock and use a PoE to USB-C splitter (5 V, up to 3 A) for power. The extra space is for the splitter, a Seeed XIAO ESP32-C3, connectors and cables, with enough room to actually work on them later. No power adapter dangling next to the tablet.

The optional radar top bar houses an HLK-LD2410 24 GHz mmWave presence sensor, with its antenna facing into the room. The idea is to use presence detection in Home Assistant to wake the display when someone approaches. There are also air channels, a honeycomb service cover and an optional 40 mm fan. I'm starting with passive cooling and will see whether the fan is really necessary.

## Compatibility

- **Tablet: Blackview Tab 7 Pro (10.1-inch), 241.3 × 160 × 8.9 mm.** Not the Tab 60 Pro, and not a universal 10-inch holder.
- Frame: nominal width 251.3 mm; designed with the Bambu Lab X1C in mind (check usable build area and supports).
- Recessed box: 80 × 149 × 90 mm, or 83 × 152 × 90 mm including ribs.
- Current design: **V0.10 Alpha**.

## Which kit do I print?

Pick **one of the 12 complete kits**. Each contains a wall box, upright frame, top bar and passive honeycomb service cover. The magnet-and-pin top bars also include two separate locating pins. No need to hunt for compatible parts. :D

| Wall box / mounting | Top-bar joint | Top-bar version | Kit folder |
| --- | --- | --- | --- |
| M3 brass inserts | Tenons | Standard | `01_M3_Brass_Inserts/Tenons/Standard` |
| M3 brass inserts | Tenons | Radar | `01_M3_Brass_Inserts/Tenons/Radar` |
| M3 brass inserts | Magnets + pins | Standard | `01_M3_Brass_Inserts/Magnets/Standard` |
| M3 brass inserts | Magnets + pins | Radar | `01_M3_Brass_Inserts/Magnets/Radar` |
| M3 tapped plastic | Tenons | Standard | `02_M3_Plastic_Thread/Tenons/Standard` |
| M3 tapped plastic | Tenons | Radar | `02_M3_Plastic_Thread/Tenons/Radar` |
| M3 tapped plastic | Magnets + pins | Standard | `02_M3_Plastic_Thread/Magnets/Standard` |
| M3 tapped plastic | Magnets + pins | Radar | `02_M3_Plastic_Thread/Magnets/Radar` |
| Self-tapping screws | Tenons | Standard | `03_Self_Tapping_Screws/Tenons/Standard` |
| Self-tapping screws | Tenons | Radar | `03_Self_Tapping_Screws/Tenons/Radar` |
| Self-tapping screws | Magnets + pins | Standard | `03_Self_Tapping_Screws/Magnets/Standard` |
| Self-tapping screws | Magnets + pins | Radar | `03_Self_Tapping_Screws/Magnets/Radar` |

**Example:** For brass inserts, tenons and the radar, use `01_M3_Brass_Inserts/Tenons/Radar`. Import STL files as separate objects and arrange them on as many plates as necessary. A kit is not a pre-sliced print plate.

### Optional parts and tests

- `04_Optional_Parts/Flat_Frame_Alternatives`: replace the upright frame with the matching flat frame; do not print both.
- `04_Optional_Parts/Active_Fan_Cover` or `Solid_Cover`: replace the passive cover. The solid cover is for fit testing, not ventilation.
- `04_Optional_Parts/Accessories`: mounting template, XIAO holder and temperature sensor holder.
- `05_Test_Prints`: check magnets, service-cover fit, screws, knockouts, top-bar joints and tablet clearances.

The service cover uses magnets in every kit. Tenons/Magnets refers only to the top bar. M3 tapped plastic and self-tapping screws share the box geometry but have different screw-head seats in the frame. Repeated STL files are intentional. V0.10 geometry is unchanged.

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

PLA is fine for a fit-test prototype, but for a box housing power electronics I'd recommend a flame-retardant (FR) filament, preferably with a documented UL 94 V-0 rating at the relevant thickness and print conditions. I wouldn't use ordinary PLA for that purpose. A material rating alone does not make the printed enclosure certified or suitable for permanent in-wall installation.

Start with the fit tests, especially the magnets, service-cover joint and tablet clearances. Try 0.4 mm nozzle, 0.2 mm layers and five perimeters for the prototype. Check supports and bed adhesion in the slicer; upright and flat versions are alternatives. The STL files are separate print parts, not an assembly in shared coordinates.

Use the V0.10 frame and service cover together. The V0.8/V0.9 box geometry is unchanged. Earlier prototype revisions are described in the [changelog](CHANGELOG.md), not bundled as competing print files. Editable CAD and STEP files are not included.

## Work in progress

An earlier frame has been printed and tested with my tablet. V0.10 fixes corner artifacts, sharp edges and the service-cover contour. The latest full assembly, magnet retention, print fit, mechanical strength, cooling and support strategy still need real-world testing. Feedback and photos are welcome.

**Upload status:** The 12-kit archive is prepared. STL files and the preview have not yet been uploaded; the folder paths above refer to the prepared ZIP.

**Safety:** The printed box is an experimental low-voltage enclosure, not a certified electrical installation box. Do not use it for mains voltage, permanent in-wall installation or enclosed lithium-ion batteries. Disconnect power before servicing.

## License

TabWallDock by Tomket / Iron-panda666, 2026. The published STL models and original documentation are licensed under [CC BY-NC 4.0](LICENSE). Credit the author, link the license and indicate changes. Commercial use requires separate permission. Third-party names identify compatible equipment; no affiliation is implied.
