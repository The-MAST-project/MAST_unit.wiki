# Classes
This section details some of the basic classes we are using and their purpose

## Activities
Provides a mechanism for knowing what activities are in progress.  The activities are maintained as bitfields by components (see below)
that have long-running procedures (`Component`s inherit from `Activities`).

Activities can be:
* Started with `start_activity(activity)`
* Ended with `end_activity(activity)`
* Checked with `is_active(activity)`

The `Timing` class keeps the start/stop times and duration of an activity.

This is the actual implementation of the `Activities` class.

```python
class Timing:
    start_time: datetime.datetime
    end_time: datetime.datetime
    duration: datetime.timedelta

    def __init__(self):
        self.start_time = datetime.datetime.now()

    def end(self):
        self.end_time = datetime.datetime.now()
        self.duration = self.end_time - self.start_time


class Activities:

    Idle: IntFlag = 0

    def __init__(self):
        self.activities: IntFlag = Activities.Idle
        self.timings = dict()

    def start_activity(self, activity: IntFlag):
        self.activities |= activity
        self.timings[activity] = Timing()
        self.logger.info(f"started activity {activity.__repr__()}")

    def end_activity(self, activity: IntFlag):
        if not self.is_active(activity):
            return
        self.activities &= ~activity
        self.timings[activity].end()
        self.logger.info(f"ended activity {activity.__repr__()}, duration={self.timings[activity].duration}")

    def is_active(self, activity):
        return (self.activities & activity) != 0

    def is_idle(self):
        return self.activities == 0

    def __repr__(self):
        return self.activities.__repr__()
```


The first lines in the [example](#example) below implement some activities for the `Mount` class.

## Component

This class actually defines the contract that needs to be implemented by its instantiations.  An inheriting class that fails to implement any of the properties or methods detailed below will trigger an Exception.  Some implementations may be trivial, some very complicated, but they must exist.

For example, inheritors of the `Component` class _MUST_ implement:
* A `startup(self)` method.  For some components this may be empty.
* A `shutdown(self)` method.
* A `status(self)` method that returns a `dictionary`.
* A `detected(self)` property returning a `boolean`.  It will be `True` if the driver detected the hardware it needs to control, `False` otherwise.
* A `connected(self)` property.  It will be `True` if the driver managed to connect to the hardware.  It may disconnect afterwards and maybe connect again.
* An `operational(self)` property that returns a `boolean`.  Usually will be a combination (logical _AND_) of the `powered`, `detected` and `connected` properties.



The `Component` class is abstract (inherits from __ABC__ - the _Abstract Base Class_)

```python

from abc import ABC, abstractmethod

class Component(ABC, Activities):

    @abstractmethod
    def startup(self):
        """ Called whenever an observing session starts (at sun-down or when safety returns) """
        pass

    @abstractmethod
    def shutdown(self):
        """ Called whenever an observing session is terminated (at sun-up or when becoming unsafe) """
        pass

    @abstractmethod
    def abort(self):
        """
        Immediately terminates any in-progress activities and returns the component to its
         default state.
        """
        pass

    @abstractmethod
    def status(self) -> dict:
        """ Returns the component's current status """
        pass

    @property
    @abstractmethod
    def name(self) -> str:
        """The getter method for the abstract name property."""
        pass

    @name.setter
    @abstractmethod
    def name(self, value: str):
        """The setter method for the abstract name property."""
        pass

    @property
    @abstractmethod
    def operational(self) -> bool:
        """The getter method for the abstract name property."""
        pass

    @operational.setter
    @abstractmethod
    def operational(self, value: str) -> bool:
        """The setter method for the abstract name property."""
        pass

    @property
    @abstractmethod
    def why_not_operational(self) -> List[str]:
        """ Returns a list of reasons for why this component is not operational """
        pass

    @property
    @abstractmethod
    def detected(self) -> bool:
        """ Did the driver find the hardware it manages? """
        pass

    @property
    @abstractmethod
    def connected(self) -> bool:
        """ Did the driver manage to connect the hardware it manages? """
        pass

```

### Example
This is an exmple (skeletal, non-functional) of a `Mount` class that implements the `Component` interface.

The first lines declare some mount-specific activities:

```python
from enum import IntFlag, auto
from common.utils import RepeatTimer

class MountActivities(IntFlag):
  StartingUp = auto()
  ShuttingDown = auto()
  Parking = auto()
  Slewing = auto()
  Homing = auto()
```

Then we declare the Mount class, with its inheritances:

```python

class Mount(Mastapi, Component, SwitchedPowerDevice, NetworkedDevice, AscomDispatcher):

    def __init__(self):
        self.conf: dict = Config().toml['mount']
        self._logger: logging.Logger = logging.getLogger('mast.unit.mount')
        init_log(self._logger)

        SwitchedPowerDevice.__init__(self, self.conf)
        Component.__init__(self)
        NetworkedDevice.__init__(self, self.conf)

        self.pw: pwi4_client = pwi4_client.PWI4()

        self.timer: RepeatTimer = RepeatTimer(interval=1, function=ontimer)
        self.timer.start()


    def startup(self):
        self.start_activity(MountActivities.StartingUp)
        if not self.is_on():
            self.power_on()
        self.find_home()

    def park(ra: float, dec: float):
        self.start_activity(MountActivities.Parking)
        self.pw.park()

    def find_home(self):
        self.start_activity(MountActivities.FindingHome)
        self.pw.find_home()   # call the PlaneWave SDK to home the mount

        
        ...
```

The class uses a timer to periodically check what's going on and whether any of the in-progress acitivites has ended.  The timer handling function is:

```python

    def ontimer(self):
        if not self.connected:
            return

        status = self.pw.status()                                  # get the PlaneWave status
        if self.is_active(MountActivities.FindingHome):            # we started a `FindingHome` activity
            if not status.mount.is_slewing:                        #  and the mount is no longer slewing
                self.end_activity(MountActivities.FindingHome)     #  we end the activity
                if self.is_active(MountActivities.StartingUp):     # was this part of a `StartingUp` activity?
                    self.end_activity(MountActivities.StartingUp)  #  if it was, end the `StartingUp`

        if self.is_active(MountActivities.Parking):                # same as above, but for `Parking` and `ShuttingDown`
            if not status.mount.is_slewing:
                self.end_activity(MountActivities.Parking)
                if self.is_active(MountActivities.ShuttingDown):
                    self.end_activity(MountActivities.ShuttingDown)
                    self._was_shut_down = True
                    self.power_off()

        if self.is_active(MountActivities.Slewing):                # check if a `Slewing` activity was in progress and if it ended
            if not status.mount.is_slewing:
                self.end_activity(MountActivities.Slewing)

        #
        # We can use this handler to detect activities that are `stuck` (started too long ago)
        #  and try to `self-heal`
        #
```

The `Mount` class implements (as mandated by the `Component` class) a `status()` method:

```python

    def status(self) -> dict:
        """
        Returns the ``mount`` subsystem status
        :mastapi:
        """
        ret = self.power_status() | self.ascom_status() | self.component_status()
        ret |= {
            'errors': self.errors,
        }

        if self.connected:
            st = self.pw.status()
            ret |= {
              'tracking':       st.mount.is_tracking,
              'slewing':        st.mount.is_slewing,
              'axis0_enabled':  st.mount.axis0.is_enabled,
              'axis1_enabled':  st.mount.axis1.is_enabled,
              'ra_j2000_hours': st.mount.ra_j2000_hours,
              'dec_j2000_degs': st.mount.dec_j2000_degs,
              'ha_hours':       st.site.lmst_hours - st.mount.ra_j2000_hours,
              'lmst_hours':     st.site.lmst_hours,
              'fans':           True,  # TBD
            }

        time_stamp(ret)
        return ret
```

A typical query/response (albeit for a `Focuser` component) would be:

Query:
```bash

$ wget -o /dev/null --no-proxy -O - http://mast01:8000/mast/api/v1/unit/focuser/status| jq
```
Response (annotated):
```python
{
  "response": {
    "value": {
      "powered": true,                                      #   self.power_status()

      "detected": true,                                     # +--
      "connected": true,                                    # |
      "activities": 1,                                      # |
      "activities_verbal": "<FocuserActivities.Moving: 1>", # | self.component_status()
      "operational": true,                                  # |
      "why_not_operational": [],                            # |
      "was_shut_down": false,                               # +--

      "moving": false,                                      # +--
      "lower_limit": 0,                                     # |
      "upper_limit": 30000,                                 # | focuser-specific status
      "position": 5288,                                     # |
      "known_as_good_position": 15000,                      # +--

      "time_stamp": "2024-05-08T04:37:03.784804"            #   all statuses are time-stamped
    }
  }
}
```

## PowerSwitch

This is our driver for the _Digital Logger Inc._ web power switches.  It uses our own [fork](https://github.com/blumzi/python-dlipower) of [this](https://github.com/dwighthubbard/python-dlipower/tree/master) public-domain repository

The driver uses the [beautiful-soup](https://pypi.org/project/beautifulsoup4/) Python package to interact with the switch's web page.

We use this driver to:
* Upload names of outlets to the switch
* Check if outlets are On/Off
* Turn outlets On/Off 

## SwitchedPowerDevice

This class defines a device which has its power controlled by an outlet in a `PowerSwitch` web power switch (see above).

It is a convenience class that:
* Reads the relevant configuration entry for the `switch` and `outlet` elements
* Uses a `PowerSwitch` instance to control the relevant outlet

```python

class SwitchedPowerDevice:

    def __init__(self, conf: dict):
        """
        We expect a 'power' entry in the configuration dictionary
            power = {switch=<switch-name>, outlet=<outlet-number>}
        """
        if 'power' not in conf:
            raise Exception(f"Missing 'power' entry in '{conf}'")

        power_conf = conf['power']
        if 'switch' not in power_conf or 'outlet' not in power_conf:
            raise Exception(f"Either 'switch' or 'outlet' (or both) missing from configuration '{power_conf}'")

        if not isinstance(power_conf['switch'], str):
            power_conf['switch'] = str(power_conf['switch'])

        if not isinstance(power_conf['outlet'], int):
            power_conf['outlet'] = int(power_conf['outlet'])

        self.switch: PowerSwitch | None = None
        try:
            self.switch = PowerSwitchFactory.get_instance(power_conf['switch'])
        except Exception as e:
            pass
        self.outlet = power_conf['outlet']
        self.delay_after_on = power_conf['delay-after-on'] if 'delay-after-on' in power_conf else 0
        if self.switch:
            self.switch_logger = self.switch.power_logger
            self.switch_logger.setLevel(logging.INFO)

    def power_on(self):
        if self.switch and not self.switch.is_on(self.outlet):
            self.switch.on(self.outlet)
            if self.delay_after_on:
                outlet_name = self.switch.get_outlet_name(self.outlet)
                self.switch_logger.info(f"delaying {self.delay_after_on} sec. after powering ON ({outlet_name})")
                time.sleep(self.delay_after_on)

    def power_off(self):
        if self.switch and not self.switch.is_off(self.outlet):
            self.switch.off(self.outlet)

    def cycle(self):
        if self.is_on():
            self.power_off()
            time.sleep(3)
            self.power_on()
        else:
            self.power_on()

    def is_on(self) -> bool:
        if not self.switch:
            return False
        return self.switch.outlet_status(outlet=self.outlet) == 'ON'

    def is_off(self) -> bool:
        return self.switch.outlet_status(outlet=self.outlet) == 'OFF'

    def power_status(self):
        return {
            'powered': self.is_on(),
        }
```