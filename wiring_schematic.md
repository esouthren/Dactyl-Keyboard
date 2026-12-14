=====================================================================================
                                  LEFT HALF (Main / Master)
=====================================================================================

 [Host Computer USB Cable]
          
          ▼ (Plugs directly into the onboard USB-C receptacle)
 ┌─────────────────────────────────────────────────────────┐
 │ CH334F Mini 4-Port USB Hub Breakout  LCTL_T(KC_BSPC)g                        │
 └────────────────────────────┬────────────────────────────┘
                              
   ├── Downstream Port 1 (Hardwired to Left ItsyBitsy RP2040):
   │     ├── 5V   ───────────> ItsyBitsy VHI (5V Power Input)
   │     ├── GND  ───────────> ItsyBitsy GND
   │     ├── D-   ───────────> ItsyBitsy D- test pad (underside of board)
   │     └── D+   ───────────> ItsyBitsy D+ test pad (underside of board)
   │
   ├── Downstream Port 2 (Hardwired to Downstream USB-C Breakout):
   │     ├── 5V   ───────────> Downstream USB-C Breakout VBUS
   │     ├── GND  ───────────> Downstream USB-C Breakout GND
   │     ├── D-   ───────────> Downstream USB-C Breakout D-
   │     └── D+   ───────────> Downstream USB-C Breakout D+
   │
   └── Downstream Ports 3 & 4 ──> Unused / Spare Pads

 [Left 4x6 Key Matrix]
   ├── Rows [0..3] ──────────> Left ItsyBitsy GPIO 0, GPIO 1, GPIO 2, GPIO 3
   └── Cols [0..5] ──────────> Left ItsyBitsy GPIO 4, GPIO 5, GPIO 7, GPIO 9, GPIO 10, GPIO 11
                               *(Wiring order: Switch -> 1N4148 Diode Cathode -> Row Line)*

 [Left Reset Switch]
   └── Tactile Button ────────> Connected between ItsyBitsy RESET pin and GND pin

[Left PJ-320A TRRS Jack] 
├── Pin 4 (Tip) ──────────> Connected to GND Power Line (Safest for hot-plugging) 
├── Pin 3 (Ring 1) ───────> Left ItsyBitsy GPIO 12 (TX) 
├── Pin 2 (Ring 2) ───────> Left ItsyBitsy GPIO 13 (RX) 
└── Pin 1 (Sleeve) ───────> Connected to 5V (VHI) Power Line


========================================================================================
                                 RIGHT HALF (Secondary / Slave)
===============================================================================
[Right PJ-320A TRRS Jack] 
├── Pin 4 (Tip) ──────────> Right ItsyBitsy GND (Safest for hot-plugging) 
├── Pin 3 (Ring 1) ───────> Right ItsyBitsy GPIO 13 (RX) <-- Flipped from Left (TX -> RX) 
├── Pin 2 (Ring 2) ───────> Right ItsyBitsy GPIO 12 (TX) <-- Flipped from Left (RX -> TX) 
└── Pin 1 (Sleeve) ───────> Right ItsyBitsy VHI (5V Power)

 [Right 4x6 Key Matrix]
   ├── Rows [0..3] ──────────> Right ItsyBitsy GPIO 0, GPIO 1, GPIO 2, GPIO 3
   └── Cols [0..5] ──────────> Right ItsyBitsy GPIO 4, GPIO 5, GPIO 7, GPIO 9, GPIO 10, GPIO 
