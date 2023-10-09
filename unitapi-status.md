# The **`UnitApi`** status

All the **`UnitApi`** methods report the unit's current status in a `JSON` formatted structure, in their `Response.Status` field, as in the examples below.

A unit's status can be also explicitly be retrieved by calling the unit's `status` method, as in:
```
wget -O - -o /dev/null http://mast01:8000/mast/api/v1/unit/status
```

The data reflects the unit's and its subsystems' status at a given point-in-time.  It is fully time-stamped so the caller can ascertain its relevance.

Below are a few examples of statuses, at various stages of the **`UnitServer`**'s lifecycle.
The examples are annotated with `# comments`, which are not part of the produced `JSON` content.

## Initial status
When the **`UnitServer`** is started, before the unit's startup procedure has been called and before the unit has been connected the status would be:
```javascript
{
  "power": {                                    # the 'power' subsystem
    "sockets": [                                # list of 'power' sockets
      {
        "name": "Mount",                        # the socket's common name
        "state": 0,                             # the numeric state value (0 - OFF, 1 - ON)
        "state_verbal": "Off"                   # the verbal state value
      },
      {
        "name": "Camera",
        "state": 0,
        "state_verbal": "Off"
      },
      {
        "name": "Stage",
        "state": 0,
        "state_verbal": "Off"
      },
      {
        "name": "Covers",
        "state": 0,
        "state_verbal": "Off"
      },
      {
        "name": "Focuser",
        "state": 0,
        "state_verbal": "Off"
      }
    ],
    "reasons": [                                # list of reasons for why the 'power' subsystem is not operational
      "socket[Mount] is OFF",
      "socket[Camera] is OFF",
      "socket[Stage] is OFF",
      "socket[Covers] is OFF",
      "socket[Focuser] is OFF"
    ],
    "is_operational": false,                    # reflects the 'power' subsystem's operational state
    "timestamp": "2023-10-03T10:40:05.734521"   # timestamp
  },
  "camera": {                                   # status of the 'camera' subsystem
    "ascom": {                                  # information from the ASCOM driver
      "name": "PlaneWave VirtualCamera",
      "description": "PlaneWave Virtual Sky Camera",
      "version": "7.0"
    },
    "reasons": [                                # list of reasons for why the 'camera' subsystem is not operational
      "not-powered",
      "not-connected"
    ],
    "is_powered": false,                        # is the 'camera' powered?
    "is_operational": false,                    # the 'camera' is not operational (reasons are listed above)
    "is_connected": false,                      # is the 'camera' connected
    "activities": 0,                            # numeric list of in-progress 'camera' activities (e.g. 3 or 0)
    "activities_verbal": "Idle",                # verbal list of in-progress 'camera' activities (e.g. StartingUp,CoolingDown or Idle)
    "timestamp": "2023-10-03T10:40:05.734521"   # timestamp
  },
  "stage": {
    "reasons": [
      "not-powered",
      "not-connected"
    ],
    "is_operational": false,
    "is_connected": false,
    "is_powered": false,
    "timestamp": "2023-10-03T10:40:05.734521"
  },
  "covers": {
    "reasons": [
      "not-powered",
      "not-connected"
    ],
    "ascom": {
      "name": "Short driver name - please customise",
      "description": "PlaneWave mirror cover",
      "version": "1.0"
    },
    "state": 4,
    "is_powered": false,
    "is_connected": false,
    "is_operational": false,
    "timestamp": "2023-10-03T10:40:05.746213"
  },
  "mount": {
    "ascom": {
      "name": "PlaneWave Interface 4 (PWI4)",
      "description": "PlaneWave Interface 4 (PWI4)",
      "version": "1.0"
    },
    "reasons": [
      "not-powered",
      "not-connected"
    ],
    "is_powered": false,
    "is_operational": false,
    "is_connected": false,
    "timestamp": "2023-10-03T10:40:05.779813"
  },
  "focuser": {
    "ascom": {
      "name": "PWI4 Focuser",
      "description": "ASCOM Focuser Driver for PWI4.",
      "version": "1.0"
    },
    "reasons": [
      "not-powered",
      "not-connected"
    ],
    "is_powered": false,
    "is_operational": false,
    "is_connected": false,
    "activities": 0,
    "activities_verbal": "Idle",
    "timestamp": "2023-10-03T10:40:05.796090"
  },
  "is_operational": false,
  "is_guiding": false,
  "is_autofocusing": false,
  "is_connected": false,
  "is_busy": false,
  "reasons": {
    "power": [
      "socket[Mount] is OFF",
      "socket[Camera] is OFF",
      "socket[Stage] is OFF",
      "socket[Covers] is OFF",
      "socket[Focuser] is OFF"
    ],
    "camera": [
      "not-powered",
      "not-connected"
    ],
    "mount": [
      "not-powered",
      "not-connected"
    ],
    "stage": [
      "not-powered",
      "not-connected"
    ],
    "covers": [
      "not-powered",
      "not-connected"
    ],
    "focuser": [
      "not-powered",
      "not-connected"
    ]
  },
  "timestamp": "2023-10-03T10:40:05.830159"
}
```

## Status after startup
The unit's subsystems went through their own `startup` procedures.  Here are some notes:
* Most of the subsystems are operational (`is_operational` is **`true`**).  The `reasons` field is an empty list for the operational subsystems.
* The `stage` subsystem is not operational.  When this status was produced, the actual _Standa_ translation stage was not connected to the computer.
* The unit's `is_operational` field is **`false`** and the `reasons` field says the 'stage' is not connected.

```javascript
{
  "power": {
    "sockets": [
      {
        "name": "Mount",
        "state": 1,
        "state_verbal": "On"
      },
      {
        "name": "Camera",
        "state": 1,
        "state_verbal": "On"
      },
      {
        "name": "Stage",
        "state": 1,
        "state_verbal": "On"
      },
      {
        "name": "Covers",
        "state": 1,
        "state_verbal": "On"
      },
      {
        "name": "Focuser",
        "state": 1,
        "state_verbal": "On"
      }
    ],
    "reasons": [],
    "timestamp": "2023-10-03T10:48:19.069937"
  },
  "camera": {
    "ascom": {
      "name": "PlaneWave VirtualCamera",
      "description": "PlaneWave Virtual Sky Camera",
      "version": "7.0"
    },
    "reasons": [],
    "is_powered": true,
    "is_operational": true,
    "is_connected": true,
    "temperature": -25,
    "cooler_power": 50,
    "state_verbal": "CameraState.Idle",
    "activities": 16,
    "activities_verbal": "StartingUp",
    "timestamp": "2023-10-03T10:48:19.070936"
  },
  "stage": {
    "reasons": [
      "not-connected"
    ],
    "is_operational": false,
    "is_connected": false,
    "is_powered": true,
    "timestamp": "2023-10-03T10:48:19.070936"
  },
  "covers": {
    "reasons": [],
    "ascom": {
      "name": "Short driver name - please customise",
      "description": "PlaneWave mirror cover",
      "version": "1.0"
    },
    "state": 3,
    "is_powered": true,
    "is_connected": true,
    "is_operational": true,
    "state_verbal": "Open",
    "activities": 0,
    "activities_verbal": "Idle",
    "timestamp": "2023-10-03T10:48:19.308525"
  },
  "mount": {
    "ascom": {
      "name": "PlaneWave Interface 4 (PWI4)",
      "description": "PlaneWave Interface 4 (PWI4)",
      "version": "1.0"
    },
    "reasons": [],
    "is_powered": true,
    "is_connected": true,
    "is_operational": true,
    "is_tracking": false,
    "is_slewing": false,
    "ra_j2000_hours": 11.5507100197463,
    "dec_j2000_degs": 69.8159369670515,
    "lmst_hours": 10.9099598415921,
    "ha_hours": -0.6407501781541995,
    "activities": 0,
    "activities_verbal": "Idle",
    "timestamp": "2023-10-03T10:48:19.341864"
  },
  "focuser": {
    "ascom": {
      "name": "PWI4 Focuser",
      "description": "ASCOM Focuser Driver for PWI4.",
      "version": "1.0"
    },
    "reasons": [],
    "is_powered": true,
    "is_connected": true,
    "is_operational": true,
    "is_moving": false,
    "position": 18004.0648288082,
    "activities": 0,
    "activities_verbal": "Idle",
    "timestamp": "2023-10-03T10:48:19.371001"
  },
  "is_operational": false,
  "is_guiding": false,
  "is_autofocusing": false,
  "is_connected": false,
  "is_busy": false,
  "reasons": {
    "stage": [
      "not-connected"
    ]
  },
  "timestamp": "2023-10-03T10:48:19.401812"
}
```