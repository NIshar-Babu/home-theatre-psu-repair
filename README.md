# Home Theatre Power Supply Repair & Custom Rectifier Rebuild

[![YouTube Short](https://img.shields.io/badge/YouTube%20Short-Video-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/shorts/V3ipkwj8jac)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat)](LICENSE)

> **Safety Warning:** This project involves a mains-powered (220VAC) audio unit. Mains voltage can cause fatal electric shock. No mains build steps, mains wiring diagrams, or reproduction instructions are provided.

## Overview
Diagnostic fault-finding and rectifier stage rebuild for a non-working home-theatre subwoofer/speaker unit. Using a digital multimeter in diode-test mode, shorted rectifier diodes were identified on the internal power board. A replacement rectifier and filter stage was built on zero PCB (perfboard), wired to the internal step-down transformer secondary and control panel rails, and verified with audio playback.

- **Video Demonstration:** [YouTube Short (@TinkerVolt)](https://www.youtube.com/shorts/V3ipkwj8jac)
- **Safety Notice:** [SAFETY.md](SAFETY.md)

## Photos
| Full Setup | Circuit Close-Up | Working Output |
| --- | --- | --- |
| <img src="home-theatre_setup.jpg" width="220" alt="Full setup" /> | <img src="home-theatre_circuit.jpg" width="220" alt="Circuit close-up" /> | <img src="home-theatre_output.jpg" width="220" alt="Working output" /> |

## Observed Hardware & Tools
- Internal step-down transformer (9VAC secondary label)
- Zero PCB / perfboard
- 4x 1N4007 rectifier diodes (full-wave bridge)
- Electrolytic filter capacitors, 5.1V Zener diodes, and current-limiting resistors
- Existing 5V control panel supply board
- Digital multimeter and soldering iron

## Diagnostic & Verification Summary
1. Confirmed the unit failed to power on from the mains switch.
2. Disassembled the rear/bottom panel to access the transformer and internal PCBs.
3. Probed the rectifier stage with a digital multimeter and identified shorted diodes.
4. Built a replacement rectifier/filter stage on perfboard and reconnected the transformer secondary and panel rails.
5. Connected a phone audio source and verified working audio playback.
