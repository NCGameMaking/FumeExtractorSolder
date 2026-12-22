---
title: "Homemade Fume Extractor"
github: "https://github.com/NCGameMaking/FumeExtractorSolder"
description: "A fume extractor that will extract and filter solder fumes out. It will be wireless and have a rechargeable battery via USB-C. Hopefully it will have a coal activated filter and a Hepa Filter."
created_at: "2026-12-19"
total_time: "11h"
---

# December 23, 2026: Fully Completed Fume Extractor, possible tweaks in future!
<!-- fabricate:entry 7432 -->

## Portable 12V Soldering Fume Extractor


### Goal: I wanted to build a fume extractor for my soldering and i want it to be compact, battery-powered benchtop soldering fume extractor using a 12V 120mm  ( prefereably dual ball bearing fan so it lasts longer), has an activated carbon filter, powered by single 18650 Li-ion cell boosted to 12V, and have a custom 3D-printed enclosure designed from scratch in Onshape.

![](https://fabricate.hackclub-assets.com/6d9af038de3a8ca2080d7618c241e21f44ca1fbd503ce048a87db47344be3dff/image-png/image.png)


## Phase 1: Component Sourcing & Budget Optimization

Rather than modelling immediately, off the recording, I sourced components on AliExpress Choice and local Australian battery specialists to keep the total build cost under $25–$30 AUD (excluding filament as I will be printing it myself):

![](https://fabricate.hackclub-assets.com/0bd1f44df0b1a212dacb0207a1abadcc596084b288b700fedd497d153e31a19f/image-png/image.png)

I chose a cooling fan that is 120 × 120 × 25 mm 12V DC brushless axial fan (0.15A, 2,500 RPM, dual ball bearing, JST XH2.54 2-pin connector). I chose the 2,500 RPM dual ball bearing variant over a 3,000 RPM DC-barrel variant so I could keep the XH2.54 plug while the dual-bearing lasts longer and is also quieter.

![](https://fabricate.hackclub-assets.com/16e8be15be011cbe2e5c8605b51ceaf98d7399341b951917764c99eb6519c454/image-png/image.png)

As for the carbon filter, I went with a 130 × 130 × 10 mm activated carbon filter sponge (I will either trim it to 120 × 120 mm or maybe just shove it in there since it can be moulded and etc.) I placed it infront of the fan placed on the intake side to trap rosin/flux fumes before they pass through the fan bearings.

![](https://fabricate.hackclub-assets.com/17725660fefa872d4ab7cfdaf96819253e4f9b064c67575ed94b146bb63219bf/image-png/image.png)


## Power & Charging Circuit:
The battery is a 18650 battery probably like 3000mah which is safest. I will by from **Aliexpress** as with every single other part, though people online recommend me to buy in-person or like from a reliable website so i don't get scammed, but im like nahh...

![](https://fabricate.hackclub-assets.com/720d293c0d6313e126cb0ce983aa86251fcd1cb1179522bc5c9d57389ebb371e/image-png/image.png)



TP4056 USB-C module will be used for protection and charging the unit. (3-chip version with dedicated B+/B- and OUT+/OUT- protection pads).

This stepup converter, the MT3608 2A DC-DC boost module (chosen for its 25-turn precision potentiometer over single-turn mini boards) will be tuned to 12.0V to power fan.

![](https://fabricate.hackclub-assets.com/2bf01850ad2150e014b2b03d6aae8e38b41d7f5c7a84e364619efd3c996d3279/image-png/image.png)


The 2-pin KCD11 rocker switch (10 × 15 mm), a 1S–8S battery with even an LED indicator

![](https://fabricate.hackclub-assets.com/7ff0fdad345b462d64b3db6184390eec20b396a7b66d5f454cdefd5cb288a454/image-png/image.png)
This just happened to be the cheapest and shipping is free!

Mating JST XH2.54 2-pin cable pair (to avoid cutting the factory fan plug) and M2 × 8mm button-head screws (ISO7380) salvaged from previous projects.

## Phase 2: Circuit Design & Wiring Architecture

I started modelling a bit but then I realised I should mapp out the electrical layout, so I did in Cirkit Designer to ensure proper battery protection and zero standby drain:
1. Battery -> TP4056: Positive (+) and negative (-) 18650 spring contacts connect to B+ and B- so the onboard BMS protects against over-discharge.
2. Switched Power Rail: OUT+ routes through the KCD11 rocker switch into VIN+ on the MT3608 boost module (OUT- ties directly to VIN-).
3. Zero-Drain Fuel Gauge: The 1S battery indicator connects across VIN+ and VIN- after the rocker switch, lighting up only when the extractor is powered on.
4. 12V Fan Output: After dialing the MT3608 output to 12.0V with a multimeter, VOUT+ and VOUT- feed the mating JST XH2.54 connector.

![](https://fabricate.hackclub-assets.com/b8dd4622b75deb7ae3bfcc388be32582d461fa00a050fef3a6bee7dcf4d71e6b/image-png/image.png)


## Phase 3: CAD Modeling in Onshape

Using an imported 120 × 25 mm chassis fan STEP model as a dimensional reference off GRABCAD (https://grabcad.com/library/120x25-mm-chassis-fan-1), I modeled a three-part, support-free 3D-printed enclosure:

1. Main Fan Shroud & Airflow Stack

• Clearance & Wall Thickness: Offset the 120 × 120 mm fan perimeter by 0.3 mm for a slip fit (120.6 × 120.6 mm internal pocket) inside a 2.8 mm outer shell.
• Front Intake & Support Grill: Built a decorative front Voronoi / honeycomb intake grill fused flush to the front face so it prints face-down directly on the build plate with zero supports. Behind the 10.5 mm carbon filter pocket, I added 6 parallel bridge bars (2.5 mm wide, offset ~2.5 mm clear of the fan blades) to prevent the soft carbon sponge from bowing into the spinning hub.
• Removable Top Access Lid: Split the top 3.0 mm roof off using the Split tool and added four 6 × 6 mm chamfered corner bosses (45° overhang for support-free printing) with Ø 1.75 mm self-tapping pilot holes and matching Ø 2.30 mm clearance holes in the lid for M2 × 8mm screws. This allows top-loading both the carbon filter and the 120mm fan cleanly.

2. Underneath Electronics & Battery Base

Made a flat low-profile base: Extruded and shelled (2.2 mm walls) a 24 mm tall rectangular bay directly beneath the fan shroud, keeping the center of gravity low while positioning the fan intake right at rising-plume height above the workbench.

Modeled an internal battery cradle (69.0 × 19.4 mm) on the inside ceiling with 1.2 mm vertical slots and rear U-notches so the metal spring contact solder tabs poke through cleanly for wire attachment (If they don't fit, I can sand/hot glue them in), plus a 6 × 6 mm wire pass-through hole up into the rear corner of the fan bay.

External Ports & Panel Cutouts:
USB-C Charging Slot: Rounded pill cutout offset 1.6 mm from the PCB mounting face to align flush with the overhanging USB-C receptacle (backed by a stop ridge to resist plug insertion force).
Power Switch: Snap-in cutout spaced clear of the internal battery sled walls.
Battery Indicator Window: Front cutout sized for the LED display face with internal clearance for the wider 43.5 × 20.0 mm PCB.
Bottom Cover Plate: Modeled a 2.5 mm removable bottom lid secured with four M2 corner bosses and an internal hold-down rib to keep the 18650 cell pressed firmly against its spring contacts.

![](https://fabricate.hackclub-assets.com/d8588d69e0030d66239e659a609330bb718f321915c825a3ba568c29d936943c/image-png/image.png)

Next Steps

1. 3D Print: Print the main body front-face down alongside the flat top and bottom lids (0.20 mm layer height, 3 walls, PETG/PLA+).
2. Pre-Assembly Prep: Solder B+/B- leads onto the 18650 spring plates before sliding them into the printed slots, bridge S1 on the battery gauge, and pre-tune the MT3608 to 12.0V.
3. Final Assembly: Mount the switches/boards, route the fan's JST cable through the base pass-through, drop in the 120mm fan and carbon sponge, and button up both lids with the M2 × 8mm screws

Timelapse: https://lapse.hackclub.com/timelapse/JUUCPhFvzk89

**Total time spent: 11h**
