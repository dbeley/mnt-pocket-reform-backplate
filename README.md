# Aluminium backplate for the MNT Pocket Reform

**The MNT logo is a registered trademark of MNT Research GmbH, all rights reserved. Used with permission.**

The Pocket Reform's stock backplate is a PCB (FR4 + copper) that doesn't dissipate the
module's heat well enough. By just replacing it with a machined aluminium plate some users on community.mnt.re (cf. credits below for link) found it could drop temperatures
by roughly **30 °C**.

![Engraving preview on a black anodised plate](images/apercu-mnt-logo-noir.png)

## Files to send to the manufacturer

| File | Purpose | Detail |
|---|---|---|
| [`files/fesix-backplate-1.5mm.step`](files/fesix-backplate-1.5mm.step) | 3D model to machine | 200.22 × 125.79 mm, **1.5 mm** thick, 7 through holes Ø2.2 mm with the **90° countersink already modelled** (Ø3.5 cones) |
| [`files/mnt-logo-gravure.dxf`](files/mnt-logo-gravure.dxf) | laser engraving | MNT logo, **80 × 41.5 mm**, centred, already at plate scale |
| [`images/apercu-mnt-logo-noir.png`](images/apercu-mnt-logo-noir.png) | attached preview | how the logo looks on a black anodised plate |

## Note to send to the manufacturer

```
Please countersink the holes to 3.5 mm 90 degrees as per the technical drawing.
Please laser engrave the attached DXF on the outer face, centred, orientated as
in the DXF. The DXF is already at plate scale.
Only the layer "ENGRAVING" should be engraved. The layer "PLATE" is a
positioning reference (part outline + countersink positions), not to be cut
or engraved.
```

Three things worth knowing about that note:

- **The countersink is already in the STEP.** All seven holes carry their 90°
  Ø3.5 cone, so the sentence is a safety net — it stops an operator from
  reinterpreting the hole — not a modification to carry out.
- **The DXF has two layers** (see below). Without the clarification above, an
  operator can engrave the file as-is and draw the plate outline on the visible
  face.

## Order sheet

Ordered from **JLCCNC** (<https://jlccnc.com>).
The STEP, the DXF and the PNG go into the same upload window; the DXF and the image are
attachments to the machined item.

| Field | Value |
|---|---|
| Material | `Aluminum 6061` |
| Thickness | `1.5 mm` |
| Quantity | `1` |
| Finish | `Anodized`, black (option: *bead blast* for a matte look) |
| Tolerance | `ISO 2768-1` |
| Description | `Office Appliance and Accessories >> Computer Enclosure` |
| Inspection | standard, no report |

I personally paid 14,15€ for the piece with a first user coupon (order dates from early november 2026, delivery in France).

## Photos

:warning: The finish has some machinery marks as seen in the pictures, that's because i forgot to select the sandblasting process in the manufacturing form.
I can live with this as the current backplate is already quite good so I don't plan on ordering a new one (I will update the pictures if I ever order another backplate).

![The finished aluminium backplate](images/01-aluminium-plate.jpg)

![Aluminium plate next to the machine](images/02-side-by-side.jpg)

![Both plates, seen flat](images/03-stock-vs-aluminium.jpg)

![Engraved MNT logo close-up](images/04-engraving-closeup.jpg)

![The plate fitted to the machine](images/05-fitted.jpg)

![Corner screw and countersink](images/06-corner-countersink.jpg)

## Credits

| Source | What it contributed | Licence |
|---|---|---|
| [**MNT - press materials**](https://source.mnt.re/reform/mnt-reform-press-materials/-/tree/main) | MNT Logo | The MNT logo is a registered trademark of MNT Research GmbH, all rights reserved. Used with permission. |
| [**FesixGermany/mnt_pocket_reform_backplate**](https://github.com/FesixGermany/mnt_pocket_reform_backplate) | the machined model, `variant2/skeletor-Sketch_v5.step`, republished here as `fesix-backplate-1.5mm.step` | none declared |
| [**jbmorley/pocket-reform-backplate**](https://github.com/jbmorley/pocket-reform-backplate) | the dimensioned drawing (1.2 mm variant) and the countersink note that settled the 3.5 mm @ 90° question | CERN-OHL-S-2.0 |
| [**MNT - case-plate-pcbs**](https://source.mnt.re/reform/pocket-reform/-/tree/main/case-plate-pcbs) | the original KiCad plates: recess dimensions, hole positions, the `wytch` alternative design | MNT |
| [**MNT thread, "Solving heat related issues with custom lid"**](https://community.mnt.re/t/solving-heat-related-issues-with-custom-lid/2809) | temperature measurements, countersink and engraving reports, real prices, and *pandora*'s publication of the STEP | — |
