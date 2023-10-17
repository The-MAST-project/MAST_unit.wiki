# Storage management
The storage on the **`unit-pc`** will be organized into **`session-areas`**.

Each **`session-area`** will contain intermediate files for either:
* a **`guiding-session`** (initiated by `unit.start_guiding`) or
* an **`acquisition-session`** (initiated by `unit.start_acquisition`)

identified by their unique **session-id**.

## Session IDs
Session IDs are strings with the following fields:
```
origin_ra_dec_time_id
```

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
   |  |  |- session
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
   |  |     |- session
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
   \- log.txt                           # daily running log
```

**_NOTES_**:
* The products will be gathered and used by the controlling software on the **_control-pc_** (a.k.a. **_mast0_**).

## Theory of operation
The acquisition and guiding sessions are initiated by the respective `start_acquisition` and `start_guiding` functions and ended by the respective `stop_acquisition` and `stop_guiding` functions.

The `stop_...` functions will pack all the relevant intermediate files into the respective product files (one zip archive per session), containing:
* For acquisition sessions: the sub-folders `solve-0.5arcsec`, `solve-0.3arcsec` and `guiding` in the session's folder.
* For guiding sessions: the whole session's folder.

At some point-in-time the products will be gathered and processed by the central controlling software running on **`mast0`**.

## The `session` file
Will contain information about the session, in JSON format:
```javascript
{
  "Type": acquisition|guiding
  "Start": timestamp,
  "End": timestamp
}
```
## The `corrections` file
The `corrections` file contains all the mount corrections applied during the guiding phase.  This information will be used by the central software that produces the **MAST** spectra.

The file contains text, split into lines.  Every line has three fields, as follows:
```
new-ra new-dec timestamp
```
where `new-ra` and `new-dec` are the coordinates after the correction.<br>
The first line will contain:
* For an acquisition session: the target coordinates as given to `unit.start_acquisition`
* For a guiding session: the telescope coordinates when `unit.start_guiding` was called.

The timestamp will have the `HH:MM:SS.FF` format.