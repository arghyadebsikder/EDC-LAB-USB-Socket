# USB Power Socket: Component Review, Budget BOM and Test Plan

> **SUPERSEDED (3 Dec 2026):** modules are not allowed, so the LM2596 module idea below is dropped. Use `02_Revised_Component_List.md` for the parts list and budget.

Prepared 3 Dec 2026. Nothing in the original proposal, slides or EasyEDA folder has been changed. All new work lives in this `Revised Design` folder.

## 1. What I found in your existing files

| File | What it says | Note |
|---|---|---|
| Proposal (.docx) | 9V transformer, 1N4007 bridge, 1000µF, **LM7805** linear regulator, total ≈ 556.63 BDT | Older design |
| Slides V2 (.pptx) | 12V transformer, 1N5408 bridge, 2200µF, **LM2596** buck, F1 fuse, S1 switch, PTC, D+/D− shorted | Matches your component list |
| EasyEDA schematic `P1.esch2` | **Only the empty A4 title block.** No components or wires are drawn yet. | Schematic still needs to be made |

So the proposal and the slides describe two different circuits. I'm reviewing your list (the LM2596 version from the slides), since that is the newer one. I won't edit either file; you may want to mention the switch from LM7805 to LM2596 when you present.

## 2. Component-by-component check

Design point: 5 V, 1 A out (5 W). At ~80% efficiency the buck draws about 6.25 W, which is about 0.45 A DC from the filter capacitor at ~14 V.

| Ref | Your part | Verdict | Why / recommended change |
|---|---|---|---|
| T1 | 220V/12V AC, 1A | ✅ OK, keep | Rectified peak ≈ 15.4 V (13.8 V at 200 V mains, 16.9 V at 240 V; up to ~19 V with no load). Secondary RMS current ≈ 1.8 × 0.45 ≈ 0.8 A, under 1 A. A 9V transformer is risky with a small capacitor and saves almost nothing. A 12-0-12 transformer also works: use one outer wire + the centre tap (0) to get 12 V. Do not use the two outer wires (that gives 24 V). |
| D1–D4 | 1N5408 (3 A) | ⚠️ Overkill → **1N4007** | Each diode carries only ~0.23 A average. 1N4007 (1 A, 30 A surge) is enough and costs ~2 Tk each. |
| C1 | 2200µF 35V | ✅ OK, or **1000µF 35V** to save | 2200µF: ripple ≈ 2.0 Vpp. 1000µF: ripple ≈ 4.5 Vpp, valley still ≈ 9.4 V at 200 V mains, well above the ~7 V the LM2596 needs. Keep **35 V** rating (25 V is too close to the no-load peak). |
| C2 | 100nF | ✅ OK | Place right at the regulator input pins. |
| U1 | LM2596T-5.0 (discrete) | 🔁 **Replace with LM2596 module** | Input limit 40 V, so 15–19 V is fine. But the discrete build needs U1 + L1 + D5 + C3 (~150+ Tk). A ready LM2596 module already has the IC, inductor, Schottky and caps for **~90 Tk**. Set its trimmer to 5.1 V before connecting a phone, then lock the screw with a drop of glue. |
| D5 | SR560 | ✅ correct part, but **not needed** with module | (If you build discrete, SR560 60 V/5 A is fine.) |
| L1 | 47µH ≥3A | ✅ correct, **not needed** with module | Datasheet suggests 33–47 µH for 5 V out. |
| C3 | 330µF 16V | ✅ correct, **not needed** with module | Must be low-ESR type if built discrete. |
| C4 | 100nF | ✅ OK, keep | Put at the USB socket for noise. |
| F1 | **Missing from your list** (shown on slide 6) | ❌ **Add** | Primary current is only ~55 mA, but a mains fuse is essential for safety. Use **250–500 mA slow-blow glass fuse + inline holder**. |
| S1 | Shown on slide, not in list | Optional | Skip to save money (unplugging = off). |
| F2 | 1.5A PTC | ✅ OK, keep | Place after the module output, before USB. It drops ~0.1–0.15 V at 1 A, so set the module to 5.1 V so the phone still sees ~5.0 V. |
| R1 / LED1 | 1 kΩ + LED | ✅ OK | (5 − 2) / 1 kΩ = 3 mA, clearly visible. |
| J1 | USB-A female | ✅ OK, **add D+/D− short** | Short D+ to D− (BC1.2 "dedicated charger"). Most Android phones then charge at up to ~1–1.5 A. Some iPhones may still charge slower. |

**Summary of changes:** 1N5408 → 1N4007; 2200µF → 1000µF 35V (optional); discrete LM2596 + L1 + D5 + C3 → one LM2596 module; add F1 fuse + holder; short USB D+/D−.

## 3. Budget BOM (target ≤ 700 BDT)

Prices are online prices checked on 3 Dec 2026 where marked ✔, otherwise typical shop prices in Patuatuli/Elephant Road. Market prices are usually a bit lower than online.

| # | Item | Qty | Est. BDT |
|---|---|---|---|
| 1 | 12V 1A transformer (CityTech BD ✔ 230; electronics.com.bd 12-0-12 ✔ 350) | 1 | 230 |
| 2 | LM2596 buck module, no display (electronics.com.bd ✔ 90) | 1 | 90 |
| 3 | 1N4007 diode | 4 | 8 |
| 4 | 1000µF 35V electrolytic | 1 | 15 |
| 5 | 100nF ceramic (104) | 2 | 4 |
| 6 | 1.5A PTC resettable fuse | 1 | 10 |
| 7 | 1 kΩ resistor + 5mm LED | 1+1 | 5 |
| 8 | USB-A female (PCB/DIP type) | 1 | 15 |
| 9 | Glass fuse 500mA + inline fuse holder | 1 | 25 |
| 10 | 2-pin plug with cord (1–1.5 m) | 1 | 50 |
| 11 | 400-point breadboard (for low-voltage testing only) | 1 | 75 |
| 12 | Jumper wires M-M (20 pcs) | 1 set | 40 |
| 13 | Veroboard / dot PCB, small (final soldered build) | 1 | 25 |
| 14 | Solder wire (small pack) + heat-shrink tubing | 1 | 40 |
| 15 | Hook-up wire (single-core, 1 m) | 1 | 10 |
| 16 | Plastic project box (or reuse a sturdy plastic box for free) | 1 | 50 |
| | **Total** | | **≈ 692** |

Ways to save if needed: buy the transformer in Patuatuli (often ~180–200), reuse a plastic box (−50), or borrow a breadboard and jumpers from the lab (−115). That brings it to about **530–580 BDT**.

**Safety rule:** the breadboard is only for the low-voltage side (transformer secondary onwards). The 220 V wires go only through the fuse to the transformer, soldered and covered with heat-shrink, never on the breadboard.

## 4. Test plan (calculation + simulation, then bench)

**A. Calculations** (I will put these in a script and a short report)
- Transformer peak, rectified DC at 200/220/240 V mains
- Ripple for 1000µF vs 2200µF at 0.5 A and 1 A load
- Minimum valley voltage vs LM2596 dropout
- Transformer RMS current and VA check
- Power/efficiency, PTC voltage drop, LED current

**B. Simulation** (ngspice/LTspice-compatible netlist, which you can also open in your lab software)
- Transformer + bridge + C1 waveforms (rectified and filtered)
- Buck stage at 0 A, 0.5 A, 1 A and a short-circuit case (PTC trip)
- Plots saved as images for your report

**C. Bench test steps for the lab**
1. Check module output with a 9–12 V DC bench supply first; set it to 5.1 V.
2. Measure transformer secondary AC (expect ~12–14 V AC).
3. Measure C1 voltage with no load (expect ~16–18 V DC).
4. Connect module, check USB pins with no load (≈ 5.0–5.1 V).
5. Load test with resistors: 10 Ω 5 W (0.5 A) and 5 Ω 10 W (1 A). Voltage should stay 4.75–5.25 V.
6. Ripple on the scope at C1 and at USB output.
7. Phone charging test with a USB current meter, if available.

## 5. What I'll make after your OK

1. `Revised Design/` folder contents:
   - Corrected component list and BOM (Excel)
   - Calculation script + results
   - Simulation netlist + waveform plots
   - Clean schematic diagram (image/PDF) of the revised circuit
   - Wiring/assembly guide for breadboard and veroboard
2. (Optional) A new EasyEDA schematic file inside `Revised Design/`, leaving your original EasyEDA folder untouched.
