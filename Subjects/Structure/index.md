# Structure

![image](https://github.com/user-attachments/assets/46a17f1e-809b-4eff-8c48-9ed4930ada91)

## At a glance

```{list-table}
:header-rows: 0
:widths: 25 75

* - **Your job**
  - Design the structure of the transformed building, ideally developing the initial design in partnership with the architects
* - **Chief consultant**
  - **To be filled in by the course team**
* - **Room**
  - B127, room 13
* - **File code**
  - STR
```

## Role and skills

Structural consultants use mathematical and numerical models to calculate the stresses that different load scenarios could cause. For high-rise buildings, consider:

* High local wind suction on facade elements
* Deflection due to wind and earthquake load
* Motion and occupant comfort under horizontal acceleration
* The internal stiffening system, integrated with transportation and evacuation routes
* Vibration damping systems, if required
* Pedestrian wind comfort around the building base

### Essential skills

* Expertise in structural design
* Experience using structural analysis tools
* Interest in trying to design better, more sustainable buildings

### Desirable skills

* Interest in exploring different materials

### Your chief consultant can help with

* Going beyond following codes
* Calculating the insurance rate required for your consultancy
* Feedback from professional consultants

### You do independently

* Go beyond what is included in the code
* Prove that your system is safe

## Assignments

This section lists only what Structure adds. Read it together with the general page for each part.

### Part A

General requirements: [Part A](/Assignments/A.md)

* **A3 Project plan and design management plan:** identify the structural parts of the project, with their deadlines and collaborative requirements, and give these to your PM in good time. Parts could include the structural system, material, loads, combinations, member sizes, connections, design calculations and drawings. Develop proposals for the structural system of the transformed building.
* **A6 Client report:** describe the capacity of the existing structure (can it take more floors?) and the options for further analysis.

### Part B

General requirements: [Part B](/Assignments/B.md)

* **B1 Drawings:** add these to the interdisciplinary drawings:
  * Plan sketch of horizontal stabilising members
  * Plan sketch of vertically loaded members
  * Sketch of any specific and important special structure
  * A structural detail of an important connection
* **B2 Client report:** follow the shared [Part B client report](/Assignments/B.md#b2-client-report) rule.

### Part C

General requirements: [Part C](/Assignments/C.md)

#### C Client Report

Describe the overall structural system of the transformed building, including the materials used. Assess the potential for reusing and reinforcing existing structural members.

The sections you lead and support are in the [Part C client report](/Assignments/C.md#c1-client-report) table.

#### C Consultant Report

You can now calculate the forces and dimensions of your structure in more detail. Use the methods you know best. We can give some supervision on FE modelling, but if you have no experience with it, use proper hand calculations. The Empire State Building was designed long before the computer era!

By the end of the 13 weeks you should have a clear idea of your structure, loads, dimensions, detailing and any special architectural features. No questions should remain about finalising the design in the 3-week period. The report should address:

1. Development of the building concept
2. Choice of structural system (stiffening elements, beam-column system, floor plates)
3. Choice of material (pure concrete, steel-concrete composite, pure or partial steel, timber)
4. Loading assumptions (dead, traffic, fire and overall wind loads)
5. First verification of overall structural stability
6. Dimensions of the element profiles and sectional forces on structural elements

#### C BIM

Start modelling as soon as some elements are certain. By week 10, expect to have a model that allows a quantity take-off, coordinated across disciplines. The model should include:

* The structural system of the entire building
* For each structural member, whether it is existing, modified or new

### Part D

General requirements: [Part D](/Assignments/D.md)

#### D Client Report

Describe the final structural system of the transformed building and the materials used. Specify how far existing structural members have been reused and reinforced.

The sections you lead and support are in the [Part D client report](/Assignments/D.md#d1-client-report) table.

#### D Consultant Report

Part C is a concept design report, with principles and estimated dimensions. Part D continues it as a detailed design report, with more details, drawings, and appendices with calculations. Deliver one PDF with all calculation approaches, brief method descriptions, calculation results and drawings, written clearly and concisely in English.

The report is evaluated on:

1. Clarity and depth of understanding in the description of the design, structural system, response calculation and organisation of building function
2. Logic, accuracy and completeness of the design calculations
3. Presentation and analysis of the results

Document the design with CAD drawings, and with clear and accurate sketches, electronic or by hand.

#### D BIM

Include the structural system of the entire building, with slabs, beams, columns and walls. For each member, indicate whether it is existing, modified or new.

## Requirements

### Concept

* Develop the building concept: structural system, materials and loading assumptions.
* Refine the preliminary design with respect to ventilation, floor layout (individual offices, open plan, aisles, recreation areas) and the facade's connection to the main structure. Detail only beams, columns, slabs and core.
* Prefer solutions that are easy to build.
* Use robust, maintenance-friendly solutions throughout the building.
* Ensure lifetimes of 50 to 100 years for all essential elements in the structure, facades, windows and so on.

### Loads and analysis

* Load collection and 3 to 5 load combinations, with partial safety factors and the decisive load cases for overall and local design
* Maximum section forces in the main elements
* Horizontal SLS deformation from wind at the top of the building, by hand (finding the moment of inertia) or by FEM: 1/500 x h
* Natural frequency and corresponding horizontal mode shapes. Is the wind dynamic critical, and how can you reduce the accelerations?

### Design and documentation

* Structural and static system, including connections, stability, supports and basement
* Robustness
* Choice of materials
* Detailed design of the most critical column, beam, slab and wall, including reduction of capacity for stability:
  * You may use supplier tables for elements such as HCS, SL deck and prestressed concrete beams, but show how you chose them.
  * Verify any steel profile by hand calculation.
  * Design in-situ structures (beams, columns, slabs, core).
  * Verify columns including stability (second order effects for concrete columns).
* At least five main details or principle connections, such as beam/slab/column, beam/slab, core/beam, core/slab and slab/facade
* Concept design of the connection between the primary structure and the secondary structure carrying the facade
* Concept design for integrating special structures (inclined columns, cantilevers, atrium, auditorium, double height columns)
* Plan, elevation and section drawings
* Interfaces with other disciplines (forces to Geotechnical, space for installations, collaboration with architects)
* Description of the BIM model
* Description of construction methods
* Initial structural fire design of the critical beam, column and slab, for concrete only

### Optional work

Groups of three choose at least two additional tasks, and groups of four at least three:

* Extensive FEM modelling for more exact results
* Axial shortening of columns (creep, shrinkage, elastic)
* Detailed calculation of steel composite beams
* Detailed calculation of joints, including complex joints where stiffness could be relevant
* Detailed analysis of special structures (inclined columns, cantilevers, atrium, auditorium)
* Detailed analysis of prestressed concrete beams
* Detailed facade solutions
* Shear lag effects in tubed systems
* Shear deformations that reduce stiffness compared with the ideal cantilever model ("cantilever efficiency")
* Geometric non-linear calculations, including P-delta effects
* Detailed structural fire design calculations
* Detailed geotechnical stability analysis

## DGNB Lite criteria

The [DGNB Lite page](/Tools/DGNBLite.md) does not assign any criteria to Structure.

## Working with other disciplines

See [Structure on the shared page](/Subjects/WorkingTogether.md).
