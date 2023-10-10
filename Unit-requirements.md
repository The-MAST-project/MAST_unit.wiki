# MAST Unit requirements

This section details the requirements for a MAST Unit software implementation.

## Api availability
The required interfaces will be made available as:
* Local **`UnitApi`** calls.  These calls will be internally transformed to REST-ful calls to the respective **`UnitServer`**.
```python
from mast.unit.api import UnitApi, UnitRc

uid = 17
with u = UnitApi(unitId = uid):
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

## Functionalities
|Group|Id|**`UnitApi`** Method|Functionality|Level|
|-|-|-|:-|-|
|**Generic**|mast-cu-001|[startup](https://github.com/blumzi/MAST_unit/wiki/_new#startup)|Startup the unit, make it operational|high|
||mast-cu-002|[shutdown](https://github.com/blumzi/MAST_unit/wiki/_new#shutdown)|Shutdown the unit|high|
||mast-cu-003|[status](https://github.com/blumzi/MAST_unit/wiki/_new#status)|Report the unit's status|high|
||mast-cu-004|[abort](https://github.com/blumzi/MAST_unit/wiki/_new#abort)|Abort any in-progress activity|high|
|**Power**|||||
|**Telescope**|mast-cu-005|[slewToCoordinates](https://github.com/blumzi/MAST_unit/wiki/_new#slewtocoordinates)|Slew telescope to sky coordinates|low|

Functionality levels:
* high: will be implemented by the **`UnitApi`**
* low:  will be implemented by subsystems Api (TBD)

### startup
```python
try:
  st = unit.startup()
except UnitApiException as e:
  reportError(e)

while is_active(st.activities, UnitActivities.StartingUp):
  time.sleep(1000)
  st = unit.status()
```
Initiates a startup sequence in all the subsystems.  When the `StartingUp` activity ends:
* The mount, camera, focuser, stage and covers will be powered up
* The mount will be at the Home position 
* The camera will be at the cooling set point (or lower) 
* The stage will be at the StagePosition.Science position 
* The covers will be open 
* The focuser will be at the initial position

If all the subsytems became operational, then the `is_operational` status field will become **`True`**.

### shutdown
```python
try:
  st = unit.shutdown()
except UnitApiException as e:
  reportError(e)

while is_active(st.activities, UnitActivities.ShuttingDown):
  time.sleep(1000)
  st = unit.status()
```
Initiates a shutdown sequence in all the subsystems.  When the `ShuttingDown` activity ends: 
* The mount will be at the `Park` position 
* The camera will be warming up
* The stage will be at the `StagePosition.Science` position 
* The covers will be closed
* The focuser will stay at its last position
* The mount, camera, focuser, stage and covers will be powered down

### status
```python
try:
  st = unit.status()
except UnitApiException as e:
  reportError(e)
```
Returns a [UnitApi status](https://github.com/blumzi/MAST_unit/wiki/unitapi-status#the-unitapi-status).

### abort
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

### slewToCoordinates
```python
from mast.unit.api import SkyCoordinates

try:
  unit.slewToCoordinates(primary=12.345, secondary=23.456, coordType=SkyCoordinates.RaDec, timeout=20)
except UnitException as e:
  reportError(e)
```
Slews the telescope to the provided coordinates.  The following `SkyCoordinates` will be implemented
```python
class SkyCoordinates(Enum):
  RaDec = 1
  AltAz = 2
  HaDec = 3
```
If the optional `timeout` parameter is provided (seconds, default: None), the slew will be aborted if not done within the specified number of seconds.
