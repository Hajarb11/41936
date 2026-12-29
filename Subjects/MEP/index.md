# MEP

![image](https://github.com/user-attachments/assets/5296fa45-1a01-4ef2-85b2-de3c335ed6fe)

## At a glance

```{list-table}
:header-rows: 0
:widths: 25 75

* - **Your job**
  - Design the building services and energy concept, ensuring low energy use and a good indoor climate for heat, air quality and daylight
* - **Chief consultants**
  - Christian Anker Hviid and Peter Weitzmann
* - **Room**
  - B116, room 13
* - **File code**
  - MEP
```

## Role and skills

You define the technical design parameters of the building and integrate them in the overall design with the other consultants. Your main input is design concepts for daylight, heating, cooling and ventilation, with alternatives that allow for a changing design. Your input deeply affects:

* Room dimensions, to ensure daylight and space for ducts and pipes
* Facade design, to ensure low energy use and good thermal conditions
* Space for technical equipment, in technical rooms, shafts and floors

You also define a room comfort concept that can be integrated in the project, and document that you meet the requirements for daylight, thermal conditions and energy. The process is iterative and often reaches dead ends, so be ready to adapt while still meeting your own objectives. The right combination of parameters in the very early phase is the only way to ensure a good indoor climate, low energy use and long-term operation.

### Essential skills

* Integrated design that meets daylight, thermal comfort and energy requirements together
* Room comfort systems, for setting up concepts with other consultants
* Ducting systems, mainly for ventilation, to establish space requirements
* U-value calculation of the building envelope, including thermal bridges
* BIM modelling of technical equipment and input to space planning

### Desirable skills

* Thermal simulation in IDA ICE, including parameter variations
* Energy and peak load estimation with whole-building IDA ICE simulation

### Your chief consultants can help with

* Understanding the needs of other consultants and preparing for coordination
* Getting the most out of meetings with other consultants
* Prioritising your time and deliverables
* Feedback on design
* Choosing between design alternatives
* General quality assurance

### You do independently

* Set up different design alternatives
* Ensure progress, including meetings with the design team
* Run thermal and daylight simulations
* Build BIM models
* Decide the best solution. You are the expert on your building, and the chief consultants can only guide you

## Assignments

This section lists only what MEP adds. Read it together with the general page for each part.

### Part A

General requirements: [Part A](/Assignments/A.md)

* **A3 Project plan and design management plan:** plan your deliverables and deadlines, including what you need from other disciplines and what they need from you. Use the BEATS as a guide. This is only an outline, so changes are allowed, especially when you learn something new. Consider:
  * Success criteria (energy class, daylight factors, indoor climate category I, II or III)
  * Expected analyses, tools and parameter variations, such as room height, ventilation concept and solar shading
  * Expected interfaces with other disciplines
  * Alternative solutions, preferably sketched, so you are ready for design changes
  * How you plan to ventilate the building and the space this needs
  * An outline of your 13-week report
* **A6 Client report:** describe the current HVAC systems and the current energy level or class.

In this phase, establish the main design parameters: space for technical rooms, floors and shafts; the heating, cooling and ventilation concept; and input to windows, floor height and thermal mass.

### Part B

General requirements: [Part B](/Assignments/B.md)

* **B1 Drawings:** give MEP input to the integrated drawings, including:
  * Initial parameter variations of the building envelope, focusing on your optimal solution
  * Expected energy supply system for heating and cooling
  * Ventilation concept
  * Section from floor to floor
  * Targets to be reached
  * Schematics of ventilation, heating, cooling, hot and cold water, wastewater and sprinkler, if they cannot be shown in the main section
* **B2 Client report:** follow the shared [Part B client report](/Assignments/B.md#b2-client-report) rule.

### Part C

General requirements: [Part C](/Assignments/C.md)

#### C Client Report

The sections you lead and support are in the [Part C client report](/Assignments/C.md#c1-client-report) table.

#### C Consultant Report

This is a status document on the building design, covering daylight, thermal conditions, space management and the energy frame. Show clearly how you coordinated your input. The work is in progress and will change in Part D, but the more you have done now, the better your start.

**Energy.** Run a whole-building IDA ICE simulation showing energy use (heating, cooling, electricity and primary energy) that the main requirements can be met. Include the energy supply and distribution system, and base the simulation on your optimisation.. Comment on all important input, typically:

1. Areas
2. U-values of the building envelope
3. Window U-value, g-value and light transmittance
4. Solar shading
5. Ventilation data (all of them)
6. Climate-based daylight (spatial daylight autonomy)
7. Heat pump units, if used
8. PV panels, if used
9. Solar thermal, if used

**Energy concept.** Sketch the supply of all technical installations: heating, cooling, hot water, circulation, cold water, sprinkler and sewage. Show the preferred solution and mention alternatives.

**Indoor climate.** Document it with a sensitivity analysis in IDA ICE of several parameters from the list above, based on the introduction given in the course.

**Interfaces.** Consider in detail the space for ventilation ducts, vertical and horizontal HVAC routing, window dimensions, and required U-values of walls, ceiling and floor.

**Ventilation ducts.** If the ducting has been decided, you could draw the ducts on one floor in 3D, using Revit MEP or similar. Show relevant sections in the report.

#### C BIM

* Basement technical room, with volumes representing each part
* The entire design in the core, with hot and cold areas, pipes and ventilation detailed from the basement technical area to the top of the building
* Fans and installations on top of the building
* One complete floor with ducts, air vents, heating and cooling. We suggest the floor your team chooses to detail for all disciplines

### Part D

General requirements: [Part D](/Assignments/D.md)

#### D Client Report

The sections you lead and support are in the [Part D client report](/Assignments/D.md#d1-client-report) table.

#### D Consultant Report

Give a final description of:

1. The layout of the final technical systems
2. The documented indoor climate, mostly air quality, thermal environment (hours above 26 °C and 27 °C in a number of exposed rooms) and daylight in workspaces
3. Energy use intensity (primary energy)
4. How the thermal environment and energy use comply with the design targets

Give detailed requirements or actual products for:

1. Constructions, with details on how to achieve the required U-value
2. Windows (U- and g-values)
3. The ventilation system, shown in drawings, for example from Revit MEP. If mechanical, give dimensions and layout for at least one floor and the vertical ducting. If natural, show openings and airflow patterns
4. Other systems, such as heat pumps, solar thermal, PV, district heating and boreholes

For ventilation ducts, show:

* At least two critical sections, typically at 1:50 or higher, to document that there is room for the ducts. These are normally where supply and return ducts cross, or just after the shaft
* The main ducts, ventilation units, intakes and outlets in the building, without the distribution ducts on the floors
* Optionally, 3D drawings of the ducts on one floor

#### D BIM

Update the model with the final solution, including:

* Heating, cooling, ventilation and shaft layout
* Placement and layout of technical rooms, and branching in and out of the shafts (is there enough room?)
* All HVAC components on one detailed office floor
* Main vertical services in the core
* Named volumes in the basement technical floor that show the space for each component. Ask your PM if you need an explanation
* Vertical ventilation inlet and outlet from the basement to the top of the building (is it continuous?)

Agree the level of detail with your PM, or as requested by the client.

## Requirements

### Energy and indoor climate

* Meet the primary energy requirements of the Building Code, preferably the low energy class.
* Meet at least Category II in EN 15251 for thermal and atmospheric indoor climate.
* Meet Danish national regulations for acoustics.
* Choose a room supply system for heating, cooling and ventilation that can be integrated with the other disciplines.

### Facade, rooms and daylight

* Design the facade with focus on glazing share, solar shading, visual comfort such as glare (DS/EN 17037), room height and avoiding overheating.
* Use daylight autonomy (DS/EN 17037) to define room depth and the number of possible workspaces.
* Meet the minimum daylight requirements of the Danish building code at workspaces. Meeting rooms and corridors have no formal requirements but should still be considered.
* Adjust the footprint so that workspaces have daylight and no space is unusable. Remember the shade from other buildings and your own.
* The client prefers high daylight autonomy. You can use it to reduce window size and cooling load in rooms with much sun.

### Thermal simulations

Use parameter variations in IDA ICE or similar to combine low energy use with a good indoor climate, including daylight. Look for "nearly optimal" solutions that also fit the other disciplines. This sensitivity analysis is a major input to the design of the building.

Decide on your simulation approach. Work with both exposed and average rooms, and map which rooms each simulation represents. For example, can an east-facing meeting room represent a west-facing one? You cannot and should not simulate every room.

Use this data in the simulations:

| Room                           | m2 pr. person  | Watt/person  | Equipment Watt/person |Lighting W/m2   | Other equipment W/m2   | Notes      |
|---|---|---|---|---|---|---|
| Landscape office               | 8              | 90           | 90                    | 5              | 3                      | Note 3,5   |
| Single office                  | 10             | 90           | 90                    | 7              | 3                      |   |
| Print and copying room         |                |              |                       | 100            | 100                    | Note 6   |
| Reception, if any              | 20             |              |                       | 8              | 3                      |   |
| Canteen/eating area, if any    | 1.5            | 90           |                       | 5              | 3                      | Note 1   |
| Kitchen, if any                |                |              |                       |                | 3                      | Note 2   |
| Meeting rooms                  | 2              | 90           | 25                    | 8              | 20                     | Note 4   |
| Auditoriums                    | 2              | 90           | 25                    | 8              | 20                     | Note 4   |

1. Area calculated excluding buffet area.
2. Heat gain determined after kitchen design.
3. Occupancy, as % of seats or workstations: 8-11, 80%; 11-13, 25% (lunch break); 13-16, 80%; 16-17, 25%.
4. Occupancy, as % of seats: 8-12, 100%; 12-13, 0% (lunch break); 13-15, 100%; 15-17, 50%.
5. The area includes the whole floor, with corridors, walking areas and break-out spaces. In practice the landscape office is probably 6-7 m2/person.
6. Because of concurrency, the equipment load in printer rooms will be 20 W/m2.

Equipment means person-related items such as laptops, screens, IP telephones, mobile chargers and height adjustable desks. Other equipment means shared items such as projectors, flat screens, photocopiers and printers, plus standby load from building control systems, totalling 3 W/m2. There are no smokers in the building.

### Heating and cooling

* The supply system must meet the demand at design conditions.
* Room heating can use radiators, convectors, floor heating or another system that integrates well with the other services.
* Produce heat from district heating, and consider supplements such as heat pumps or direct hot water heating.
* Preferably use district cooling, with a COP of 5.
* Document sufficient cooling with simulations of selected rooms. For heating, document that the building can hold 20 °C at -12 °C outdoors, as described in DS418.
* State the total heating and cooling capacity for the entire building, so that the heat exchangers can be sized. Describe any assumptions.

### Space for installations

* **Basement:** start with a rule of thumb for the space needed, and tell the other disciplines. Include an initial layout in the drawings. Allocate areas for heating, cooling, fire station, ventilation (if applicable), sewage and electrical switchboards.
* **Basement to shafts:** plan how services get from the technical room to the shafts. Ventilation ducts take up a lot of room.
* **Shafts:** allow room for sewage, water, electrical cabling and garbage too, without detailed design. Pressure zones in a high-rise building mean more than one set of pipes for services such as heating, cooling and water. Work closely with the PM and Architecture consultants.
* **Floors:** include enough vertical and horizontal space for installations, mainly ventilation.
* **Maintenance:** provide optimal access to installations in plant rooms and along ducts and pipes.

## DGNB Lite criteria

MEP is responsible for:

* [ENV1.3 Primary energy need and degree covered by renewable energy](/Tools/DGNBLite.md#env13---primary-energy-need-and-degree-covered-by-renewable-energy-c------------points-total-50pts)
* [SOC3.2 Technical user comfort](/Tools/DGNBLite.md#soc32--technical-user-experience-c--------------points-total-300pts)
* [TEC4.4 Quality of the building envelope](/Tools/DGNBLite.md#tec44--quality-of-the-building-envelope-c------------points-total-50pts)
* [TEC4.5 Use and integration of building technology](/Tools/DGNBLite.md#tec45--use-and-integration-of-building-technology-c------------points-total-35pts)

MEP also supports:

* [ENV1.1 Building life cycle assessment](/Tools/DGNBLite.md#env11---building-life-cycle-assessment-b-c--------------points-total-350pts), led by Materials / LCA
* [ENV1.2 Sustainable resource use](/Tools/DGNBLite.md#env12---sustainable-resource-use-c--------------points-total-50pts), led by Materials / LCA

## Working with other disciplines

See [MEP on the shared page](/Subjects/WorkingTogether.md).
