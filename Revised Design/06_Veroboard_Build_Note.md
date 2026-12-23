# Veroboard (stripboard) build note — USB charger

Image: `06_Veroboard_Layout.png` (top/component view, strips run left to right).
Board: 14 strips × 58 holes (about 3.6 × 14.7 cm). Cut it from a larger stripboard. No fuses.
A hole is written **(strip row, column)**, e.g. (6,21). Row 1 is the top strip, column 1 is the left hole.
The layout was checked by script: no two nets are joined, and every net is in one piece.

## Order of work
1. **Make all 15 cuts first** (X1–X15). Drill the named hole with a 3–4 mm bit until the copper is gone all round the hole. Nothing is soldered into a cut hole. Look at each cut under a light, or check it with a meter.
2. Fit the 6 insulated links J1–J6.
3. Fit parts low to high: diodes, R1, C2, C4, U1, D5, L1a, L1b, LED, C3, C1.
4. Solder the 12 V AC wires, then the two USB wires, then check with a meter before the first power-up.

## Cut list
| # | Hole | Why |
|---|------|-----|
| X1 | (3,2) | ACA strip, left end |
| X2 | (3,16) | ACA strip, right end |
| X3 | (9,3) | ACB strip, left end |
| X4 | (9,17) | ACB strip, right end |
| X5 | (6,9) | splits bridge GND (left) from +15 V raw (right), under C1 |
| X6 | (6,22) | +15 V strip ends after U1 pin 1 |
| X7 | (7,21) | switch strip starts at U1 pin 2 |
| X8 | (7,37) | switch strip ends after L1b |
| X9 | (8,28) | GND star strip ends just past J4 |
| X10 | (9,21) | FB pad, left end |
| X11 | (9,26) | FB pad, right end (pad is holes 22–25) |
| X12 | (10,48) | LED node, left |
| X13 | (10,51) | LED node, right |
| X14 | (13,22) | FB trace, left end |
| X15 | (13,55) | FB trace, right end |

## Link / jumper list (insulated wire)
| Link | From | To | Purpose |
|------|------|----|---------|
| J1 | (6,5) | (8,5) | input ground into the star strip (black) |
| J2 | (8,20) | (10,20) | U1 pin 5 ON/OFF to GND (black) |
| J3 | (6,24) | (8,24) | ties D5's two anodes together (black) |
| J4 | (8,27) | (11,27) | output ground strip joins the star (black) |
| J5 | (9,23) | (13,23) | FB pin 4 to the FB trace on row 13 (green) |
| J6 | (13,54) | (9,54) | FB trace to +5 V after C3 and C4 (green) |

## Part placement
| Part | Holes | Notes |
|------|-------|-------|
| D3 | (6,3) anode, (3,3) cathode | band (cathode) at row 3 |
| D1 | (3,15) anode, (6,15) cathode | band at row 6 |
| D4 | (6,4) anode, (9,4) cathode | band at row 9 |
| D2 | (9,16) anode, (6,16) cathode | band at row 6 |
| C1 2200 µF 35 V | + (6,11), − (6,8) | stands in the middle of the bridge diamond; long leg is + |
| C2 100 nF | (6,19), (8,19) | 2 holes from U1 pins 1 and 3 |
| U1 LM2596T-5.0 | pin 1 (6,21), 2 (7,22), 3 (8,21), 4 (9,22), 5 (10,21) | printed side faces left, tab faces right. Splay the legs to the 2.54 mm holes, zig-zag fashion |
| D5 MBR460CT | (6,26), (7,26), (8,26) | outer legs are anodes (GND), middle leg is the cathode. Tab faces right |
| L1a | (7,31), (9,31) | RBD-3195 100 µH |
| L1b | (7,36), (9,36) | RBD-3195 100 µH, 5 holes from L1a so the bodies do not touch |
| C3 470 µF 50 V | + (9,43), − (11,43) | |
| C4 100 nF | (9,47), (11,47) | |
| R1 1 kΩ | (9,49), (10,49) | stand it upright |
| D6 LED | anode (10,50), cathode (11,50) | long leg is the anode |
| 12 V AC wire 1 | (3,6) | either transformer wire (centre tap or one end) |
| 12 V AC wire 2 | (9,12) | the other one |
| USB VBUS wire | (9,56) | to USB-A pin 1 |
| USB GND wire | (11,56) | to USB-A pin 4; short D+ and D− (pins 2 and 3) together at the socket |

## Noise choices in this layout
- The switch node is strip row 7, only 15 holes long, and touches only U1 pin 2, D5's middle leg and L1a/L1b.
- C2 sits 2 holes from U1 pins 1 and 3.
- The star ground is strip row 8 (C2−, U1 pin 3, D5 anodes). Input ground joins at its left end (J1) and output ground joins at its right end (J4).
- FB pin 4 sits between two GND pins. Its wire and trace run on row 13, six strips below the switch node, and sense +5 V after C3 and C4.
- L1a and L1b are 5 holes apart. Coupling between them is harmless, but keep a small air gap.
- U1's tab is GND and D5's tab is the switch node. Do not put both on one heatsink.

## Check before power-up
1. Meter on continuity: no beep between +15 V (row 6, right of X5) and GND (row 8), between switch (row 7) and GND, or between +5 V (row 9, right of X11) and GND (row 11). Do the same for each pair of nets.
2. The FB pad (row 9, holes 22–25) must **not** beep to the +5 V strip until J5 and J6 are in; with them in, it must.
3. Check the diode bands, C1/C3 polarity and the LED leg against the table.
4. Power-up: 12 V AC should read about 12–14 V AC at C1's strips; C1 about 15–17 V DC; output 4.75–5.25 V before any phone is connected.

## Things to confirm with the real parts
- RBD-3195 lead spacing is assumed to be 5.08 mm (2 holes). If it is 7.62 mm (3 holes), move each inductor's lower lead to row 10 and extend the +5 V link accordingly, or tell me and I will redraw.
- C3 is drawn 13 mm wide; if the body is wider, shift C3/C4/R1/LED right by one or two holes (board has room to column 58).
- LM2596T legs: the leads are staggered at 1.7 mm. Splay them gently to fit the holes; do not force them.
