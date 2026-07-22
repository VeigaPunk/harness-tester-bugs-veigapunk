# comma.ai Harness Tester Challenge — Bugs (VeigaPunk)

**Repo:** https://github.com/commaai/harness_tester_challenge  
**Identity:** VeigaPunk · **Track:** hardware  
**Method:** firmware source + KiCad netlist (Eeschema export). Prefer show-stoppers.

---

## Critical — board / test cannot work

1. **`cy.begin()` never called** (`setup`) — Wire2 / expander never initialized.  
2. **Expander reset left asserted** (`CY8C9560::begin`) — ends `CY_RST` LOW on active-low RESET_N → permanent reset.  
3. **R3 is I2C SDA pull-down** (netlist: R3.1=GND, R3.2=CY_SDA with U2/U4). R2 correctly pulls SCL to +3.3V. Bus broken.  
4. **GPS UART not crossed** (netlist):  
   - `UBX-TXD` = Teensy TX1 + NEO-M8N **TXD**  
   - `UBX-RXD` = Teensy RX1 + NEO-M8N **RXD**  
   TX–TX and RX–RX; NMEA never arrives.  
5. **VDD_USB (U3 pin7) → GND** (netlist). Must be VCC per u-blox.  
6. **Q1 reverse-polarity FET S/D swapped** — sources on protected `+12V`, drain on raw J1 input; gate to GND via R1. High-side ideal diode inverted → body diode blocks power.  
7. **RGB LED: no series resistors** — cathodes direct to GPIO 5/6/7.  
8. **`1 << i` overflow** for pins ≥31 (need `1ULL`); pins 31–39 broken.  
9. **Pass/fail OR not AND** — any one pin match ⇒ harness PASS.  
10. **Button polarity inverted** — active-low with R4; code returns on LOW so test runs when idle.  
11. **`set_output()` forces all ports OUTPUT** (`REG_PIN_DIRECTION=0x00`) → contention on shorted harness pins.  
12. **`set_pd_inputs()` writes DIRECTION=0xFF for all ports** — overwrites the driven pin back to input (fights set_output).  
13. **Device ID check `0x06` vs CY8C9560A family `0x04`**.  
14. **LED pins 5/6/7 never `pinMode(OUTPUT)`**.  
15. **GPS SAFEBOOT/RST never `pinMode(OUTPUT)`**.

## High — wrong results / silent failures

16. **FAILED LED wiped every loop** — after test, `set_status(GOOD)` runs at top of loop while `time_fixed` (line ~135), so FAIL is invisible.  
17. **EXPECTED_CONNECTIONS self-bits vs `~output_mask`** — match structurally impossible.  
18. **MSB vs LSB bit-order** in expected matrix vs `1<<i`.  
19. **Port2 bits 4–7 are SCL/SDA not GPIO** — linear pin index wrong for CBL_20+.  
20. **NMEA buffer overflow + OOB null** (`nmea_buf[64]`, `buf[len]=0`).  
21. **`$GPRMC` only** — misses `$GNRMC`.  
22. **No GPRMC A/V validity check** — void fixes accepted.  
23. **No NMEA checksum check**.  
24. **No settle delay** after reconfiguring expander before `read_inputs`.  
25. **Drive-mode bits not cleared** when switching STRONG/PULL_DOWN modes.  
26. **I2C errors ignored** (`endTransmission` / `requestFrom` / `Wire.read()==-1`).  
27. **No button debounce / single-shot** — multi-fire + SD flood.  
28. **Time frozen after first fix** — `time_fixed` never updates utc/date again.  
29. **SD init failure infinite loop** with no LED (if init fails before status pins configured as outputs).

## Schematic / PCB

30. **No pull-ups on GPS ~RESET/~SAFEBOOT** (float at boot).  
31. **L7805 thermal** — ~7V drop × load; DPAK, no heatsink path for continuous duty.  
32. **+3.3V from Teensy LDO only** (~250mA) for expander+GPS+LNA — budget risk.  
33. **CY8 Vdd decoupling weak** (only 100n near multi-Vdd pins; no bulk).  
34. **Silkscreen Ethernet/USB Host** without connectors.  
35. **C6 / U5 (MAX2679) courtyard overlap**.  
36. **Sub-min track widths (~0.127mm)** on many CBL nets.  
37. **Zone clearance 0.15mm vs 0.2mm design rule**.  
38. **J3 silkscreen clipped** by board edge.  
39. **Fragmented GND copper islands**.  
40. **Board-edge clearance** at J1 / Teensy power pads.

---

## Netlist evidence (smoking guns)

```
UBX-TXD: U2.pin3 (TX1) + U3.pin20 (TXD)   // TX–TX
UBX-RXD: U2.pin2 (RX1) + U3.pin21 (RXD)   // RX–RX
CY_SDA:  R3.2 + U2.SDA2 + U4.SDA ; R3.1 = GND
GND:     U3.pin7 VDD_USB
+12V:    Q1 S1/S2/S3 ; raw Net-(D1-A1) = Q1.D + J1
LED_R:   D3.RK + U2.pin7 (no series R)
```

**Total: 40 bugs.** Prioritize 1–15 for validation.

## Additional netlist note (41)

41. **NEO-M8N LNA_EN (pin 14) left unconnected** — external MAX2679 path present but module LNA_EN not tied to RF path / enable as u-blox integration examples often require; RF gain path incomplete independent of UART brick.
