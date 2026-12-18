# Magnetic Flexure Scale

## Overview

The magnetic flexure scale is the weighing subsystem of the Smart Inventory Workstation. It uses a parallelogram flexure mechanism, a magnet and a QMC6309 magnetometer to estimate the applied load.

The scale uses two steel rulers as the flexure elements. A small NdFeB magnet (Ø5 × 3 mm) is mounted on a plastic stem and moves relative to the QMC6309 sensor as the mechanism deflects. The change in magnetic field is used to estimate the load.

## Mechanical Design

The mechanism is arranged as a parallelogram flexure. Its moving section carries the weighing surface while the flexure elements guide its movement.

The design uses one scale with two interchangeable tops:

- **Weighing platform:** 200 × 200 mm.
- **Counting pan:** 100 × 100 mm, with a rim.

The two tops are swapped on the same scale rather than using separate weighing mechanisms.

## Sensing and Temperature Compensation

The QMC6309 magnetometer measures the magnetic field produced by the moving magnet. The measured field is used by the calibration process to estimate the applied mass.

A DS18B20 temperature sensor is placed near the magnet. Its temperature reading is used to compensate for temperature-related magnet drift.

## Fabrication Files

The subsystem includes:
- 3D-printable STL parts for the mechanical structure.
- A DXF file for the 3 mm acrylic laser-cut parts.
- The CAD assembly image shown below.

The fabrication files are stored separately in the `stl/` and `laser-cut/` directories.

## CAD Assembly

![Magnetic flexure scale CAD assembly](images/magnetic-flexure-scale-assembly.webp)

## Calibration

The magnetometer output must be calibrated against known masses to obtain the field-to-mass relationship. The calibration process is also used to check the repeatability and usable measurement range of the scale.

The DS18B20 reading is used as part of the temperature correction.

## Electronics and Controller

The scale sensing subsystem uses:
- QMC6309 magnetometer
- DS18B20 temperature sensor
- GLYPH C5 controller based on the ESP32-C5

The controller reads the sensors and communicates with the laptop-based workstation software.

## Current Design Targets

The design target is approximately ±1–2 g on the larger platform, with finer measurement expected on the smaller counting pan. These are targets, not measured accuracy results.
