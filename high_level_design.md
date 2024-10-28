This page details the requirements and high level design of the **MAST Unit** subsystem of the **MAST** project.

# Sites
We recognize two deployment sites for the **MAST** project.
* The development site at the Weizmann Institute in Rehovot, short name **_wis_**.  Used for development and testing of the project's components, before deployment to Neot Smadar.
* The target operational site at Neot Smadar in the Negev, short name **_ns_**.  

# Computers and their roles  

At this stage we recognize three types of computers: 

* **Control computers** (one per site, server class), named **`mast-<site-name>-control`** (e.g. **`mast-wis-control`**, **`mast-ns-control`**), responsible for: 

  * Controlling the instruments in the instruments-lab (cameras, stages, filter wheels, calibration lamps, etc.) 

  * Controlling and gathering environmental information from weather stations, etc. __eran__: weather stations should be controlled via a different computer (in the storage or instruments room) - see below. All components will query this computer for information.

  * Coordination of: 

    * Startup/shutdown of the facility according to environmental conditions, availability of targets, etc. 

    * Acquisition of scientific targets by controlling the **unit computers** (see below), analysis, storage and dissemination of results 

* **Enclosure computers** (two, standard pcs), named **`mast-ns-encl1`** and **`mast-ns-encl2`**, controlling the infrastructure:
  * Rolling roof.
  * Lights.
  * air conditioning.
  * etc.

* __eran__ **Weather and safety computer** - 

* **Unit computers** (edge computer class)
  * Twenty at the Neot Smadar site, named **`mast01`** to **`mast20`**, each controlling one **MAST** unit.  We commonly use the term **`mast-unit-pc`** for such computers.
  * One at the Weizmann site, named **`mastw`**, controlling the development/prototype unit at the Institute.

# Software components, responsibilities and provenance
This wiki discusses only the software running on the **`mast-unit-pc`** computers. The software on the **`mast-control-pc`** is left to further discussions.

## High level control
The high-level unit control is performed by code developed and deployed by the Weizmann Institute (**_WIS_**), on each one of the twenty **`mast01`** to **`mast20`** computers (**`mast-unit-pcs`**). 

The **`unit`** control code will be accessible via the **`MAST-Unit-Api`** provided by the RESTful UnitServer running on each **`mast-unit-pc`**.

The **`unit`** code uses low-level software (see below) to actually control the hardware.

## Low level control
The general intention is to use, as much as possible, third-party software components from the hardware suppliers for the low-level control of the hardware, as follows: 

| Subsystem | Provider|Model | Software | Software provenance |
|-----------|--------|--------|----------|---------------------|
| Mount | PlaneWave|L-550 | PWI4 API, L550 ASCOM driver | PlaneWave |
|Focuser| PlaneWave|Hedrick|PWI4 API, Hedrick ASCOM driver | PlaneWave | 
|Fiber coupler stage|Standa|8MT167-25LS-men1|Standa SDK, WIS driver| Standa, WIS|
|Acquisition/Guide Camera|ZWO/QHY|ASI183M/QHY183M /ASI294MM/QHY294M|ZWO ASCOM driver|ZWO| 
|Mirror covers|PlaneWave||PlaneWave ASCOM driver|PlaneWave|
|Internet Power Switch (IPS)|Digital Loggers Inc||DLI web API| DLI |

__eran__ I suggest specifying with the details all the functionality that is required for each component. For example: Focuser: Connect, Alive, readPos, posHistory, moveAbs, moveRel

# Project stages 

## Development  

The low-level subsystems (power, stage, covers, focuser, camera, mount, etc.) will be addressable.  The goal will be to test various scenarios and integrate them into the **`UnitApi`**.

We will develop full strategies for packaging and deploying the software on each-and-every of the **`mast-unit-pcs`**. 

## Commissioning  

We will commission many telescopes (and respective **`mast-unit-pcs`**) in a well-defined and preferably fully automated manner.  We will use additional software packages for: 

* Polar alignment of the telescopes 

* Generation of a per-unit pointing model. 

 

## Production  

* Only the high-level **`MAST-Unit-Api`** will be accessible via the **`UnitServer`**.  The low-level controls will be hidden. 
* All logical operations needed for science-mode operation will be integrated into the **`MAST-Unit-Api`**.
* The facility controlling software (planning, scheduling, security, environment monitoring, etc.) will be developed and running on the **`control-pc`**. This controlling software will control and monitor the **`mast-unit-pcs`** via the **`MAST-Unit-Api`**. 