# João Pedro Veiga (VeigaPunk)

**Email:** jpveigao10@gmail.com  
**GitHub:** https://github.com/VeigaPunk  
**X:** @oraccapp  

## Focus
Hardware/firmware reverse engineering, embedded systems, PCB/schematic review, agent tooling.

## Challenge
comma.ai **Harness Tester Challenge** (hardware leaderboard)  
- 40-bug writeup with netlist evidence: https://github.com/VeigaPunk/harness-tester-bugs-veigapunk  
- Priority 25 show-stoppers: https://github.com/VeigaPunk/harness-tester-bugs-veigapunk/blob/master/PRIORITY_25.md  
- Submitted via official Google Form under GitHub **VeigaPunk**

## Selected findings (netlist-verified)
- GPS UART wired TX–TX / RX–RX (not crossed)
- I2C SDA pull-down (R3 to GND) instead of pull-up
- Reverse-polarity MOSFET source/drain swapped
- NEO-M8N VDD_USB tied to GND
- Firmware: missing cy.begin(), reset stuck low, OR pass logic, 1<<i overflow, inverted button

## Other
Active on multi-agent research tooling and open competitions (HF / ICML agent repro org member).
