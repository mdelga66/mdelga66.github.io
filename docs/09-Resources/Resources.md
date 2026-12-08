---
title: Resources
---

## Final System Photo

![Microphone board running with the hub and other subsystems](together.JPG){ width="400" }

*Figure 1: The finished microphone subsystem connected to Sultan's hub board during testing.*

## Code

The firmware for the microphone subsystem runs on the PIC18F57Q43 Curiosity Nano. It reads the microphone through the ADC on RA0, reads the button on RC4, drives the test LED on RC5, and sends the audio data out over UART on RB2.

* [Download the final MPLAB X project (zip)](microphonesubsystem.zip)

## Design Files

* [Block diagram source file (draw.io)](../01-Block-Diagram/Team105BlockDiagram.drawio)
* [KiCad project (zip)](../04-Schematic/MateoDelgadoTeam105.zip)
* [Gerber files (zip)](../06-PCB-Design/GERBERS.zip)

