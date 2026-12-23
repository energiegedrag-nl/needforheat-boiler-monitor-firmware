# TODO – needforheat-boiler-monitor-firmware

Open work for this repository. Done items are removed; what the firmware can do is in the [README](README.md#features).

Items that touch several repositories are written out in full in one *lead* repository; the others list them with a link (→). Keep the details up to date in the lead repository only.

## Now: needed to run at home this winter

- [ ] → Release workflow without the Windesheim signing key — see [needforheat-generic-firmware](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#unsigned)

## Soon: robustness and correctness

- [ ] <a id="bmtest"></a>**Test on a device.** The firmware builds with ESP-IDF 6 and the current generic firmware, but that version has not run on hardware yet. Check first whether the OpenTherm pins can work on a CoreInk with the current generic firmware: G18 and G23 are also the clock and data of the e-ink display, G34 is its MISO, and G21 is the I²C data line of the real-time clock.
- [ ] <a id="bmbugs"></a>**Errors in the OpenTherm code**, found while moving to ESP-IDF 6 (23-12-2026) and not changed there: the main loop handles messages only once per 5 minutes, although `sOT.process()` has to run continuously; `std::stof` on an empty value stops the program when only one of a pair of temperatures arrived; values that were not received are sent as -1; the buffers for 10 messages have no bounds check; the code sends `dwh__bool` where the README says `dhw__bool`.
- [ ] → Let generic and device-specific code share buttons — see [needforheat-generic-firmware](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#buttons)
- [ ] → Use the ESP-IDF certificate bundle — see [needforheat-generic-firmware](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#crtbundle)

## Later: features and ideas

- [ ] <a id="bmfw"></a>**Boiler monitor firmware backlog.** Aggregate several sensor values into one measurement (write a spec first); read on/off status through the OpenTherm splitter; detect wire functions with the new 4-wire splitter; investigate odd setpoints seen with some boiler/thermostat combinations; update the README and credit the DS18B20 library. Also affects: needforheat-boiler-monitor-hardware.
- [ ] → Finish the rename from Twomes to NeedForHeat (NFH) — see [needforheat-generic-firmware](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#rename)
- [ ] → CONTRIBUTING.md with the branching workflow — see [needforheat-generic-firmware](https://github.com/energiegedrag-nl/needforheat-generic-firmware/blob/main/TODO.md#contrib)
- [ ] → Fix links and errors in device manuals — see [needforheat-manuals](https://github.com/energiegedrag-nl/needforheat-manuals/blob/prd/TODO.md#manlinks)
- [ ] → BoilerBASE electronics — see [needforheat-boiler-monitor-hardware](https://github.com/energiegedrag-nl/needforheat-boiler-monitor-hardware/blob/main/TODO.md#bmpcb)
- [ ] → Other boiler protocols — see [needforheat-boiler-monitor-hardware](https://github.com/energiegedrag-nl/needforheat-boiler-monitor-hardware/blob/main/TODO.md#protocols)
