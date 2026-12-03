# Assembly and checks

This assumes the aluminium plate has arrived and a 2.5 mm thermal pad is on
hand. Nothing is irreversible: the stock plate goes back on in five minutes.

## 1. Baseline measurements

Record temperatures before touching anything, so you have something to compare
against:

```bash
sensors          # lm_sensors
s-tui            # CPU view plus built-in stress test
```

Note `cpu_thermal`, `soc_thermal` and `Composite` (NVMe) at idle, then under
stress for 5 to 10 minutes. Keep a screenshot.

While you wait for the plate, you can cap the CPU:

```bash
cpupower frequency-set -g ondemand -u 1.60GHz
```

## 2. Bill of materials

| Item | Specification |
|---|---|
| Plate | 6061 aluminium, 1.5 mm, black anodised |
| Thermal pad | **2.5 mm**, 100 × 100 mm sheet |
| Screws | The stock ones, reused |
| Tools | Screwdriver, pliers, needle file or countersink bit, craft knife |

On an i.MX8MP module, 2.5 mm is the right thickness. On RK3588, 2.5 mm is
sometimes too thick: reuse the stock pad and check the contact before
tightening.

## 3. Disassembly

1. Shut down, unplug, let it cool.
2. Flip the Pocket over and remove the backplate screws, photographing them as
   you go: the lengths differ.
3. Lift the plate without yanking the ribbon cables. Note where the stock pad
   sat on the CPU and on the WiFi card.
4. Clean pad residue off the chips with isopropyl alcohol.

## 4. Applying the pads

- Cut a 2.5 mm pad to SoC size, another for the WiFi chip.
- Same thickness everywhere.
- The pad should be **slightly compressed** when tightened: firm contact
  without flexing the board.
- Never stack pads: that insulates instead of conducting.

## 5. Reassembly

1. Place the plate and start every screw **by hand** first.
2. Tighten in a cross pattern, moderately.
3. Check the screw heads sit **flush**. If not, rework the countersink with a
   needle file or a countersink bit. Do not force it: you will gouge the plate.
4. Boot and confirm that after ten minutes nothing feels hot to the touch.

## 6. Validation

- Redo the §1 measurements: around 40 °C idle, 50–60 °C under stress, no
  throttling.
- `sensors` should no longer spike to 80–90 °C.
- If WiFi drops **with the lid closed**, that is the antenna, not the plate:
  gently peel it off and move it to the front bezel opening, next to the
  speaker. Test with `iperf3` before and after.
- If the plate runs hotter than the old one, the pad is misplaced or the plate
  is not flat: redo it.

## 7. Rollback

Refit the stock plate and its pad. No software setting was changed, so there is
nothing else to undo.
