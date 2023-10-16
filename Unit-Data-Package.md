# Storage management
The storage on the **`unit-pc`** will be organized into **`storage-sessions`**.  Each such area will contain either a **`guiding-session`** or an **`acquisition-session`**.

## Storage hierarchy
The top folder for **MAST** storage sessions (a.k.a **`TOP`**) is **`C:\MAST\YYYY\MM\DD`** on each and every **_unit-pc_**.

```
   C:\MAST\YYYY\MM\DD\
   |- acquisitions
   |  |- acquisition-session-id1
   |  |  |- corrections
   |  |  |- solving-0.5arcsec
   |  |  |  |- image#1
   |  |  |  |- ...
   |  |  |  |- image#N
   |  |  |- solving-0.3arcsec
   |  |  |  |- image#1
   |  |  |  |- ...
   |  |  |  |- image#M
   |  |- ...
   |  \- acquisition-session-idN
   \- guidings
      |- guiding-session-id1
      |- ...
      \- guiding-session-idN
```

The unit creates the **`TOP`** folder and two sub-folders
* **`TOP\acquisitions`** - for the daily acquisitions and their logs
* **`TOP\logs`** - for generic daily logs
## Storage session IDs
A separate storage area will be allocated on the **`unit-pc`** for each:
* Target acquisition initiated by a call to `unit.acquire_target` (see [unit.acquisition](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitacquisition))
* Guiding session initiated by calling `unit.start_guiding` (see [unit.acquisition](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitguiding))

Whenever a target is acquired by a specific unit ([unit.acquisition](https://github.com/blumzi/MAST_unit/wiki/Unit-requirements#unitacquisition)), the unit gets as parameters the following:
* RA in HH:MM:SS.FF - The RA coordinate is that requested by the end user
* DEC in DD:MM:SS.FF - The DEC Coordinate is that requested by the end user
* Date in YYYYMMDD UT date
* Target Number XX - A running numerical value, equals 1 at the beginning of the night, and incrementing.

The unit creates a string which will be used both as a unique identifier of the acquisition and, for example, in file names.  The unique string is:
```
HH:MM:SS.FF_DD:MM:SS.FF_YYYYMMDD_XX
```



* The acquisition images taken when the stage is in imaging mode and later in spectroscopy mode. There can be more than one acquisition image, as we keep taking images until the target is less than 0.5arcsec from the fiber reference pixel.
* The guide images taken from the moment the guiding command as been issues.
* A json file with a list of corrections from the time the guiding command was issued. 

Once a command for release target is issued, the files in the directory compressed into a single zip file (tar ball ?), ready to being copies by the end-user (MAST0) ? 
