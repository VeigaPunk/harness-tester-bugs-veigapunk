# Harness tester — 25 high-confidence intentional bugs (VeigaPunk)

Only show-stoppers / hard functional defects. Netlist = KiCad Eeschema export of challenge schematic.

## Firmware / driver (13)

1. **`cy.begin()` never called** — expander never init.  
2. **Reset left asserted** — `begin()` ends CY_RST LOW on active-low RESET_N.  
3. **Device ID check `0x06` vs family `0x04`** (CY8C9560A).  
4. **`set_output()` forces all ports OUTPUT** (direction 0x00) — bus contention.  
5. **`set_pd_inputs()` forces all ports INPUT** (direction 0xFF) — undoes drive pin.  
6. **`1 << i` overflow** for pins ≥31.  
7. **OR pass/fail** — any pin match ⇒ harness PASS.  
8. **Button polarity inverted** (active-low R4; return on LOW).  
9. **LED pins never `pinMode(OUTPUT)`**.  
10. **GPS SAFEBOOT/RST never `pinMode(OUTPUT)`**.
10b. **SAFEBOOT held LOW permanently** — `digitalWrite(PIN_UBX_SAFEBOOT, LOW)` asserts active-low ~SAFEBOOT, so module (when driven) stays in safeboot, not normal NMEA mode.  
11. **FAILED LED wiped** each loop by `set_status(GOOD)` while time_fixed.  
12. **EXPECTED self-bits vs `~output_mask`** — equality impossible.  
13. **NMEA buffer overflow / OOB null** (64-byte + `buf[len]=0`).

## Schematic netlist (7)

14. **R3 SDA pull-down** — R3.1=GND, R3.2=CY_SDA (+ U2 SDA2, U4 SDA). R2 SCL correctly to +3.3V.  
15. **GPS UART not crossed** — UBX-TXD = Teensy TX1 + module TXD; UBX-RXD = RX1 + RXD.  
16. **VDD_USB (U3.7) → GND**.  
17. **Q1 reverse-polarity FET S/D swapped** — sources on protected +12V; drain on raw J1.  
18. **RGB LED no series resistors** — cathodes to GPIO only.  
19. **No pull-ups on GPS ~RESET / ~SAFEBOOT**.  
20. **Port2 bits 4–7 are SCL/SDA not GPIO** — linear pin index wrong for upper harness pins.

## PCB / power (5)

21. **R3 copper implements pull-down** (I2C dead on fabbed board).  
22. **L7805 high dissipation** on DPAK, no heatsink (~7 V drop).  
23. **+3.3V only from Teensy LDO** (~250 mA) feeding GPS + expander + LNA.  
24. **C6 / MAX2679 courtyard overlap**.  
25. **J3 pin silkscreen clipped** by board edge (critical connector labels).

### Netlist evidence
```
UBX-TXD: U2.TX1 + U3.TXD
UBX-RXD: U2.RX1 + U3.RXD
CY_SDA:  R3.2 + U2 + U4; R3.1 = GND
GND:     U3.VDD_USB
+12V:    Q1.S*; raw: Q1.D + J1
```

**Also:** SAFEBOOT forced low = intentional boot-mode brick independent of pinMode.

Form: VeigaPunk · hardware · show on leaderboard: yes  
Full 40-item table: VeigaPunk_Harness_Tester_Bugs.xlsx  

26. **LNA_EN floating** (U3 pin14 unconnected) while MAX2679 front-end is present — incomplete RF enable path.
