# HackerBox 0066 | Radio Star

Status: **researched only** (2026-12-12). No assembly or testing confirmed.

Official sources:
- https://hackerboxes.com/products/hackerbox-0066-radio-star
- https://www.instructables.com/HackerBox-0066-Radio-Star/

## Included
FM TEA5767 receiver kit and 3 W / 4 ohm speaker; Heltec LoRa32 OLED module and SMA dipole; 915 MHz ground-plane antenna kit. Goodies: collectible card, two stickers, laser-cut phone stand.

## Activities (planning estimates)
1. FM receiver: 45–120 min; likely through-hole soldering; power source and soldering tools required; no Mac software normally needed. Verify local station reception.
2. Heltec board and OLED: 45–90 min; USB data cable and Arduino IDE; no initial soldering. Confirm board revision and serial bridge drivers. https://www.arduino.cc/en/software ; https://docs.heltec.org/
3. Wi-Fi: 30–90 min; same board and Arduino IDE; no soldering. Verify network scans and supported network modes.
4. Bluetooth: 30–90 min; same board and Arduino IDE; no soldering. Verify compatibility with the exact ESP32 variant and exchange or scan test data.
5. LoRa packets: 45–120 min; supplied dipole; second compatible LoRa board needed for over-the-air verification; no soldering. https://github.com/jgromes/RadioLib
6. 915 MHz ground-plane antenna: 30–75 min; cutters, ruler, possibly soldering tools; quarter wavelength in free space 81.9 mm; verify kit dimensions and connector construction in official guide.

The six activities above are the current coverage baseline, not six independently supplied hardware projects. Wi-Fi and Bluetooth are separate experiments using the same Heltec board.

## Research limitations
The full Instructables step text was inaccessible during this pass. Exact wiring, components, board revision, solder joint counts and assembly instructions are not verified. Do not treat planning estimates as official specifications.

## Progress
No builds attempted or completed based on available evidence.
