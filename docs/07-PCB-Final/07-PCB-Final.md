---
title: Final PCB
---

## Raw PCB (Before Population)

![Raw microphone subsystem PCB before soldering](rawpcb.jpeg){ width="400" }

*Figure 1: The bare manufactured PCB before any components were soldered.*

## Finished PCB

The finished board was assembled with through-hole parts, including the onsemi MC7805CTG regulator and fuse F1 (Littelfuse 0251.500MXL), and was tested with the PIC18F57Q43 Curiosity Nano plugged in.

### Microphone Off

![Microphone off: test LED indicates the mic is not active](A6702260.JPG){ width="400" }

*Figure 2: Finished microphone subsystem PCB with the mic button not pressed. The test LED is off indicating the microphone is not active.*

### Microphone On

![Microphone on: button pressed, test LED indicates the mic is active](IMG_2549.jpeg){ width="400" }

*Figure 3: Finished microphone subsystem PCB with the mic button pressed. The test LED state changes, indicating the microphone is active and the PIC registered the button press.*

### Behavior

When the microphone detects noise above a set threshold, the test LED stays on until the noise level drops back below the threshold.