## Observation Unique ID
Whenever a target is acquired by a specific unit (<i>unit.acquisition</i>), the unit creates a new unique acquisition-id and a directory for the guiding images taken on behalf of this acquisition-id.
The unique idea holds is comprised of the following:
* RA in HH:MM:SS.XX The RA coordinate is that requested by the end user
* DEC in DD:MM:SS.XX The DEC Coordinate is that requested by the end user
* Date in YYYYMMDD UT date
* Target Number XX a running numerical value, equals 1 at the beginning of the night, and incrementing.

The overall time stamp looks as follows: <i>HH:MM:SS.XX_DD:MM:SS.XX_YYYYMMDD_XX</i>

the library holds the following information:
* The acquisition images taken when the stage is in imaging mode and later in spectroscopy mode. There can be more than one acquisition image, as we keep taking images until the target is less than 0.5arcsec from the fiber reference pixel.
* The guide images taken from the moment the guiding command as been issues.
* A json file with a list of corrections from the time the guiding command was issued. 

Once a command for release target is issued, the files in the directory compressed into a single zip file (tar ball ?), ready to being copies by the end-user (MAST0) ? 
