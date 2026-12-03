# Revised Component List (discrete build, no modules)

Prepared 3 Dec 2026. This replaces the module idea in `01_Plan...md`. The original proposal, slides and EasyEDA folder are unchanged.

**Design target:** 220 V AC in → 5 V DC, 1 A (5 W) out at a USB-A socket. Every part is a single component, with no ready-made modules.

## 1. Circuit parts

| Ref | Component | Spec to ask for in the shop | Qty | Change from your draft |
|---|---|---|---|---|
| F1 | Glass fuse + inline fuse holder | 500 mA, 250 V, 5×20 mm (slow-blow "T500mA" if available) | 1 | **Added** (missing from your list) |
| T1 | Step-down transformer | 220 V primary / 12 V secondary, 1 A | 1 | Same |
| D1–D4 | Rectifier diode | 1N4007 (1 A, 1000 V) | 4 | **Was 1N5408** (3 A is not needed) |
| C1 | Electrolytic capacitor | 2200 µF, **35 V**, 105 °C | 1 | Same |
| C2 | Ceramic capacitor | 100 nF (code "104"), 50 V | 1 | Same |
| U1 | Buck regulator IC | **LM2596T-5.0** (fixed 5 V, TO-220, 5 legs). Not the ADJ version. | 1 | Same |
| D5 | Schottky diode | **1N5822** (40 V, 3 A). SR560 is also fine. | 1 | SR560 → 1N5822 (cheaper, recommended in the datasheet). **Never use 1N4007 here.** |
| L1 | Power inductor | 47 µH, rated ≥ 3 A (toroid, thick wire) | 1 | Same |
| C3 | Electrolytic capacitor | 330 µF, 16 V, **low-ESR / 105 °C** | 1 | Same, but ask for low-ESR |
| C4 | Ceramic capacitor | 100 nF ("104") | 1 | Same |
| F2 | Resettable PTC fuse | 1.5 A hold, radial, ≥ 16 V | 1 | Same |
| R1 | Resistor | 1 kΩ, ¼ W | 1 | Same |
| LED1 | LED | 5 mm, any colour | 1 | Same |
| J1 | USB socket | USB-A female, 4-pin DIP/PCB type | 1 | Same, **D+ and D− shorted** |

No heatsink is needed. At 1 A, U1 loses only about 0.4 W, so it runs about 20 °C above room temperature (calculation in section 4).

## 2. Build and safety items

| Item | Spec | Qty |
|---|---|---|
| 2-pin mains plug with cord | 1–1.5 m, 2-core | 1 |
| Breadboard | 400 tie points | 1 |
| Jumper wires | Male-to-male, 20 pcs | 1 set |
| Solder wire | Small pack (borrow the lab's iron) | 1 |
| Heat-shrink tubing | Assorted, for all 220 V joints | 1 small set |
| Plastic enclosure | Small plastic junction box, to cover the transformer and all 220 V wiring | 1 |

## 3. Budget

✔ = online price checked today. Others are normal Dhaka market prices (Patuatuli / Elephant Road).

| Item | BDT |
|---|---|
| T1 transformer 12 V 1 A (CityTech BD ✔) | 230 |
| U1 LM2596T-5.0 (Othoba ✔) | 84 |
| L1 47 µH 3 A toroid inductor | 40 |
| D5 1N5822 (electronics.com.bd ✔) | 8 |
| D1–D4 1N4007 × 4 | 8 |
| C1 2200 µF 35 V | 25 |
| C3 330 µF 16 V low-ESR | 10 |
| C2, C4 100 nF × 2 | 4 |
| F2 PTC 1.5 A | 10 |
| R1 + LED1 | 5 |
| J1 USB-A female | 15 |
| F1 fuse + inline holder | 25 |
| Mains plug + cord | 50 |
| Breadboard 400 point (Engineering Electronics ✔) | 75 |
| Jumper wires 20 pcs | 40 |
| Solder wire + heat-shrink | 40 |
| Plastic junction box | 30 |
| **Total** | **≈ 699** |

This is right at the limit, so here are ways to get a safety margin:

- Buy the transformer in Patuatuli: often 180–200 Tk (saves 30–50).
- Borrow jumpers or solder from the lab (saves up to 80).
- **Optional switch (not in the total):** you can replace the breadboard and jumpers (115 Tk) with a small veroboard (~25 Tk) for a soldered final build. That gives a total of about 609 Tk and a more reliable circuit (see note 5.4).
- Test-load resistors (10 Ω 5 W, 5 Ω 10 W) are **not** in the total. Borrow them or a rheostat from the lab.

## 4. Design check (numbers)

| Check | Calculation | Result |
|---|---|---|
| C1 DC voltage (220 V mains) | 12 × √2 − 2 × 0.8 | ≈ 15.4 V |
| C1 at low / high mains (200 / 240 V) | same formula | 13.8 / 16.9 V. No load can reach ~19 V. |
| C1 voltage rating | 35 V vs ≤ 19 V | ✅ safe margin |
| U1 input limit | LM2596 max 40 V | ✅ |
| Current drawn from C1 at 1 A out | 5 W ÷ 0.8 ÷ 14 V | ≈ 0.45 A |
| C1 ripple | 0.45 ÷ (2 × 50 × 2200 µF) | ≈ 2.0 Vpp |
| Lowest C1 voltage (200 V mains, full load) | 13.8 − 2.0 | ≈ 11.8 V. LM2596 needs ≥ ~7 V ✅ |
| Transformer RMS current | ≈ 1.8 × 0.45 A | ≈ 0.8 A < 1 A ✅ |
| Primary current | 12 VA ÷ 220 V | ≈ 55 mA, so a 500 mA fuse is fine |
| 1N4007 average current | 0.45 ÷ 2 | ≈ 0.23 A each ✅ (1 A rated) |
| L1 ripple current (Vin 17 V, 150 kHz) | (17 − 5) × (5/17) ÷ (47 µH × 150 kHz) | ≈ 0.5 App, so the peak is ≈ 1.25 A ✅ |
| U1 heat at 1 A | ≈ 1 V × 1 A × 0.33 + quiescent | ≈ 0.4 W, about +20 °C, no heatsink ✅ |
| D5 heat | 0.5 V × 1 A × 0.67 | ≈ 0.33 W ✅ |
| LED current | (5 − 2) ÷ 1 kΩ | 3 mA ✅ |
| PTC drop at 1 A | ≈ 0.1 Ω × 1 A | ≈ 0.1 V, so USB gets ≈ 4.9 V (USB allows 4.75–5.25) ✅ |

## 5. Wiring rules (please read before building)

1. **LM2596T-5.0 pins** (front view, legs down, left to right): 1 VIN, 2 OUTPUT (switch), 3 GND (tab is GND too), 4 FEEDBACK, 5 ON/OFF.
    - Pin 1 → C1(+) and C2. Keep both within 2–3 cm of the pin.
    - Pin 2 → D5 **cathode (band side)** and one end of L1.
    - D5 anode → GND.
    - L1 other end → C3(+). This is the 5 V node.
    - Pin 4 FEEDBACK → the 5 V node at C3. **It must be connected, or the output will rise to ~15 V.**
    - Pin 5 ON/OFF → GND. **It must not float.**
    - Pin 3 → GND.
2. **Output:** 5 V node → F2 (PTC) → USB pin 1 (VBUS). C4 goes across USB pin 1 and pin 4. R1 + LED go from the 5 V node to GND (LED flat side / short leg to GND).
3. **USB-A pins:** 1 VBUS (+5 V), 2 D−, 3 D+, 4 GND. **Join pin 2 and pin 3 with a short wire** so phones see a "dedicated charger" and draw up to 1 A or more. Most Android phones accept this. Some iPhones may charge slowly.
4. **Breadboard warning:** the LM2596 switches at 150 kHz. Long jumpers make it noisy or unstable. Keep U1, C1, C2, D5, L1 and C3 in one tight group with the shortest possible links. Its legs are 1.7 mm apart, which is closer than breadboard holes (2.54 mm), so gently spread alternate legs forward/back into two rows, or solder 5 short solid wires to them.
5. **220 V side never goes on the breadboard.** Plug → F1 → T1 primary must be soldered and covered with heat-shrink, inside the plastic box. Only the 12 V secondary wires come out to the breadboard.
6. **Polarity:** C1 and C3 are polarised (stripe = −). D1–D4 bands must form a proper bridge (two bands meet at +, two anodes meet at −). Check twice before plugging in.
7. **Do not connect a phone** until you have measured 4.75–5.25 V at the USB socket, with no load and with a load resistor.

8. **USB polarity check:** USB socket pin order depends on which side you look from. Before connecting a phone, plug an old USB cable into the socket, cut its far end, and measure red (+) to black: it must read **+5 V**. If it reads −5 V, swap the two wires on the socket. A reversed socket can damage a phone.
9. **Transformer wires** are stranded. Tin the ends with solder (or solder short solid wires on) before pushing them into the breadboard.
10. **Output voltage margin:** the LM2596T-5.0 output is 4.8–5.2 V worst case, and the PTC drops about 0.1–0.2 V at 1 A. Measure at the USB socket with a 1 A load (5 Ω). If it reads below 4.75 V, move the yellow feedback jumper so it goes from 16g to 23b (the USB side of the PTC) instead of 16g to 20g. The regulator then corrects for the PTC drop.

## 6. Related files

- `03_Circuit_Schematic.png`: full circuit diagram of this design.
- `04_Breadboard_Wiring.png`: hole-by-hole breadboard layout with a tick-box checklist.
- `Wiring_Diagrams.pdf`: both diagrams in one PDF.
