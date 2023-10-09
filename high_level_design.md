This page details the requirements and high level design of the **MAST Unit** subsystem of the **MAST** project.

# Computers and their roles  

At this stage we recognize two types of computers: 

* **Controll computer** (one, server class) for the whole facility, named **`mast0`**, commonly known as **`control-pc`**, responsible for: 

  * Controlling the instruments in the instruments-lab (cameras, stage, calibration lamps, etc.) 

  * Controlling and gathering environmental information from weather stations, etc. 

  * Controlling the infrastructure (rolling roof, lights, doors, security, air-conditioning, etc.) 

  * Coordination of: 

    * Startup/shutdown of the facility according to environmental conditions, availability of targets, etc. 

    * Acquisition of scientific targets by controlling the **unit computers** (see below), analysis, storage and dissemination of results 

 

* **Unit computers** (twenty, edge computer class), named **`mast01`** to **`mast20`**, each controlling one **MAST** unit.  We commonly use the term **`unit-pc`** for such computers. 

# Software components, responsibilities and provenance
This wiki discusses only the software running on the **`unit-pc`** computers. The software on the **`control-pc`** is left to further discussions.

## High level control
The high-level unit control is performed by code developed and deployed by the Weizmann Institute (**_WIS_**), on each one of the twenty **`mast01`** to **`mast20`** computers (**`unit-pcs`**). 

The **`unit`** control code will be accessible via the **`Unit-Api`** provided by the RESTful UnitServer running on each **`unit-pc`**.

The **`unit`** code uses low-level software (see below) to actually control the hardware.

## Low level control
The general intention is to use, as much as possible, third-party software components from the hardware suppliers for the low-level control of the hardware, as follows: 

| Subsystem | Provider/Model | Software | Software provenance |
|-----------|----------------|----------|---------------------|
| Mount | PlaneWave/L-550 | PWI4 API, L550 ASCOM driver | PlaneWave |
|Focuser| PlaneWave/Hedrick|PWI4 API, Hedrick ASCOM driver | PlaneWave | 
|Fiber coupler stage|Standa/8MT167-25LS-men1|Standa SDK, WIS driver| Standa, WIS|
|Acquisition/Guide Camera|ZWO/QHY ASI183M/QHY183M /ASI294MM/QHY294M|ZWO ASCOM driver|ZWO| 
|Mirror Covers|PlaneWave|PlaneWave ASCOM driver|PlaneWave|
|IPS (Internet Power Switch)|Digital Loggers Inc|DLI web API| DLI |