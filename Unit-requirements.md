# MAST Unit requirements

This section details the requirements for a MAST Unit software implementation.

## Api availability
The required interfaces will be made available as:
* Local **`UnitApi`** calls.  These calls will be internally transformed to REST-ful calls to the respective **`UnitServer`**.
```python
from mast.unit.api import UnitApi, UnitRc

uid = 17
with u = UnitApi(id = uid):
  rc,err,st = u.status()
  if not st.is_operational:
    rc,err,st = u.startup()
    if rc == UnitRc.Success:
       rc,err,st = u.status()
       while not s.is_operational:  # timeout?
         time.sleep(1000)
         rc,err,st = u.status()

   print(f'Unit {u.id} is operational\n')
```
* Direct REST-ful calls to **`UnitServer`**
```
wget -O - -o /dev/null http://mast07:8000/mast/api/v1/unit/status
```
* Optionally via a [Jupyter Notebook](https://jupyter.org/) interface

## Corrections
Whenever the unit is guiding it may perform mount corrections on one or both axes.
* Whenever a guiding routine is initiated the unit will create a new _corrections-list_
* This holds for both the [unit.guiding](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitguiding) and the [unit.acquisition](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitacquisition) functionalities
* A _corrections-list_ will have:
  * A unique id, allocated at the unit
  * A list of corrections (see below)
* The unit's status structure will contain the latest _corrections-list_ id (whether guiding has ended or not)
* The unit will implement a method for retrieving a _corrections-list_ by its id.
* The _corrections-list_ will be incorporated as a Table in the FITS header of each acquired spectrum.

```python
from dataclasses import dataclass

@dataclass
class Correction:
    __slots__ = ("ra", "dec", "time")
    ra:   float|None         # RA correction
    dec:  float|None         # DEC correction
    time: datetime.datetime  # UTC

@dataclass
class CorrectionList:
    id:   uint32
    list: List[Correction]
```

## Functionalities
|Group|Id|Functionality|Description|Level|
|-|-|:-|:-|-|
|**Unit**|mast-cu-001|[unit.startup](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitstartup)|Startup the unit, make it operational|high|
||mast-cu-002|[unit.shutdown](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitshutdown)|Shutdown the unit|high|
||mast-cu-003|[unit.status](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitstatus)|Report the unit's status|high|
||mast-cu-004|[unit.abort](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitabort)|Abort any in-progress activity|high|
||mast-cu-005|[unit.solve](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitsolve)|Solve the sky position|high|
||mast-cu-006|[unit.guiding](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitguiding)|Start/stop guiding|high|
||mast-cu-007|[unit.acquisition](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitacquisition)|Start/stop acquiring a target|high|
||mast-cu-008|[unit.corrections](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitcorrections)|Get the unit's corrections list|high|
||mast-cu-009|[unit.focus](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitfocus)|Focus|high|
|**Power**|mast-cu-050|[power.turn_on](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#powerturn_on)|Turns a power socket ON|low|
||mast-cu-051|[power.turn_off](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#powerturn_off)|Turns a power socket OFF|low|
||mast-cu-052|[power.is_on](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#poweris_on)|Gets a power socket's state|low|
|**Mount**|mast-cu-060|[mount.slewToCoordinates](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#mountslewtocoordinates)|Slew mount to sky coordinates|low|
|**Camera**|mast-cu-070|[camera.expose](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#cameraexpose)|Expose the guiding camera|low|
|**Cover**|mast-cu-080|[cover.open/close](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#coveropenclose)|Open/close mirror cover|low|
|**Stage**|mast-cu-090|[stage.move](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements/_edit#stagemove)|Move stage to pre-defined position|low|


Functionality levels:
* high: will be implemented by the **`UnitApi`**
* low:  will be implemented by subsystems Api (TBD)

### unit.startup
```python
from mast.api.unit import UnitApi, UnitActivities
from mast.api import ApiException

unit = UnitApi(id = 17)
try:
  st = unit.startup()
except ApiException as e:
  reportError(e)

while unit.is_active(UnitActivities.StartingUp):
  time.sleep(1000)
```
<i>**Sagi:** Let's name the stage positions Spectra and Imaging (avoid science, as this might be confusing). When starting up and shutting down, the stage should be in Imaging position </i><br>
**Arie**: Fixed

Initiates a startup sequence in all the subsystems.  When the `StartingUp` activity ends:
* The mount, camera, focuser, stage and covers will be powered up
* The mount will be at the Home position 
* The camera will be at the cooling set point (or lower) 
* The stage will be at the StagePosition.Spectra position 
* The covers will be open 
* The focuser will be at the initial position

If all the subsytems became operational, then the `is_operational` status field will become **`True`**.

### unit.shutdown
```python
from mast.api.unit import UnitApi, UnitActivities
from mast.api import ApiException

unit = UnitApi(id = 17)
try:
  st = unit.shutdown()
except ApiException as e:
  reportError(e)

while unit.is_active(UnitActivities.ShuttingDown):
  time.sleep(1000)
```
Initiates a shutdown sequence in all the subsystems.  When the `ShuttingDown` activity ends: 
* The mount will be at the `Park` position 
* The camera will be warming up
* The stage will be at the `StagePosition.Spectra` position 
* The covers will be closed
* The focuser will stay at its last position
* The mount, camera, focuser, stage and covers will be powered down

### unit.status
```python
from mast.api.unit import UnitApi
from mast.api import ApiException

unit = UnitApi(id = 17)
try:
  st = unit.status()
except ApiException as e:
  reportError(e)
```
Returns a [UnitApi status](https://github.com/blumzi/MAST_unit/wiki/unitapi-status#the-unitapi-status).

### unit.abort
```python
try:
  unit.abort()
except UnitApiException as e:
  reportError(e)
```
Initiates an abort sequence.  All susbsytems will abort **_as-soon-as-possible_** any *in-progress* activities.

Guidelines:
* This requirement implements an **_Emergency Button_** feature which can be activated when things go wrong or take too long.
* All hardware subsystems (mount, focuser, stage, camera, covers, etc.) will remain at their current position but stop whatever they were doing.
* A `UnitActivities.Aborting` activity will be started.  It will end when all subsystems have aborted their pending activities.
<i>**Sagi:** What is the status when Aborting ends? Idle?</i><br>
**Arie**: When there are no in-progress activities, that's the definition of Idle.


### mount.slewToCoordinates
```python
from mast.api.mount import MountApi
from mast.api import CoordinateTypes, ApiException

mount = MountApi(id  = 17)
try:
  mount.slewToCoordinates(primary=12.345, secondary=23.456, coordType=CoordinateTypes.RaDec, timeout=20)
except ApiException as e:
  reportError(e)
```
Slews the telescope to the provided coordinates.  The following `CoordinateTypes` will be implemented
```python
class CoordinateTypes(Enum):
  RaDec = 1
  AltAz = 2
  HaDec = 3
```
If the optional `timeout` parameter is provided (seconds, default: None), the slew will be aborted if not done within the specified number of seconds.

### camera.expose
```python
from mast.api.camera import CameraApi, CameraActivities
from mast.api import ApiException

camera = CameraApi(id = 17)
try:
  camera.expose(seconds=20, path="where-to-put-it-and-how-to-name-it")
  while camera.is_active(CameraActivities.Exposing)
    time.sleep(2000)
except ApiException as e:
  reportError(e)
```
<i>**Sagi:** Is sleep in units of seconds? Should the sleep time be related to the exposure time+some_buffer ?<\i>
Starts an exposure of the guiding camera to the sky.  Returns the full path of the saved image file on the unit's computer (i.e. 17 in this example)<br>
**Arie**: `time.sleep` works with milliseconds<br>
**Arie**: This sleep period is between checks if the camera is active, not total sleep after exposure<br>
**Arie**: This is a low level exposure, not affiliated to an acquisition, so we don't have a specific place to put it.  I changed the `path` to be a user-supplied parameter.

### cover.open/close
```python
from mast.api.cover import CoverApi, CoverActivities
from mast.api import ApiException

cover = CoverApi(id = 17)
try:
  stat = cover.open()
except ApiException as e:
  reportError(e)

while cover.is_active(CoverActivities.Opening):
  time.sleep(2000)
print('cover is open')

try:
  stat = cover.close()
except ApiException as e:
  reportError(e)
```

### stage.move
```python
from mast.api.stage import StageApi, StageActivities, StagePositions
from mast.api import ApiException

stage = StageApi(id = 17)
try:
  path = stage.move(StagePositions.Image)
  while stage.is_active(StageActivities.Moving)
    time.sleep(2000)
except ApiException as e:
  reportError(e)
```
The following stage positions will be defined:
```python
class StagePositions(Enum):
  Image = 1
  Spectra = 2
```
<i>**Sagi:** We should have Image=1;Spectroscopy=2;  Sleep time is in seconds? This should be related to stage speed and required travel + some_buffer</i>
Initiates a stage movement to the specified stage position.

**_Notes_**:
* The stage encoder values for the stage positions are per-unit configuration.

### unit.solve
```python
from mast.api.unit import UnitApi, UnitActivities
from mast.api.stage import StagePositions

unit = UnitApi(id = 17)
try:
  unit.solve(position=StagePositions.Spectra, seconds=20, focus=True)
except ApiException as e:
  reportError(e)

while unit.is_active(UnitActivities.Solving):
  time.sleep(2000)

stat = unit.status()
if stat.solving.succeeded and not stale(stat.solving.timestamp, 2):
  ra  = stat.solving.ra                # the solved coordinates
  dec = stat.solving.dec
  corr = stat.solving.correction
  if corr:                             # if None, a mount correction is not needed
    corr_ra = corr.ra                  # the ra  correction needed (float|None)
    corr_dec = corr.dec                # the dec correction needed (float|None)
else:
  print('failed or stale position solving')
```
Initiates an on-sky position solving sequence:  
* Move the stage to the specified position, if not already there
* If the mount is not already tracking, start tracking.
* If the `focus` parameter is **`True`**, run a focus loop 
* Take an exposure (for the specified amount of `seconds`)
* Attempt to plate-solve (with mount coordinates as initial position)
* If plate-solving succeeds, update `status.solving.success` and `stat.solving.timestamp`.

<i>**Sagi:** here is the coordinates reported by the solve (center of image) stored ?</i><br>
**Arie**: See in the code above `ra = stat.solving.ra` and `dec = stat.solving.dec`<br>

### unit.guiding
The `unit` will implement `start_guiding` and `stop_guiding` methods.
```python
from mast.api.unit import UnitApi, UnitActivities

unit = UnitApi(id = 17)
try:
  guiding_id = unit.start_guiding(ra=xx.xxxx, dec=yy.yyyy, seconds=s, acquisition_id=XX)
except ApiException as e:
  reportError(e)

while not unit.is_active(UnitActivities.Guiding):
  time.sleep(2000)  # wait for guiding to start

# do some science, take spectra, etc.

unit.stop_guiding()
while unit.is_active(UnitActivities.Guiding):
  time.sleep(1000)  # wait for the guiding to end
```
Start guiding:
* The unit will allocate:
  * A new _guiding-id_ and a new directory for saving the guiding images
  * A new _corrections-list_, initiated with the supplied coordinates.
* The unit will start guiding with sampling interval of `seconds`
* The unit's `status.is_guiding` will be **`True`** while guiding and **`False`** otherwise.
* The unit's `status.guiding` will be a structure with:
  * The _guiding-id_ as `status.guiding.id`
  * The _corrections-list_ as `status.guiding.corrections`
* The unit's `status.corrections_id` will always contain the id of the latest _corrections-list_ (initially **`None`**)

### unit.acquisition
The unit will implement `start_acquisition` and `stop_acquisition` functionalities.

```python
from mast.api.unit import UnitApi, UnitActivities

unit = UnitApi(id = 17)
try:
  acquisition_id, why_not = unit.start_acquisition(ra=xx.xxxx, dec=yy.yyyy, seconds=s)
except ApiException as e:
  reportError(e)

if not acquisition_id:  # an acquisition could not be started
  reportReason(why_not)

while not unit.is_active(UnitActivities.Acquisition):
  time.sleep(2000)  # wait for acquisition to start

# do some science, take spectra, etc.

unit.stop_acquisition()
while unit.is_active(UnitActivities.Acquisition):
  time.sleep(1000)  # wait for the acquisition to end
```
#### Method `unit.start_acquisition`
Syntax:
```python
unit.start_aquisition(target_ra, target_dec, seconds=300, acquisition_id)
```
Parameters:
* **`acquisition_id`** - A unique ID supplied by the caller

Theory of Operation:
* If the target is not observable, return `false` and the reason why will be "not observable"
* The **_acquisition_id_** parameter will be supplied by the caller
* The unit will allocate a per-acquisition storage area on the local machine according to the [Storage Management](https://github.com/blumzi/MAST_unit/wiki/Unit-Data-Package/_edit#storage-management) guidelines
* Slew mount to target
* Perform the `unit.solve(position=StagePositions.Image, seconds=20, focus=True)` functionality
  * While fiber position is not within 0.5arcsec from the required position, correct the mount and repeat previous step
* Perform the unit.solve(position=StagePositions.Spectra) functionality
  * While fiber position is not within 0.3arcsec from the required position, correct the mount and repeat previous step
* Perform `unit.start_guiding`
* Set `unit.status.ready_for_spectra` to **`True`**

#### Method unit.stop_acquisition
Syntax:
```python
unit.stop_acquisition()
```
Theory of operation:
* Perform `unit.stop_guiding`
* Perform `mount.stop_tracking`
* Perform `unit.solve(position=StagePositions.Image)`
* Set `unit.status.ready_for_spectra` to **`False`**
* Perform end-of-acquisition as per 

### unit.corrections
The unit will allow retrieving of a _corrections-list_ for
* An `acquisition_id` returned by `unit.start_acquisition`
* A `guiding_id` returned by `unit.start_guiding`

```python
from mast.api.unit import UnitApi

unit = UnitApi(id = 17)
guiding_id = unit.start_guiding(ra=xx.xxxx, dec=yy.yyyy, seconds=s)
...
unit.stop_guiding()
corrections = unit.corrections(guiding_id=guiding_id)
```
or

```python
from mast.api.unit import UnitApi

unit = UnitApi(id = 17)
acquisition_id = unit.start_acquisition(ra=xx.xxxx, dec=yy.yyyy, seconds=s)
...
unit.stop_acquisition()
corrections = unit.corrections(acquisition_id=acquisition_id)
```
The _corrections-list_ will be incorporated by the controlling software as a Table in the spectra's FITS header.

## Power
The `power` subsystem will maintain a mapping of socket enumerations to socket numbers.  The mapping will be initially loaded from the unit's configuration file.

The following socket enumeration is defined:
```python
class Socket(Enum)
  Mount = 1
  Camera = 2
  Stage = 3
  Focuser = 4
  Cover = 5
  Computer = 6
```
### power.is_on
Gets a power socket's state.
```python
from mast.api.power import Socket, PowerApi
from mast.api import ApiException

power_switch = PowerApi(id = 17)
try:
  onoff = power_switch.is_on(Socket.Cover)
except ApiException as e:
  reportError(e)
```

### power.turn_on
Turns ON a power socket
```python
from mast.api.power import Socket, PowerApi
from mast.api import ApiException

power_switch = PowerApi(id = 17)
if not power_switch.is_on(Socket.Cover):
  try:
    power_switch.turn_on(Socket.Cover)
  except ApiException as e:
    reportError(e)
```
### power.turn_off
Turns OFF a power socket
```python
from mast.api.power import Socket, PowerApi
from mast.api import ApiException

power_switch = PowerApi(id = 17)
if not power_switch.is_on(Socket.Cover):
  try:
    power_switch.turn_on(Socket.Cover)
  except ApiException as e:
    reportError(e)
```

### unit.focus
* Slew to a nearest bright star (requires a custom catalogue of isolated bright sources of magnitudes 9 to 14). 
* Perform `unit.solve(StagePosition.Image)` functionality
  * If bright star not in center of field, apply correction and repeat
* Perform `unit.autofocus` functionality