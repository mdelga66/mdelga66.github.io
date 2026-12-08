---
title: Hardware V2.0
---

## Overview

If I were to build a Version 2.0 of the microphone subsystem, I would keep the core signal chain (electret microphone, MCP6004 amplifier stage, RA0 ADC) because it worked, and I would fix the power section, the connectors, and the leftover parts on the board. The schematic below is the reference for each change.

![Final schematic of the microphone subsystem](../04-Schematic/rev6schematic.png)

The photo below shows the finished microphone board (initials MD, lower left) connected to the hub board by an 8-conductor ribbon cable. The connector problem in section 1 comes from this setup.

![Microphone board connected to the hub board and the other subsystems](IMG_2561.jpeg){ width="400" }

## 1. Use the correct connector to the hub

**Problem.** My schematic used a plain pin header for the connection to Sultan's hub board, but the boards are joined by ribbon cables with a socket on each end, as in the photo. A bare row of pins does not mate with that cable cleanly, and it has no key, so it can be plugged on backwards.

**Improvement.** Use a 2x4 shrouded box header (IDC socket connector), the same type the hub board uses. It is keyed so it can only go in one way, it locks the ribbon cable in place, and it matches the 8 conductors I already use (RX on pin 1, TX on pin 2, ground on pin 8).

## 2. Remove the 3.3 V parts

**Problem.** I first designed the board with a 3.3 V supply, then found that the CMC-6027-24T microphone can run from 5 V, so the whole board uses a single 5 V rail. I removed the 3.3 V net from the final schematic, but the PCB had already been manufactured, so the printed board still has the footprints for the 3.3 V capacitors (C6 and C7). They are unused.

**Improvement.** In V2.0 the board has no 3.3 V net and no unused capacitor footprints. The only supply is the 5 V rail from the regulator, which feeds the Curiosity Nano through VTG.

## 3. Remove the unneeded 1x06 header

**Problem.** The schematic has a second header, J4, a 1x06 header that breaks out four spare GPIO pins (RC6, RD4, RA3, RA4) plus 5 V and ground. It was labeled for Sultan's board, but nothing in the final design connects to it, so it only adds cost and board area.

**Improvement.** Delete J4 and keep only the single connector to the hub. The test points already give me access to 5 V, ground, VB, MIC_OUT and ADC_IN for debugging.

## 4. Power input protection

**Problem.** The board takes 9 V from a plain barrel jack through a fuse and the regulator. If the adapter were plugged in with the wrong polarity, nothing but the fuse would stand in the way, and a fuse does not react fast enough to protect the regulator.

**Improvement.** Add a reverse-polarity diode (or a P-channel MOSFET) right after the barrel jack, and a TVS diode across the input to absorb spikes from the wall adapter. This costs a few cents and makes the board safe to power from any supply.

## 5. A more efficient regulator

**Problem.** The MC7805CTG is a linear regulator, so it turns the 4 V difference between 9 V and 5 V into heat. My power budget shows the loss is small at this current, but it is still wasted power, and the regulator needs at least 7 V on its input to work.

**Improvement.** Use a low-dropout regulator or a small buck converter module. That would let the board run from a wider range of sources (a 5 V supply or a battery pack) and waste less power.

## 6. Freeze the design before ordering the board

**Problem.** The 3.3 V footprints (section 2) and the fuse footprint were both fixed on the board before the final parts were chosen, so I had to fit the fuse to a footprint that was already made.

**Improvement.** Finish the schematic, including the exact fuse part, before sending the board to be made, and compare the footprints against the BOM one more time.

## 7. Adjustable gain and a sharper filter

**Problem.** The amplifier has a fixed gain of about 22 set by the 47k and 2.2k resistors, and the low-pass filter is fixed at about 3.4 kHz. If the signal is too small or clips, I cannot adjust it without desoldering parts.

**Improvement.** Replace the fixed gain resistor with a small trimmer potentiometer so the signal can be tuned to use the full range of the ADC. A second-order filter would give a sharper cutoff and reduce aliasing at the 8 kHz sample rate.

## Summary

| Improvement | Why it matters |
|---|---|
| 2x4 shrouded box header to the hub | Mates with the ribbon cable, keyed, was a requirement |
| Remove the 3.3 V net and its capacitors | The design only needs 5 V, and no unused footprints are left |
| Remove the 1x06 header (J4) | Nothing connects to it, so it only adds cost and board area |
| Reverse-polarity diode and TVS on the input | Protects the board from a wrong or noisy supply |
| Low-dropout regulator or buck converter | Less wasted power, wider input range |
| Freeze schematic and footprints before ordering | Fuse and parts match the board |
| Adjustable gain and a sharper filter | Better signal range and less aliasing |