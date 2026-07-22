# comma.ai Harness Tester Challenge — Bugs (VeigaPunk)

Under test: https://github.com/commaai/harness_tester_challenge  
Identity: **VeigaPunk** · Challenge: **hardware**  
Method: firmware review + KiCad Eeschema netlist (intentional show-stoppers).

---

## Firmware (`firmware.ino`)

1. **Inverted start button.** `digitalRead==LOW` returns (idle); active-low button with R4 pull-up means test runs when not pressed.
2. **OR pass/fail.** Any single pin match sets `passed=true` for the whole harness.
3. **`1 << i` overflow** for pins ≥31 (need `1ULL`); same in debug print.
4. **`cy.begin()` never called** — expander/I2C never started.
5. **GPS SAFEBOOT/RST without `pinMode(OUTPUT)`.**
6. **NMEA buffer overflow / OOB** (`nmea_buf[64]`, `buf[len]=0`).
7. **`$GPRMC` only** — misses `$GNRMC` from NEO-M8N multi-GNSS.
8. **No debounce/single-shot** — SD log flood.
9. **EXPECTED self-bits vs `~output_mask`** — match never possible.
10. **MSB vs LSB bit-order** in `EXPECTED_CONNECTIONS` vs `1<<i`.
11. **LED GPIOs never `pinMode(OUTPUT)`.**

## Driver (`CY8C9560.*`)

12. **Reset left asserted** (ends LOW on active-low RESET_N).
13. **`set_output()` sets all pins to outputs** (direction 0x00), ignores mask.
14. **Device ID check 0x06 vs 0x04** (CY8C9560A).
15. **No I2C error handling.**
16. **Linear bit index wrong for CBL_20+** (Port2 mid bits are SCL/SDA, not GPIO).

## Schematic (netlist)

17. **R3 = SDA pull-down** (pin1 GND, pin2 CY_SDA). SCL R2 correctly to +3.3V.
18. **GPS UART not crossed (show-stopper).**  
    - `UBX-TXD` = Teensy **TX1** + module **TXD**  
    - `UBX-RXD` = Teensy **RX1** + module **RXD**  
    Should be TX↔RX. NMEA never reaches MCU.
19. **VDD_USB (U3.7) → GND** (must be VCC).
20. **Q1 source/drain swapped** for reverse-polarity P-FET (sources on protected +12V, drain on raw J1 input).
21. **RGB LED: no series resistors** (cathodes direct to GPIO).
22. **No idle pull-ups on GPS ~RESET/~SAFEBOOT.**
23. **Silkscreen Ethernet/USB Host** without connectors / nets.

## PCB

24. **R3 copper implements pull-down** (breaks I2C on fabbed board).
25. **C6↔U5 (MAX2679) courtyard overlap.**
26. **Sub-minimum track widths (~0.127mm)** on many CBL/LED nets.
27. **Zone clearance 0.15mm < board 0.2mm rule** → clearance spam on pours.
28. **J3 pin silkscreen clipped** by board edge.
29. **Disconnected GND copper islands.**
30. **Board-edge clearance** issues at J1 / Teensy power pads.

---

## Netlist evidence

```
UBX-TXD: U2 pin3 TX1 + U3 pin20 TXD     // TX–TX wrong
UBX-RXD: U2 pin2 RX1 + U3 pin21 RXD     // RX–RX wrong
CY_SDA:  R3.2 + U2.SDA2 + U4.SDA; R3.1=GND
GND:     U3 pin7 VDD_USB
+12V:    Q1 S1/S2/S3; raw Net-(D1-A1)=Q1.D + J1
LED_R:   D3.RK + U2 pin7 only
```

**Total: 30 bugs.** Highest-priority for validation: 17, 18, 20, 1–5, 12–13, 21.
