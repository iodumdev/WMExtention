# Experimental TWI reliability: validation plan

This file accompanies the experimental `experimental/twi-reliability` branch.
All checks below are **pending physical-hardware validation**. Passing the
Arduino Uno compile workflow is not evidence that Wii Remote / SNES Mini
communication works on real hardware.

## Changes and rationale

1. **Register pointer** — The Wii extension exposes a 256-byte I2C register
   window (0x00–0xFF). A byte-sized register pointer wraps at the end of
   that window instead of indexing outside `twi_reg[256]`. Both reads and
   writes are affected, and they require regression tests.
2. **Bus error** — On `TW_BUS_ERROR`, abandon the incomplete transaction
   and use `TWSTO | TWINT` to return the AVR TWI peripheral to unaddressed
   slave mode, preserving interrupt and ACK enables.
3. **Volatile report writes** — Both `WMExtention::newAction()` and the
   legacy C function `wm_newaction()` now write all eight report bytes
   through the volatile-qualified `twi_reg` lvalue. These writes are
   **not an atomic eight-byte snapshot**; the usual usage is to call
   `newAction()` from the I2C request callback, which runs in the ISR.
4. **Calibration** — `wm_init()` now copies the complete 32-byte
   `cal_data` block to registers 0x20–0x3F. Callers of the C-level
   `wm_init()` must supply at least 32 bytes (the C++ wrapper already
   does so).
5. **Encryption** — The key-generation and byte transform algorithms are
   unchanged. The unmatched-key loop result (`idx == 7`) uses the two
   final substitution tables (`sboxes[8]` and `sboxes[9]`), which are
   within the 10-entry table. Verify protocol behaviour before altering
   this path.

## Tests to perform on real hardware

- Verify extension detection / ID read at register `0xFA` on both Wii
  Remote and SNES Mini; confirm expected values at `0xFE` and `0xFF`.
- Check a repeated-start register-pointer write followed by sequential
  read; read/write near `0xFE`, `0xFF` and confirm wrap to `0x00`
  without memory corruption (use a controlled test fixture, not a game).
- Check data report changes and button release reporting in both
  format `0x01` (Wii) and format `0x03` (NES/SNES Mini).
- Induce an invalid START/STOP or interrupted transaction with a
  controllable I2C fixture; verify the TWI slave remains responsive.
- Read all 32 calibration bytes at `0x20`–`0x3F`; initially these are
  all zero in the default C++ wrapper. If using a custom C-level caller,
  provide a 32-byte known pattern and check every byte.
- Test both new initialization (write `0x55` to `0xF0`, then `0x00`
  to `0xFB`, no encryption) and encrypted initialization (write
  `0xAA` to `0xF0`, then 16 key bytes in 6+6+4 blocks starting at
  `0x40`). Verify encrypted reports and ID reads against a known
  controller or independently checked test vector.
- Test hot-plug / reconnect and a controller inserted into an already
  powered Wii Remote; watch for lockups and watchdog resets.
- Repeat checks with the verified MDCC hardware revision; do **not**
  assume compatibility with the untested February 2024 PCB revision.

Do not merge into `master` or cut a stable release solely because CI
compilation passes.
