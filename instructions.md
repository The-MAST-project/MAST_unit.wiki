# Observing with mast-wis (prototype at the institute)
## Opening up
* Turn off outside light projectors from the electricity cupboard in our corridor (Fig 5).
* Open the lock (דוד), free the AC pipe and roll structure so that it blocks the lamp behind.
* Bring the monitor stand to place, switch on screen.
* Insert the Covers power cable to the power switch (socket no. 5 at the back)
* Release (by turning counter-clockwise) the RA & Dec screws on the mount.
* Switch on the mount power (big black switch on the mount)

## Software
* Open the PlaneWave Shutter control interface and open the shutters (currently shutter 2 is faulty - remains in place, almost fully closed). See Fig 1.
* Open the PWI4 interface (Fig 2).
* Open the Fast API browser window (Fig 3). URL: http://127.0.0.1:8000/docs#/
* Open the PyCharm window (Fig 4).
* Additional initializations…


Instructions for the various tasks: autofocus, acquisitions, general exposure sequences, stage movements…


Troubleshoot…
## Closing down
* Close the Covers with the low-level control (Fig 1). First fully closing shutter 4, then jog-closing carefully shutters 1 & 3 until they touch the partially open shutter 2.
* Disconnect the Covers power cable from the power switch.
* Switch off the mount power (big black switch on the mount).
* Tighten the RA & Dec screws on the mount, the OTA pointing straight up to Zenith.
* Switch off the screen.
* Turn monitor stand back alongside the concrete block.
* Roll back the structure (be careful not to hit the OTA and weights).
* Make sure that the AC is in place and powered on.
* Lock the door.
* Turn back on the outside lights.
 
## Accessing the files
All the **MAST** related files are maintained in a directory on the machine **`mast-wis-control`** (later on, when there’ll be a **`ns`** site at Neot Smadar, we’ll also have a **`mast-ns-control`** machine).  We will refer to this shared area as the **`<MAST-SHARE>`**.

The files reside under `/Storage/mast-share`, which is exported both via _NFS_ (for Linux and Mac machines) and _CIFS_ (for Windows machines).



### Files organization
* Each and every **MAST-Unit** will have its files in a folder by the name of the unit, e.g. `mastw` for the **MAST-Unit** at the Weizmann Institute.
* Under the unit-specific folder there are daily-session sub-folders (noon-to-noon).
* Each daily-session folder will contain:
  * The **MAST-Unit** log file for the specific date (named `mast-unit-log.txt`)
  * An `Acquisitions` folder (if there were any acquisitions at the specific date) 
  * An `Autofocus` folder (if there were any autofocus runs  at the specific date)
  * An `Exposures` folder (if there were any independent, i.e. not for autofocus or acquisition, exposures at the specific date)
  * Within these subfolders there will be sequence-specific folders, for each acquisition, autofocus or exposure during the specific date.

### Access via NFS (for Linux and Mac machines)
* Super user privileges are needed
* The _NFS_ share is `mast-wis-control:/Storage/mast-share`.  It is exported `read-write` to the Weizmann subnets

### Access via CIFS (for Windows machines)
In order to access the **`<MAST-SHARE>`** from a Windows machine one needs to:
* Open a _File Explorer_ 
* In the tool bar on the left side, locate _Network_ and `<Right-Click>` it.
* Select _Map Network Drive_
* In the window that pops up:
  * Choose the drive letter (or just use the suggested one)
  * In the `Folder` field enter `\\mast-wis-control\mast-share`
  * Turn ON `Connect using different credentials`
  * Press `Finish`
* A window will open to get the credentials
  * Enter `mast` as the user name
  * Enter the well known password as the `Password`
  * Toggle ON `Remember my credentials`
  * Press `OK`

A new _File Explorer_ window will open with the contents of the **`MAST-SHARE`**

## Misc
* [Weather/seeing](https://www.meteoblue.com/en/weather/outdoorsports/seeing/rehovot_israel_293725)

## Figures/Screenshots

### Fig 1 - Shutter control interface (the low-level window is currently required only for the closing of the shutters in the specific sequence and using the Jog Close.)
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/Shutter-low-level-ctrl.PNG" width="963" height="510">


### Fig 2 - PWI4 interface
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/PWI4-Interface.PNG" width="1338" height="843">


### Fig 3 - FastAPI webpage
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/Fast-API.PNG" width="1657" height="804">

### Fig 4 - PyCharm window
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/PyCharm.PNG" width="1652" height="965">

### Fig 5 - Outside light in the electricity cupboard
<img src="https://github.com/The-MAST-project/MAST_unit/blob/master/images/pergula_switch.JPG" width="567" height="425">


