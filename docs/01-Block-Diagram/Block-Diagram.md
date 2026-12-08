---
title: Individual Block Diagram
tags:
---

## Overview

This is the block diagram for the microphone subsystem of Team 105's RadioLink project.

**Power.** Power starts at a 9 V DC wall adapter (unregulated), which plugs into the barrel jack and passes through fuse F1 to the 5 V voltage regulator (LM7805 family; I used the onsemi MC7805CTG). The regulator's 5 V output powers the Curiosity Nano through its VTG pin, along with the microphone and the op amp.

**Microphone.** The signal starts at a CUI Devices CMC-6027-24T electret microphone. It's small and cheap, but its output is only millivolts, so it goes into an op amp.

**Op amp.** I chose the MCP6004 because it's rail-to-rail, runs from 5 volts, and has four amplifiers in one chip, so I use one and have spares.

**Microcontroller.** The amplified signal goes to pin RA0, the ADC on the PIC18F57Q43, which turns sound into numbers. I send those numbers out over UART through connector 1 to Sultan's board. I chose UART because it needs only TX, RX and ground, and it's built into the Curiosity Nano.

**User interface.** A push button on RC4 and a test LED on RC5, both driven by the PIC, let me test the board.

![Final block diagram of the microphone subsystem](block.png)

## How each element meets the team product requirements

| Block | What it does | Requirement it supports |
|---|---|---|
| 9 V adapter, barrel jack | Supplies power from a standard wall source during development and testing | 5.1: uses standardized components and connectors where practical |
| Fuse F1 | Opens the circuit on an overcurrent fault so the board and the supply are protected | 6.4: protection against short circuits and other foreseeable electrical faults |
| 5 V regulator (LM7805) | Turns the unregulated 9 V into a steady 5 V rail for the analog and digital parts | 6.4: protection against foreseeable electrical faults; 5.1: standardized components |
| CMC-6027-24T microphone | Converts the user's voice into a small electrical signal | 2.2: essential communication functions without a connected smartphone |
| MCP6004 op amp | Amplifies the microphone signal to fit the ADC range, using one of four amplifiers in a single chip | 5.3: minimizes unnecessary components and assembly complexity |
| PIC18F57Q43 (RA0 ADC, UART) | Digitizes the audio and sends it out over UART | 2.2: standalone operation without a smartphone; 2.1: sending data without cellular service |
| Connector 1 to Sultan's board | Carries the data to the display subsystem over a standard 8-pin connector | 5.1: standardized connectors; 1.1: supports the built-in screen |
| Button (RC4) and LED (RC5) | Lets me trigger the board and see its status during testing | 5.4: functional testing of each subsystem; 3.6: feedback that an input was registered |

## Source files

[Download the block diagram source file (draw.io)](Team105BlockDiagram.drawio)