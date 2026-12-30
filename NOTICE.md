# Notice

[Overview](README.md)

## What this repository contains

This repository publishes the results, methods and limitations of AMARA (Autonomous Mission Architecture and Reasoning
Agents), a research project on locally hosted, AI-assisted mission engineering and operations. All autonomous activity it
reports takes place in simulation only. The pages and figures are generated from the results of recorded runs. Four items
are reproduced verbatim from the private repository of the AI: the operational procedures, the note added in version 2, one
practice question of the model evaluation benchmark, and one entry of a shift log.

## What it does not contain

The repository does not contain the source code of the simulator, tools, automation and operator, the scored questions and
answer key of the benchmark, or the answers of any model beyond the reproduced items. Orbit propagation uses
[MOSAIC](https://github.com/contrerasr92/mosaic-showcase) at the fixed version 1.0.0; its code is not part of this repository.

## Rights

Copyright (c) 2026 Ricardo Contreras. All rights reserved.

## References

The numbers follow the source list of the mission definition, which the simulation results record by fingerprint.

1. eoPortal, "SkySat", [https://www.eoportal.org/satellite-missions/skysat](https://www.eoportal.org/satellite-missions/skysat). Source of the spacecraft mass, body
   dimensions, local time of the descending node and the four 1 N thrusters.
2. A. Dinardi and co-authors, "On-Orbit Commissioning of High Performance Green Propulsion (HPGP) in the SkySat
   Constellation", 31st AIAA/USU Conference on Small Satellites, 2017,
   [https://core.ac.uk/download/84292777.pdf](https://core.ac.uk/download/84292777.pdf). Source of the total impulse of 21 kN s.
3. NASA, "NASA Spacecraft Conjunction Assessment and Collision Avoidance Best Practices Handbook, Volume 1",
   NASA/SP-20205011318/REV2-VOL1, August 2026, [https://ntrs.nasa.gov/citations/20260000453](https://ntrs.nasa.gov/citations/20260000453). Source of the
   mitigation threshold, the post-mitigation goal and the screening horizon.
4. Federal Communications Commission, "Space Innovation; Mitigation of Orbital Debris in the New Space Age", Second Report
   and Order, FCC 22-74, adopted 29 September 2022,
   [https://docs.fcc.gov/public/attachments/FCC-22-74A1_Rcd.pdf](https://docs.fcc.gov/public/attachments/FCC-22-74A1_Rcd.pdf). Source of the disposal limit of five
   years after the end of the mission.
5. W. Marshall, D. Cavender, A. Maynard and P. Zuttarelli, `State of the Art in Green Propulsion - 2020`, In-Space Chemical
   Propulsion Technical Interchange Meeting, September 2020, NASA document 20205006456,
   [https://ntrs.nasa.gov/citations/20205006456](https://ntrs.nasa.gov/citations/20205006456). Its table of thrusters, on page 12 of the file, lists a specific impulse of 204 to 235 s for the 1 N thruster. The
   mission definition assumes 230 s and records a range of 204 to 231 s from a commercial product listing, which this
   reference replaces.
6. O. Montenbruck and E. Gill, "Satellite Orbits: Models, Methods and Applications", Springer, 2000. Source of the
   Harris-Priester atmosphere model.
