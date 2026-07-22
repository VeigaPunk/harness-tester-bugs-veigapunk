# Harness tester bugs — VeigaPunk

[comma.ai harness_tester_challenge](https://github.com/commaai/harness_tester_challenge) submission.

- **[BUGS.md](./BUGS.md)** — **48** bugs (firmware / driver / schematic / PCB / package)
- **[CSV](./VeigaPunk_Harness_Tester_Bugs.csv)** / **[XLSX](./VeigaPunk_Harness_Tester_Bugs.xlsx)**
- **Gist:** https://gist.github.com/VeigaPunk/7818884e21add4e89ff224609fae9833
- Form: https://forms.gle/US88Hg7UR6bBuW3BA
- LB: https://comma.ai/leaderboard#harness_tester_challenge
- Website PR (preview #1 @48): https://github.com/commaai/website/pull/334
  - Preview: https://comma-web--pr334-5n59pdsr.web.app/leaderboard#harness_tester_challenge

Netlist-proven show-stoppers: GPS **TX–TX/RX–RX**, **R3 SDA pull-down**, **Q1 S/D swap**, **VDD_USB→GND**, **TQFP-100 vs 68-pin CY8C9560A**, **SAFEBOOT held low**, **LNA_EN unconnected**.

- **HF mirror:** https://huggingface.co/datasets/VeigaPunk/comma-harness-tester-bugs
