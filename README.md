# WMExtention

Arduino/AVR library that emulates a Wii Remote extension using the AVR TWI peripheral.
It provides a Wii Classic Controller-compatible report and is also used by the
[MDCC firmware](https://github.com/iodumdev/mdcc-fw).

The library name is spelled **WMExtention** for compatibility with existing sketches.

## Hardware and limitations

- The TWI slave address is `0x52` (7-bit).
- The current implementation uses **PC4** for SDA, **PC5** for SCL and **PC1**
  for the accessory-detect output; these pins are configured in `src/wm_twi.h`.
- The implementation directly accesses AVR hardware registers and is **not**
  a general-purpose Arduino library for all boards.
- The example is compiled for Arduino Uno (ATmega328P) in CI. Compilation
  alone does **not** establish hardware compatibility or successful operation
  with a Wii Remote.

## Arduino example

Open `examples/dpad/dpad.ino` in Arduino IDE with the library installed.

The example maps four D-pad directions to Arduino digital pins 2–5.
Its loop restores the released-button state before sampling the inputs, so
releasing a physical button also clears its reported press.

To compile the example with Arduino CLI from the repository root:

```sh
arduino-cli core update-index
arduino-cli core install arduino:avr@1.8.6
arduino-cli compile --fqbn arduino:avr:uno --library . examples/dpad
```

## API

- `WME.init(handler)` initializes the extension interface and registers a
  `void handler(void)` callback. The callback is executed **inside the TWI
  interrupt handler** when the host begins reading the controller report.
  Keep it short; do not use `delay()` or other blocking operations there.
- `WME.getReg(unsigned char addr)` returns one value from the 256-byte
  virtual register map.
- `WME.newAction(unsigned char *report)` copies **eight bytes** of report
  data to the extension's virtual registers. The supplied buffer must
  contain at least eight bytes.

See the [Classic Controller data format](https://wiibrew.org/wiki/Wiimote/Extension_Controllers/Classic_Controller#Data_Format).

## Versions and releases

The previously published releases are tagged `1.0` and `2.0`.
The metadata version `2.0.1` on this maintenance branch is a **proposed
patch version**, not a published release. Test and tag it separately once
the library and the dependent MDCC firmware build successfully.

## Attribution and licensing

The implementation is based on
[Eleccelerator's Wii Remote extension code](https://eleccelerator.com/wiimote-extension-code/).

This repository currently has no `LICENSE` file. The licensing terms for
the adapted third-party code have not yet been verified, so no new license
is asserted here. Confirm the relevant rights and attribution requirements
before choosing a license or redistributing a release.
