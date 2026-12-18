# Screw Sorting Mechanism

## Overview

The screw sorter is a mechanical subsystem of the Smart Inventory Workstation. It is designed to separate a mixed batch of screws into different bins based on their head size.

The current design uses a motor-driven paddle wheel to lift screws from the input hopper and feed them onto a sloped sorting track. The track guides the screws and allows them to drop into stepped collection bins according to head diameter. A camera-based check is used separately to assess screw length.

## Working Principle

1. **Loading:** A mixed batch of screws is placed in the input hopper.
2. **Lifting and feeding:** A slowly rotating paddle wheel picks up screws and carries them towards the sorting track.
3. **Track feeding:** The screws are transferred onto a sloped, slotted track. The groove supports and guides the screws as they move along it.
4. **Size separation:** The track openings separate screws according to head diameter. The screws fall into the corresponding stepped collection bins.
5. **Length checking:** A camera-based vision system is intended to check screw length; length is not the mechanical sorting criterion.

## Mechanical Design

The CAD assembly includes the input hopper, paddle-wheel drive arrangement, sloped sorting section, collection bins, supporting structure and motor/gear arrangement.

The paddle wheel is driven by a 12 V geared DC motor. The current design uses continuous, slow rotation to feed screws onto the track. Vibratory feeding is not part of the current design.

## CAD Model

The image below shows the current Onshape CAD assembly. It represents the designed arrangement of the mechanism and should not be interpreted as a photograph of a fabricated prototype.

![Onshape CAD assembly of the screw sorting mechanism](images/screw-sorter-onshape.webp)

## Current Status

- Mechanical concept and CAD assembly: designed.
- Printed and laser-cut parts: fabrication/assembly not yet completed.
- Physical sorting performance: not yet tested.
- Bin separation and screw feeding: require validation with the intended screw sizes.
- Camera-based length checking: part of the wider workstation software workflow.

The design is therefore documented as a CAD-stage mechanism. Performance, reliability and sorting accuracy should only be reported after physical testing.

## Design Basis

The current prototype is intended to sort screws of different head diameters into stepped bins. The camera-based system provides a separate length check. The mechanical sorter and vision system therefore perform different parts of the classification process.
