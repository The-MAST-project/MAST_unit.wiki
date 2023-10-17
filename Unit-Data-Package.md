# Storage management
The storage on the **`unit-pc`** will be organized into **`session-areas`**.

Each **`session-area`** will contain intermediate files for either:
* a **`guiding-session`** (initiated by `unit.start_guiding`) or
* an **`acquisition-session`** (initiated by `unit.start_acquisition`)

identified by their unique **session-id**.

## Session IDs
Session IDs are strings with the following fields:

| `origin`\_`ra`\_`dec`\_`time`\_`id`

Where:
|Field|start_acquisition(ra, dec, seconds=300, id)|start_guiding()|
|-|:-|:-|
|origin|**acquisition**|**guiding**|
|ra|HH:MM:SS.FF (from _ra_ argument)|HH:MM:SS.FF (from telescope)|
|dec|[+-]DD:MM:SS.FF (from _dec_ argument)|[+-]DD:MM:SS.FF (from telescope)|
|time|YYYYMMDD (from system)|
|id|NNN (from _id_ argument)|NNN (sequential, locally generated)|

Examples:
* `acquisition_13:21:10.45_-02:15:56.37_20231012_015`
* `guiding_02:36:55.63_12:28:45.68_20240112_001`
## Storage hierarchy
The top folder for **MAST** storage sessions (a.k.a **`TOP`**) is **`C:\MAST\YYYY\MM\DD`** on each and every **_unit-pc_**.
```
 C:\MAST\YYYY\MM\DD
   |- acquisitions                      # intermediate storage for the day's acquisitions
   |  |- acquisition-session-id1
   |  |  |- solving-0.5arcsec           # coarse acquisition (to 0.5 arcsec)
   |  |  |  |- image#1
   |  |  |  |- ...
   |  |  |  \- image#N
   |  |  |
   |  |  |- solving-0.3arcsec           # fine acquisition (to 0.3 arcsec)
   |  |  |  |- image#1
   |  |  |  |- ...
   |  |  |  \- image#M
   |  |  |
   |  |  \- guiding
   |  |     |- corrections              # corrections (new_ra, new_dec, timestamp)
   |  |     |- image#1                  # images acquired for plate solving
   |  |     |- ...
   |  |     \- image#M
   |  |   
   |  |- ...
   |  |   
   |  \- acquisition-session-idN
   |
   |- guidings                          # intermediate storage for the day's guiding sessions (not for acquisition)
   |  |- guiding-session-id1            # for unit.start_guiding()
   |  |     |- sequence                 # contains last-generated ID
   |  |     |- corrections              # corrections (new_ra, new_dec, timestamp)
   |  |     |- image#1
   |  |     |- ...
   |  |     \- image#M
   |  |     
   |  |- ...
   |  |    
   |  \- guiding-session-idN
   |
   |- products                          # produced at end of sessions
   |  |- acquisition-session-id1.zip    # produced by unit.stop_acquisition
   |  |- ...
   |  |- acquisition-session-idN.zip
   |  |- guiding-session-id1.zip        # produced by stop_guiding
   |  |- ...
   |  \- guiding-session-idM.zip
   |
   \- log.txt                           # running daily log
```

**_NOTES_**:
* The products will be gathered and used by the controlling software on the **_control-pc_** (a.k.a. **_mast0_**).
