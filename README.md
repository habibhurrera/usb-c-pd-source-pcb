# T01: 45 W USB-C PD Source Board

**Reference design: USB-C Power Delivery source with a 4-switch buck-boost, 4-layer PCB, KiCad 10**
Designed by Muhammad Hurrera (HurreraTech).

![3D view](renders/01_render_iso.png)

## What it is
A reusable 45 W USB-C Power Delivery source block (5 / 9 / 15 / 20 V) with USB 2.0 data. It runs from a 15 to 28 V
battery or adapter rail, the kind of power stage used inside laptop docks and battery powered USB-C hubs.

Power path: 15 to 28 V input, TI BQ25756 reverse-mode 4-switch buck-boost, TPS26631 eFuse with blocking FET, USB-C
source output. A TPS26750 negotiates the PD contract, and a TPD4S480 protects VBUS and the CC lines.
The board is 120 x 90 mm, 4 layers, targeted at JLCPCB.

## What I did
- Set the specifications and sized every part by calculation (62 automated calculation tests)
- Checked every footprint against the manufacturer's recommended land pattern
- Drew the schematic as six sheets and laid out the 4-layer board in KiCad 10
- Ran ERC and DRC with schematic and board parity, and cross-checked the generated manufacturing files

## Status (honest)
**Design only. Not fabricated, not assembled, not powered, not bench tested.**

Verified in the design files (as of 2026-12-17):
- ERC: 0 open items
- DRC: 0 errors and 0 warnings, with schematic and board parity
- Component inventory: 146 parts, 0 mismatches
- Engineering calculations: 62/62 pass; netlist design checks: 39/39 pass
- Manufacturing export generated and independently verified

Not proven yet:
- No measurements: efficiency, loop stability, temperature, PD negotiation and USB signal quality are design values only
- Engineering sign-off (my release gate 10) is still open
- The simulation checks are pending (the vendor models are not obtained yet), so the verification level is low

## Before ordering a board
1. JLCPCB DFM review of the Gerbers, mainly the thermal vias under the QFN pads
2. Confirm stock and part numbers for every BOM line at order time
3. Make and program the TPS26750 configuration image for the full 5 to 20 V profile (the board starts in SafeMode)
4. Final engineering review of schematic and layout

## What is in this repository
This is a **portfolio view**. The KiCad project, Gerbers, BOM and the full schematic are **not published here**.

| Folder | Contents |
|---|---|
| `renders/` | 3D renders: isometric, top, bottom, and `isometric/` from four corners |
| `pcb_layers/` | Copper, silkscreen, solder mask, paste and outline layers |
| `routing/` | Routing views per copper layer |
| `schematic_previews/` | Three schematic sheets, watermarked "NOT FOR MANUFACTURE": power stage, BQ25756 control, PD controller and USB-C |

![Top view](renders/02_render_top.png)
![Bottom view](renders/03_render_bottom.png)

Contact: linkedin.com/in/muhammad-hurrera
