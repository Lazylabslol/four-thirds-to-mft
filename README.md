# A passive Four Thirds lens conversion for Micro Four Thirds cameras

I wired an **Olympus ZUIKO DIGITAL ED 14–42mm f/3.5–5.6** directly to a Micro Four Thirds donor contact strip. The finished conversion uses eight wires and one jumper. The camera supplies power and handles communication.

This is the original **Four Thirds** DSLR lens. The similarly named **M.Zuiko** zoom is already a Micro Four Thirds lens. This guide covers the wiring only. It does not include a printable mount.

**[Printable two-page guide](GH4-FT-guide.pdf) · [Contact photos](contacts.png) · [Wiring diagram](wiring.png) · [Connection list](connections.csv)**

## Tested cameras

I tested the same converted lens on both bodies.

| Camera | Lens recognition | Electronic manual focus | Aperture control | Autofocus |
| --- | --- | --- | --- | --- |
| Panasonic Lumix GH4 | Works | Works | Works | Works |
| Olympus OM-D E-M10 Mark IV | Works | Works | Works | Unavailable with Four Thirds lenses |

**E-M10 Mark IV:** Use manual focus. The [Olympus instruction manual, page 155](https://download.omsystem.com/pages/inst/em10m4/manual_em10m4_ENU.pdf#page=155) lists adapted Four Thirds lenses as manual-focus only. The focus ring works electronically. No wiring change is needed.

## Identify the contacts first

![Donor gold pads M1 through M11 and Olympus silver joints F1 through F9, with orientation landmarks](contacts.png)

These are local labels. Other published diagrams count from the opposite end.

- **Donor:** Gold pads toward you, arc below the opening. Count M1 to M11 from left to right. With a meter, match each tab to its gold pad before soldering. Keep the same label on both.
- **Lens:** Match the lower photo: white connector left, rear glass below the silver joints. Count F1 through F9 from left to right. In Gray Bloomfield’s table, FT pin 9 is F1 here, and FT pin 1 is F9.
- **Camera:** Looking into the GH4 with the contacts at the bottom, the leftmost spring contact mates with M11. No camera probing is required to use the guide.

## How I wired it

![Eight wires: M2–F9, M3–F8, M4–F7, M5–F6, M6–F5, M7–F4, M10–F2 and M11–F1. Jumper M8 to M10. Leave M1 and M9 open.](wiring.png)

Two details matter when reproducing this build:

1. **M8 jumps to M10, skipping M9.** F2 and F3 already measured continuous on my lens, so only F2 needed a wire. Verify this on your lens before copying the jumper. Stop if yours differs.
2. **M2 connects to F9.** The lens worked with that connection. I don't know the signal's exact function or whether the connection is required. I did not tie F9 to ground in the camera build.

## Assembly and checks

Work with the lens off the camera and disconnected from all power. An incorrect connection or a short can damage the lens or body. Use a fine soldering iron, flux, flexible insulated wire, a multimeter and insulation for the joints.

1. Photograph the original assembly. Label the wires and pre-tin each end away from the flex. Keep heat on each joint brief to avoid lifting copper or melting the strip.
2. Fit the eight leads and the insulated jumper shown above. Secure the wires so mounting the lens cannot pull on the flex. Keep them clear of the optical path and moving parts.
3. With the assembly unpowered, measure each donor gold pad to its intended lens joint. Direct connections should read close to the resistance of the meter leads. Confirm M8, M10, F2 and F3 have continuity together. Check that M1 and M9 are isolated on the donor.
4. Inspect for bridges, especially around M8–M11. Stop if M11 has a sustained low-resistance short to M10, or if the measurements differ from the map. Check that the mount seats securely and nothing protrudes into the camera before fitting it with the body off.
5. On first use, check lens recognition, aperture response, autofocus and the electronic focus ring separately. Power off if the camera reports an error or the lens behaves abnormally.

## What the test establishes

These results cover one lens on the two bodies listed above. I haven't tested continuous AF performance or other lenses. The signal names are interpretations based on measurements and published work. The exact electrical role of M2/F9 remains unknown. A Raspberry Pi was used for separate bench experiments only. No external supply or controller connects to the finished adapter.

## References and credits

- [Gray Bloomfield — Four Thirds focus controller](https://graybloomfield.com/guitar/misc/four-thirds-focus/): commercial adapter photos and standalone controller for a different lens.
- [Marbelymarble — Panasonic G6 signal observations](https://github.com/Marbelymarble/mft-protocol-reverse-engineering/blob/00c57ac49897b8904384ae6830c29d4c26142fd8/notes.md): body-side signal order and startup behavior. The measurements are from a G6.
- [Salvaged Circuitry — Olympus 12mm repair](https://salvagedcircuitry.com/olympus-12mm.html): replacement flex artwork for a native Micro Four Thirds lens.
- [Lasse Bayer — Four Thirds communication protocol](https://preamp.org/static/four-thirds-communication-protocol/index.html): protocol captures and earlier FT contact numbering.

If you reproduce this conversion, please include your exact camera model, lens version, wiring changes and which functions you tested. A clear photo showing contact orientation is particularly helpful.
