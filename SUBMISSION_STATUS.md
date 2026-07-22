# Submission status — VeigaPunk harness_tester_challenge

**Updated:** 2026-07-22T14:48:00Z

## Identity
- GitHub: **VeigaPunk**
- Email: jpveigao10@gmail.com
- Track: hardware / harness_tester_challenge

## Package
- **49+** documented bugs (CSV/XLSX + BUGS.md)
- Netlist-verified show-stoppers: R3 SDA pull-down, GPS TX–TX, VDD_USB→GND, Q1 S/D swap, cy.begin never called, RESET held, 1<<i UB, OR pass logic, U4 100-pin vs 68-pin, SAFEBOOT held LOW, etc.
- Public repo: https://github.com/VeigaPunk/harness-tester-bugs-veigapunk
- Gist: https://gist.github.com/VeigaPunk/bf5fda754aa2b2651ee94bc5d2403490
- HF: https://huggingface.co/datasets/VeigaPunk/comma-harness-tester-bugs

## Form
Google Form https://forms.gle/US88Hg7UR6bBuW3BA submitted (48+ bugs, show on LB: yes). Confirmation HTML in repo.
Multiple resubmits OK per challenge rules.

## Leaderboard
Live top = **24** (AnasMalas / LK 👑). VeigaPunk not yet graded onto LB.
Self-serve website PR #334 **closed** by adeeb without merge → staff form→grade is the path.

## Ask
Please grade VeigaPunk form submission and post bugs count on https://comma.ai/leaderboard#harness_tester_challenge .
Priority for validation: critical list in PRIORITY_25.md / BUGS.md items 1–16 + package U4.
