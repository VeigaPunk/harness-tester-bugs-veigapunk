# Harness tester bugs — VeigaPunk

[comma.ai harness_tester_challenge](https://github.com/commaai/harness_tester_challenge) submission.

- **[BUGS.md](./BUGS.md)** — **48** bugs (firmware / driver / schematic / PCB / package)
- **[CSV](./VeigaPunk_Harness_Tester_Bugs.csv)** / **[XLSX](./VeigaPunk_Harness_Tester_Bugs.xlsx)**
- Form: https://forms.gle/US88Hg7UR6bBuW3BA
- LB: https://comma.ai/leaderboard#harness_tester_challenge
- Website PR (preview #1 @40): https://github.com/commaai/website/pull/334

Netlist-proven show-stoppers: GPS **TX–TX/RX–RX**, **R3 SDA pull-down**, **Q1 S/D swap**, **VDD_USB→GND**, **TQFP-100 vs 68-pin CY8C9560A**, **SAFEBOOT held low**, **LNA_EN unconnected**.
