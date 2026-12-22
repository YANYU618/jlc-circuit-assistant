# JLCPCB (嘉立创) PCB Design & DFM Reference

This reference summarizes practical engineering defaults versus JLCPCB manufacturing limits for 2-layer, 4-layer, and 6-layer FR-4 boards. Always prefer the **Recommended Safe Default** unless board density forces tighter tolerances.

## 1. Trace, Spacing, and Clearance

| Parameter | 2-Layer Safe Default | 2-Layer Min Limit | 4/6-Layer Safe Default | 4/6-Layer Min Limit |
| :--- | :--- | :--- | :--- | :--- |
| Trace width (signal) | >= 6 mil (0.15 mm) | 4-5 mil (cost/yield risk) | >= 5-6 mil | 3.5 mil (3 mil BGA local) |
| Trace-to-trace spacing | >= 6 mil (0.15 mm) | 4-5 mil | >= 5-6 mil | 3.5 mil |
| Power trace width | Size via IPC-2221 (`circuit_calc.py`) | - | Size via IPC-2221 | - |
| Copper to board edge | >= 0.5 mm (20 mil) | 0.3 mm (routing), 0.4 mm (V-cut) | >= 0.5 mm (20 mil) | 0.3 mm (routing), 0.4 mm (V-cut) |
| Silkscreen line width | >= 6 mil (0.15 mm) | 5-6 mil | >= 6 mil (0.15 mm) | 5-6 mil |
| Silkscreen text height | >= 32-40 mil (0.8-1.0 mm) | ~0.8 mm | >= 32-40 mil | ~0.8 mm |

## 2. Drills, Vias, and Holes

| Parameter | Recommended Safe Default | JLCPCB Min Limit | Notes |
| :--- | :--- | :--- | :--- |
| Standard via (drill / outer pad) | 0.3 mm / 0.6 mm (12/24 mil) | 0.15 mm / 0.25 mm | 0.3/0.6 mm avoids small-drill surcharges on 2-layer boards |
| Via annular ring (one side) | >= 0.10-0.15 mm | 0.05 mm | Larger annular rings prevent drill breakout |
| Via-in-pad (盘中孔) | Use on 6+ layers (free on 6-20L) | 0.15-0.50 mm drill | Extra fee on 2-layer and 4-layer boards; avoid unless necessary |
| PTH hole-to-trace clearance | >= 0.30 mm | ~6.7 mil (inner layers) | Keep traces clear of mounting and plated through-holes |
| Castellated holes (半孔) | Drill >= 0.6 mm, pad-to-edge >= 1 mm | Drill >= 0.5 mm | Paid process; single board >= 10 x 10 mm |

## 3. Common Layer Stackups

- **2-Layer (1.6 mm, 1 oz)**: Top = Signal + Power; Bottom = Continuous GND plane (minimize long slots cutting across return paths).
- **4-Layer (1.6 mm, JLC04161H-7628 or 3313)**:
  - Preferred signal integrity stackup: `L1 Signal` / `L2 GND` / `L3 Power (or Signal)` / `L4 Signal + GND`.
  - Keep high-speed traces (USB 90-ohm diff, Ethernet, SPI clock, RF 50-ohm) referenced directly to an unbroken adjacent GND plane.
  - Enable impedance control only when required (for example, USB High-Speed, Wi-Fi/BLE 50-ohm antenna feed, DDR) and use JLCPCB's online impedance calculator for exact trace width/gap.

## 4. Free Prototyping (免费打样) Quick Check

Promotional rules evolve, so verify current coupon terms in the JLCPCB Ordering Assistant before submission. Typical baseline constraints to keep in mind:

- Board outline <= 10 cm x 10 cm, quantity = 5 pcs, single design (no multi-design panelization).
- Standard FR-4 material, standard thickness (commonly 1.6 mm, 1 oz copper).
- Avoid paid special processes (such as castellated holes, blind/buried vias, 2/4-layer via-in-pad, or non-standard copper weights) if targeting a free coupon.
- Note that 6-layer ENIG (沉金) or 1-4 layer FPC coupons have separate monthly quotas and specific rules in the JLCPCB coupon center.

## 5. Pre-Fabrication DFM Checklist

- [ ] Run full ERC (schematic) and DRC (PCB) with zero unresolved shorts, unrouted nets, or clearance violations.
- [ ] Verify board outline is a closed loop on the BoardOutline layer with clean dimensions (mm).
- [ ] Check silkscreen does not overlap exposed pads, SMD lands, or via openings.
- [ ] Confirm polarity markers (`+`, cathode bar, pin-1 dot) are clearly visible outside component bodies after assembly.
- [ ] Verify mounting holes have adequate screw-head keepout clearance from nearby SMD components and traces.
- [ ] Check USB-C, SD card, and header footprints against mechanical drawings (especially overhang over the board edge).
- [ ] Inspect generated Gerber layers in a Gerber viewer (or JLCPCB's online DFM viewer) before paying.
