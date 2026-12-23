# Dotted perfboard build note — USB charger

For a plain dotted board (every pad separate). The part positions are the same as the stripboard version (06), so the two are interchangeable. Every connection is made on the back with wire.

Files:
- `07_Perfboard_Layout_TopView.png`: component side, with part positions and the wire runs drawn dashed.
- `08_Perfboard_Layout_BackView.png`: the solder side, mirrored, which is what you look at while soldering.

Board: 14 rows × 58 holes (about 3.6 × 14.7 cm). A hole is written **(row, column)**. Row 1 is the top row and column 1 is the left hole in the top view.
The connections were checked by script: every net is in one piece and no two nets touch.

## Order of work
1. Fit and solder the parts from the top view (low parts first, C1 and C3 last). Leave the leads long enough to lay wire across them.
2. Fit the 6 insulated jumpers J1–J6 on the **front** (component) side. Solder their ends on the back.
3. Flip the board and lay the 13 wire runs T1–T13. Use tinned copper wire (0.5–0.8 mm) pulled straight along the row. Solder it to every pad it covers. Thin insulated wire is safer if you are worried about bridges.
4. Check with a meter (below) before powering.

## Back-side wire runs (all lie along one row)
| Run | Row | From hole | To hole | Net |
|-----|-----|-----------|---------|-----|
| T1 | 3 | 3 | 15 | AC wire 1 (D3 cathode, D1 anode, transformer wire) |
| T2 | 6 | 3 | 8 | bridge GND (D3 anode, D4 anode, J1, C1−) |
| T3 | 6 | 11 | 21 | +15 V raw (C1+, D1 and D2 cathodes, C2+, U1 pin 1) |
| T4 | 6 | 24 | 26 | D5 anode 1 with J3 |
| T5 | 7 | 22 | 36 | **switch node** (U1 pin 2, D5 middle leg, L1a, L1b) |
| T6 | 8 | 5 | 27 | **star ground** (J1, C2−, J2, U1 pin 3, J3, D5 anode 2, J4) |
| T7 | 9 | 4 | 16 | AC wire 2 (D4 cathode, transformer wire, D2 anode) |
| T8 | 9 | 22 | 23 | FB pad (U1 pin 4 and J5) |
| T9 | 9 | 31 | 56 | +5 V out (L1a, L1b, C3+, C4, R1, J6, USB VBUS) |
| T10 | 10 | 20 | 21 | U1 pin 5 and J2 |
| T11 | 10 | 49 | 50 | LED node (R1 bottom, LED anode) |
| T12 | 11 | 27 | 56 | output GND (J4, C3−, C4, LED cathode, USB GND) |
| T13 | 13 | 23 | 54 | **FB sense run** (J5 to J6) |

## Insulated jumpers (front side)
| Link | From | To | Purpose |
|------|------|----|---------|
| J1 | (6,5) | (8,5) | input ground into the star run |
| J2 | (8,20) | (10,20) | U1 pin 5 ON/OFF to GND |
| J3 | (6,24) | (8,24) | D5's two anodes together |
| J4 | (8,27) | (11,27) | output ground run joins the star |
| J5 | (9,23) | (13,23) | FB pin 4 to the FB run |
| J6 | (13,54) | (9,54) | FB run to +5 V after C3 and C4 |

## Part placement
Same as the stripboard note (`06_Veroboard_Build_Note.md`): D3 (6,3)/(3,3), D1 (3,15)/(6,15), D4 (6,4)/(9,4), D2 (9,16)/(6,16), C1 + (6,11) − (6,8), C2 (6,19)/(8,19), U1 pins 1–5 at (6,21), (7,22), (8,21), (9,22), (10,21), D5 legs (6,26), (7,26), (8,26), L1a (7,31)/(9,31), L1b (7,36)/(9,36), C3 + (9,43) − (11,43), C4 (9,47)/(11,47), R1 (9,49)/(10,49), LED anode (10,50) cathode (11,50). AC wires go to (3,6) and (9,12), and the USB wires to (9,56) VBUS and (11,56) GND.
Diode bands are at the cathode end, as in the picture. U1's printed side faces left and D5's tab faces right.

## Noise choices
- The switch node (T5) is 15 holes long and touches only U1 pin 2, D5's middle leg and the two inductors.
- C2 is 2 holes from U1 pins 1 and 3.
- The star ground is T6. Input ground joins at its left end (J1) and output ground at its right end (J4).
- FB pin 4 is between two GND pins. Its run T13 is 6 rows from the switch node and senses +5 V after C3 and C4.
- L1a and L1b are 5 holes apart.
- U1's tab is GND and D5's tab is the switch node: no shared heatsink.

## Check before power-up
1. No continuity between +15 V (T3), switch (T5), GND (T6) and +5 V (T9) in any pair.
2. Continuity between T6 and T12 (via J4), and between T8 (FB pad) and T9 (via J5, T13 and J6).
3. Check diode bands, C1/C3 polarity and the LED leg.
4. Power-up: about 15–17 V DC on C1, and 4.75–5.25 V on the output before any phone is connected.

## To confirm with the real parts
RBD-3195 lead spacing is assumed to be 5.08 mm (2 holes). C3's body is assumed to be about 13 mm wide.
