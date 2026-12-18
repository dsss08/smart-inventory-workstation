# Smart Inventory Workstation

An intelligent workstation for sorting, identifying and tracking factory
inventory. The project combines a mechanical screw sorter, a magnetic
flexure scale and laptop-based vision software to support inventory
counting and material traceability.

Developed for **PCB Cupid Hardware Hackathon 4.0**, under the problem
statement *Intelligent Inventory and Material Traceability System for
Factories*.

## Problem

Manual inventory handling can be slow and inconsistent. Counting small
components, recording material movement and keeping stock information up
to date can introduce errors.

The Smart Inventory Workstation aims to make this process more
consistent by combining physical sorting and measurement with computer
vision and an inventory record.

## Proposed System

The workstation brings together three main parts:

1.  **Screw sorter** -- A motor-driven paddle wheel feeds screws into a
    sloped, slotted track. The track separates screws by head diameter
    into stepped bins. A camera-based check is used to assess screw
    length.
2.  **Magnetic flexure scale** -- A parallelogram flexure mechanism
    moves a magnet relative to a QMC6309 magnetometer. The measured
    magnetic-field change is used to estimate the load. The design uses
    a swappable platform for weighing materials and a smaller pan for
    counting parts.
3.  **Laptop software** -- OpenCV-based vision uses camera images and
    ArUco markers for part counting and measurement. The software also
    includes an inventory ledger and a dashboard for viewing stock
    information and low-stock alerts.

The workstation is controlled by an **ESP32-C5-based GLYPH C5 board**.
The board interfaces with the relevant hardware, while the laptop
handles the vision and inventory software.

## How the System Works

The sorter separates screws mechanically, using their head dimensions.
The camera then checks their length. The scale provides a mass
measurement that can be used alongside the visual count.

The software brings these inputs together to update the inventory
ledger. Mass-balance checks can help identify discrepancies between the
expected and measured material quantities.

## Main Technologies

  -----------------------------------------------------------------------
  Area                                Technologies / Components
  ----------------------------------- -----------------------------------
  Controller                          ESP32-C5, GLYPH C5

  Scale sensing                       QMC6309 magnetometer, DS18B20
                                      temperature sensor

  Screw sorting                       Geared DC motor, paddle-wheel
                                      mechanism, slotted sorting track

  Computer vision                     Python, OpenCV, ArUco

  Inventory software                  SQLite, Streamlit

  PCB design                          KiCad

  Firmware                            ESP-IDF
  -----------------------------------------------------------------------

## Repository Structure

The repository contains the design files, firmware, software and
supporting documentation for the workstation. The structure and contents
will be expanded as the individual subsystems are documented.

## Current Status

The project is under development. The current status of the main parts
is:

-   **Screw sorter:** Mechanical design is available in CAD. The
    complete printed and laser-cut assembly has not yet been fabricated
    and tested.
-   **Magnetic flexure scale:** The mechanical and sensing approach has
    been designed. Its measurement accuracy has not yet been established
    through calibration.
-   **Vision software:** Initial tests on synthetic images have been
    completed. In the tested set, the system counted 14 out of 14 parts;
    a sample length measurement was 10.4 mm for a 10 mm reference part.
-   **Firmware:** The ESP-IDF firmware is prepared for the ESP32-C5
    target, but has not yet been tested on the assembled hardware.
-   **Full workstation:** Integrated operation and end-to-end testing
    remain to be completed.

Results above describe the current tests and design status; they should
not be taken as validation of the completed workstation.

## Team

-   Aryan Ghugare
-   Durva Sohani
-   Mahi Zade
-   Manas Hanwat

------------------------------------------------------------------------

This project was developed as part of **PCB Cupid Hardware Hackathon
4.0**.
