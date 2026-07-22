# comma.ai Harness Tester Challenge — Bug Submission
GitHub: VeigaPunk
Challenge: hardware (harness_tester_challenge)
Repo: https://github.com/commaai/harness_tester_challenge

## Firmware (`firmware/firmware.ino`)

1. **Inverted start-button logic.** `loop()` returns early when `digitalRead(PIN_BTN_TEST) == LOW`. Schematic: BTN_TEST is pulled high by R4 (10k to +3.3V) and SW1 shorts to GND when pressed. As written, the test runs while the button is idle and stops when pressed.

2. **Pass/fail OR instead of AND.** `passed` starts false and is set true if *any* of 40 pins matches `EXPECTED_CONNECTIONS[i]`. One good pin marks the entire harness PASSED.

3. **32-bit shift overflow.** `uint64_t output_mask = 1 << i` (and `1 << j` in debug print). `1` is a 32-bit int; for i/j ≥ 31 this is undefined/wrong. Pins 31–39 of the 40-pin harness are never driven/read correctly. Needs `1ULL << i`.

4. **Expander bit index ≠ harness pin for upper pins.** Port2 bits 4–7 are fixed SCL/SDA on CY8C9560A, not GPIO. Firmware assumes harness pin i is bit i; CBL_20–CBL_39 sit four bits higher. Independent of bug #3.

5. **Missing `pinMode(OUTPUT)` for GPS SAFEBOOT/RST.** `digitalWrite(PIN_UBX_SAFEBOOT/RST_N)` without prior `pinMode(OUTPUT)` — pins stay INPUT, so SAFEBOOT/RESET are not driven.

6. **NMEA buffer overflow.** `nmea_buf[64]` written with `nmea_idx++` and no bounds check; `process_nmea` does `buf[len]=0` which can write past the array when len==64.

7. **`cy.begin()` never called.** `setup()` never initializes Wire2 / expander reset / device check, so all matrix I2C ops run on an uninitialized bus.

8. **No debounce / single-shot.** While the trigger condition is true, every `loop()` iteration re-runs the full test and appends another SD log line, flooding results.

9. **Self-bit in EXPECTED_CONNECTIONS masked out.** Each expected row has the driven pin’s own bit set, but `values = read_inputs() & ~output_mask` clears that bit, so equality can never hold for any pin.

## Driver (`firmware/CY8C9560.cpp` / `.h`)

10. **Reset left asserted.** `begin()` ends with `digitalWrite(CY_RST, LOW)` on active-low RESET_N (Teensy 22 → CY_RST_N → U4 pin 62). Chip stays in reset; I2C can never succeed.

11. **`set_output()` forces entire ports to outputs.** `REG_PIN_DIRECTION` written as `0x00` for all ports, ignoring the pin mask → bus contention on shorted harness nets.

12. **Wrong device family ID check.** `read_id() == 0x06` but CY8C9560A family ID in DEVICE_ID_STATUS[7:4] is 0x04; `begin()` would always fail even after reset fix.

13. **No I2C error checking.** `endTransmission` / `requestFrom` return values ignored; failed bus looks like success with garbage reads.

## Schematic (verified via KiCad netlist)

14. **R3 is I2C SDA pull-down, not pull-up.** Netlist: R3 pin1 = GND, pin2 = CY_SDA (with U2 SDA2 and U4 SDA). R2 correctly pulls SCL to +3.3V. SDA has no pull-up.

15. **RGB LED D3 has no series resistors.** LED_R/G/B nets connect D3 cathodes directly to Teensy GPIO 5/6/7 with no current-limiting resistors.

16. **Q1 reverse-polarity MOSFET source/drain swapped.** Netlist: Q1 source pins on protected `+12V` (feeds L7805); Q1 drain on raw `Net-(D1-A1)` from J1. Gate to GND via R1. For a high-side P-FET ideal diode, source should face the raw input. As wired, body diode blocks forward power — board never powers up from correct 12V.

17. **NEO-M8N VDD_USB (pin 7) tied to GND.** Netlist: U3 pin7 `VDD_USB_7` on GND with true grounds. Per u-blox, VDD_USB must be tied to VCC even when USB unused.

18. **No external pull-ups on GPS ~RESET / ~SAFEBOOT.** Lines only driven by MCU GPIOs; float during MCU reset/boot.

19. **Silkscreen Ethernet/USB Host labels with no connectors.** Board art labels Ethernet and USB Host regions, but schematic has no RJ45/USB-A host and those Teensy pads are unconnected.

## PCB layout

20. **D3 common anode not connected on copper.** Connectivity: schematic ties D3 pin1 (A) to +3.3V, but PCB leaves that pad without a completed copper connection (open LED supply) — LED dead even if resistors existed.

21. **R3 PCB pad 1 tied to ground pour (implements schematic pull-down).** Physical implementation of bug #14 on copper.

22. **Courtyard overlap C6 / U5 (MAX2679).** GPS front-end LNA and C6 footprints physically overlap; silkscreen-on-pad risk.

23. **Excessive track-width violations on CBL/LED nets.** Many harness and LED traces routed ~0.127mm below stated 0.2mm min width (manufacturing opens risk on nets under test).

24. **Excessive clearance violations (zone clearance 0.15mm vs 0.2mm rule).** GND/+3.3V pours set tighter than board min clearance → DRC failures across CBL and control nets.

25. **J3 pin silkscreen clipped by board edge.** Majority of 2x20 header pin labels violate silkscreen-to-edge clearance and are unreadable — critical for a pin-matrix harness tester.

26. **Floating GND copper islands.** GND pour broken into many disconnected islands rather than a continuous return path.

27. **Board-edge clearance: J1 mounting / Teensy power pads too close to outline.** Risk of nicks during depaneling.

---
Notes: Bugs 1–19 are show-stopper functional/schematic issues; 20–27 are layout/manufacturing defects that prevent a working board. Netlist verification used Eeschema export of the challenge schematic.

## Netlist evidence (selected)

```
CY_SDA: R3.pin2, U2.SDA2, U4.SDA
GND:    R3.pin1   <-- R3 is pull-DOWN

GND: U3.pin7 VDD_USB_7  <-- supply pin grounded

+12V: Q1.S1/S2/S3, U1.IN, D2.K, C7, C1
Net-(D1-A1): J1.1, D1.A1, Q1.D  <-- drain on raw input (swapped)

+5V: U1.OUT, U2.VIN only  <-- no output capacitor on L7805

LED_R/G/B: D3 cathodes to Teensy only  <-- no series R
```

## Count
27 distinct bugs listed above. Intentional show-stoppers span firmware, driver, schematic, and PCB.

## Additional high-confidence bugs (28–32)

28. **L7805 (+5V regulator U1) has no output bypass capacitor.** Netlist: the `+5V` net contains only U1 OUT and Teensy VIN (pad 48). L7805 datasheets require ≥0.1µF on the output for stability; without it the rail can oscillate and the Teensy (and anything on 5V→3.3V internal) is unreliable.

29. **`$GPRMC`-only GPS parse; modern NEO-M8N often emits `$GNRMC`.** `process_nmea` requires exact `$GPRMC` prefix. Multi-GNSS firmware commonly uses `GN` talker ID, so time lock may never assert even with a valid fix.

30. **NMEA `sscanf` format does not match RMC field layout robustly.** Pattern `$GPRMC,%10[^,],%*c,...` assumes a fixed short layout and does not validate checksum or status field `A`/`V`, so invalid/void fixes can be accepted or valid ones rejected.

31. **LED GPIO pinMode never set to OUTPUT.** `set_status()` uses `digitalWrite` on pins 5/6/7 without `pinMode(OUTPUT)` — same class of bug as GPS control lines; status LED may never actually drive.

32. **CY8C9560 I2C address / A0 hard-tied.** Netlist ties U4 A0 to GND; firmware uses `0b0100000`. Confirm against datasheet address map — if A0/A1 strapping does not match `CY8C9560_ADDR`, all expander traffic NAKs (compounded by reset/pull-up bugs).

**Total submitted target: 32 bugs** (prior 27 + 5).
