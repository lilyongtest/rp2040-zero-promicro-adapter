# RP2040-Zero to Pro Micro Pinout Conversion

A simple hardware modification that allows an RP2040-Zero to be used on existing Pro Micro-based keyboard PCBs.

By mounting the RP2040-Zero upside down, extending several header pins, and adding a few jumper wires, most of the commonly used Pro Micro GPIO assignments can be reproduced without modifying the target PCB.

> [!WARNING]
> This project is **not a fully compatible Pro Micro replacement**.
>
> Known limitations:
>
> - Pro Micro RESET functionality is not supported.
> - Only one GND pin is available instead of the three GND pins provided by a standard Pro Micro.
> - Mechanical compatibility depends on the target PCB and case design.
> - Verify all connections before use.

---

## Motivation

Many custom mechanical keyboard PCBs are designed around the Pro Micro footprint.

Although RP2040-based controllers provide significantly more performance and memory than ATmega32U4-based boards, RP2040-Zero cannot be installed directly on most Pro Micro-compatible PCBs because of:

- Different pin layout
- Different board dimensions
- Different USB connector placement

Redesigning an existing keyboard PCB is often impractical, especially when the original design files are unavailable.

This project demonstrates a simple hardware conversion that allows an RP2040-Zero to be installed on many Pro Micro-based keyboards.

---

## Features

- No PCB redesign required
- Uses inexpensive RP2040-Zero boards
- Suitable for existing Pro Micro keyboard PCBs
- Compatible with QMK and Vial
- Simple hand-wired modification
- Reversible if desired

---

## Compatibility Notes

### RESET

The Pro Micro RESET functionality is not supported.

Although the RP2040-Zero has its own RESET circuit, it does not behave the same way as an ATmega32U4-based Pro Micro.

Firmware flashing and recovery should be performed using RP2040-specific methods such as:

- BOOT button
- USB UF2 bootloader mode
- QMK reset commands (when available)

### GND Pins

A standard Pro Micro exposes three GND pins.

This conversion provides only a single GND connection.

Most keyboard PCBs connect all GND pins together internally, so this is usually not a problem. However, compatibility should be verified before installation.

---

## Conversion Concept

The RP2040-Zero is mounted upside down relative to the Pro Micro footprint.

Several pins naturally align with the required locations, while a small number of GPIO signals are rerouted using jumper wires.

The objective is to reproduce the GPIO layout expected by existing Pro Micro keyboard PCBs while taking advantage of the RP2040 platform.

---

## Pin Mapping

### Pro Micro → RP2040-Zero

| Pro Micro | RP2040-Zero |
|------------|------------|
| D3 | GP0 |
| D2 | GP1 |
| D1 | GP4 |
| D0 | GP5 |
| D4 | GP6 |
| C6 | GP7 |
| D7 | GP8 |
| E6 | GP9 |
| B4 | GP10 |
| B5 | GP11 |
| F4 | GP28 |
| F5 | GP27 |
| F6 | GP26 |
| F7 | GP15 |
| B1 | GP14 |
| B3 | GP13 |
| B2 | GP12 |
| B6 | GP2 |
| VCC | 3.3V |
| GND | GND |

> Verify the mapping against your RP2040-Zero board revision before assembly.

---

## Wiring

Required modifications:

1. Mount the RP2040-Zero upside down.
2. Extend selected header pins where necessary.
3. Add jumper wires according to the pin mapping.
4. Verify continuity before installation.

### Wiring Diagram

<img width="513" height="386" alt="image" src="https://github.com/user-attachments/assets/42d09c21-8605-425b-9351-2a08ec66dbd1" />


---

## Assembly Photos

### Front

<img width="243" height="370" alt="image" src="https://github.com/user-attachments/assets/9b14415a-0c9e-4eea-9f13-12206e10a93a" />


### Back

<img width="219" height="350" alt="image" src="https://github.com/user-attachments/assets/c59dd4df-b6cd-4710-add6-7d51962c7a41" />


---

## Differences from a Real Pro Micro

| Feature | Pro Micro | This Conversion |
|----------|----------|----------------|
| USB Support | Yes | Yes |
| GPIO Availability | Full | Most Pins |
| RESET Compatibility | Yes | No |
| Number of GND Pins | 3 | 1 |
| RP2040 Performance | No | Yes |
| QMK Support | Yes | Yes |

This project focuses on practical keyboard compatibility rather than full Pro Micro hardware emulation.

---

## Firmware Configuration

When using QMK, configure the keyboard as an RP2040 target and assign GPIO pins according to the conversion table above.

Example:

```c
#define MATRIX_ROW_PINS { GP0, GP1, GP4, GP5 }
#define MATRIX_COL_PINS { GP26, GP27, GP28, GP14 }
```

Adjust the configuration to match your keyboard matrix.

---

## Tested Hardware

### Controller

- RP2040-Zero

### Target PCB

- Pro Micro footprint keyboard PCB

Additional compatibility reports are welcome.

---

## Limitations

- Not electrically identical to a Pro Micro.
- RESET behavior differs from ATmega32U4 boards.
- Only one GND pin is available.
- USB connector position may differ from the original controller.
- Some keyboard PCBs may have mechanical interference.

---

## Why Not Just Redesign the PCB?

Many keyboard projects are already manufactured and assembled.

This conversion allows existing Pro Micro-based keyboards to benefit from RP2040 performance without requiring PCB redesign, reordering boards, or modifying the original design files.

---

## Future Improvements

A dedicated adapter PCB could eliminate manual jumper wires and provide a cleaner Pro Micro-compatible RP2040-Zero solution.

Contributions and compatibility reports are welcome.

---

## License

MIT License
