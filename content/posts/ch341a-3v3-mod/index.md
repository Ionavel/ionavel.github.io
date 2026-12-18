---
title: "Fixing the CH341A: a proper 3.3 V mod"
date: 2026-10-17T01:00:00+02:00
tags:
  - hardware
  - hacking
  - ch341a
  - soldering
  - libreboot
summary: "The CH341A programmer drives its SPI lines at 5 V even in its 3.3 V mode. Here's how I measured it and fixed it."
showToc: true
draft: false
---

I want to put Libreboot on my ThinkPad T480, and that means flashing its BIOS with an external programmer. The one I have is the classic CH341A

The problem: this programmer runs from the USB 5 V, so its data lines (CS, CLK, MOSI, MISO) also sit at around 5 V. The flash chip in the ZIF socket gets 3.3 V, but the signals going into it don't. A 3.3 V SPI flash is rated for 2.7–3.6 V

So I fixed the programmer. This post covers the mod and the measurements before and after.

# What I'm using

- CH341A programmer (I have two, this one is the test subject)
- Soldering iron, solder, and flux
- Jumpers
- Multimeter

![ch341a-stock](ch341a-stock.jpg)
*The stock CH341A.*

# Why it outputs 5 V

The board has an AMS1117-3.3 regulator, but it only powers the ZIF socket's VCC pin. The CH341A chip itself gets VCC (pin 28) straight from USB.

![ch341a-schematic](ch341a-schematic.png)

In the [long-running EEVblog thread](https://www.eevblog.com/forum/repair/ch341a-serial-memory-programmer-power-supply-fix/) on this board, someone put a scope on it with no chip connected: CS, MOSI and CLK were all driven above 4.7 V.

The fix comes from the chip's own datasheet. The CH341 can run from 3.3 V, but then its V3 pin (pin 9) has to be tied to VCC (pin 28) and both fed with 3.3 V. On this board, the only 3.3 V source is the AMS1117 output, so the mod is:

1. Disconnect pin 28 from the USB 5 V.
2. Feed pin 28 and pin 9 from the AMS1117 output.

# Measuring it first

Before soldering anything I wanted a number. I plugged in a stock CH341A, jumper in programmer mode, empty socket, and measured a data pin against ground.

![ch341a-measure-probes](ch341a-measure-probes.jpg)

![ch341a-measure-dso](ch341a-measure-dso.jpg)
*4.5 V on a data line of a "3.3 V" programmer.*

# The mod

## Find your points

Everything with the programmer **unplugged** and the multimeter in continuity mode.

- **Pin 28 (VCC)**: bottom-right corner. Confirm it beeps against the USB 5 V pin.
- **Pin 9 (V3)**: top row, 6th pin from the left.
- **AMS1117 output**: the middle pin and the big tab (same node). Confirm it beeps against pin 8 (VCC) of the ZIF socket.

## Solder

![ch341a-bridges](ch341a-bridges.jpg)

1. Lift pin 28 (red 3) and put Kapton under it.
2. Silver wire: AMS1117 (green 1) to pin 9 (blue 2).
3. Green wire: AMS1117 middle pin (green 1) to pin 28 (red 3).
4. Clean off the flux.

![ch341a-modded](ch341a-modded.jpg)
*The finished mod.*

There's another known variant that cuts the 5 V trace on the back of the board instead of lifting the pin ([OpenIPC wiki](https://github.com/OpenIPC/wiki/blob/master/en/hardware-programmer-ch341a-voltage-fix.md)).

### Checks before plugging in

- Pin 28, pin 9 and AMS1117: beep together
- Pin 28 and USB 5 V: no beep
- 3.3 V and GND: no beep
- Lifted pin: not touching its neighbours

# Verifying the fix

Same setup as before: same pin, same probes, now on the modded board.

![ch341a-measure-after](ch341a-measure-after.jpg)
*Modded board: 2.8 V on the same pin.*

| Data line on the header | Measured |
| --- | --- |
| Stock (CH341A at 5 V) | 4.5 V |
| Modded (CH341A at 3.3 V) | 2.8 V |

2.8 V looks low at first, but it's the same pattern as before: roughly VCC − 0.5 V, now with VCC at 3.3 V instead of 5 V. It's also plenty for a 3.3 V flash, which reads anything above 0.7 × VCC (about 2.31 V) as a logic high ([Libreboot](https://libreboot.org/docs/install/spi.html)). What matters is that nothing goes above 3.3 V anymore.

Then check that the computer still sees it. It should show up as `1a86:5512`:

```text
$ lsusb | grep 1a86
$ flashprog -p ch341a_spi
```

With nothing in the socket, flashprog should complain that it found no flash chip. That's fine: it means it can talk to the programmer.

If you get a libusb permission error, add a udev rule:

```text
$ echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="5512", MODE="0666"' | sudo tee /etc/udev/rules.d/99-ch341a-prog.rules
$ sudo udevadm control --reload-rules && sudo udevadm trigger
```

That's the programmer sorted. Next post: [actually flashing Libreboot on the T480](/posts/libreboot-on-t480/).
