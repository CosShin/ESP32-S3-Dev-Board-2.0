# ESP32-S3 Robot Sumo Controller Board

## Overview

ESP32-S3-RobotSumo is a custom 2-layer PCB designed for autonomous robot sumo applications.

This board integrates power management, dual DC motor drivers, USB communication, and multiple sensor interfaces into a compact embedded control system.

Designed in KiCad 9.0.6.

---

## System Architecture

12V Input
   ↓
LM2596 Buck Converter → 5V Rail
   ↓
AMS1117-3.3 → 3.3V Rail
   ↓
ESP32-S3-WROOM-1 MCU

ESP32-S3 controls:
- Dual DC Motor Drivers (XY-160D)
- Line sensors
- Forward / Side obstacle sensors
- USB communication (CP2102)
