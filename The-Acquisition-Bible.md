# Prerequisites
When installing a new FIFA, we must:
* Update the stage config file in XILab. 
> * Settings --> Load Settings from File: ([FIFA1](https://www.dropbox.com/scl/fi/9wesf6pj5tm0nn36hvdt1/8MT167-25LS-MEn1.cfg?rlkey=tc2bxqmc0smflhqqrh60m61ho&dl=0), [FIFA2](https://www.dropbox.com/scl/fi/wxgmtbaka6i3l1bgc2kja/8MT173-20DCE2.cfg?rlkey=lfekplvb2ne5i21z2bjy5p1ab&dl=0)).
> * In FIFA2, I also: Settings --> DC Motor --> check "Move With Max Speed" AND "Backlash Compensation".
> * Settings --> About Device --> change "Friendly name" to either 8MT167-25LS-MEn1 (FIFA1) or 8MT173-20DCE2 (FIFA2).
> * "Apply".
> * Test manually- home + zero, go to borders and verify it doesn't get stuck.
> * "Save to Flash" (will remember these settings).
* Update database (mast-wis-control --> mast --> units):
> * mastw --> Acquisition --> rois --> fcu_v2
>> * sky_x = 4553, sky_y = 2731, height = 3000, width = 3000
> * mastw --> Guiding --> rois --> fcu_v2
>> * sky_x = 4553, sky_y = 2731, margin_horizontal = 0, margin_vertical = 0
> * mastw --> stage --> presets
>> * sky = 200000, spec = 300000
> * **For fcu_v1: sky_x, sky_y, fiber_x, fiber_y are given by lab calibration. Stage value in sky is arbitrary- choose to minimize coma in sky pixel.**
> * **For fcu_v2: fiber_x is arbitrary. Choose X by locating optical-axis in on-sky images. Lab calibration then give fiber_y, and the corresponding stage position.**
> * **For fcu_v2: eventually will skip "spec" phase, converging once to the target pixel and immediately start guiding.**
* Focus the telescope.
> * Different FIFAs have different best-focus.
> * Use ASICap + PWI4 for manual focusing. Use 2 sec looping exposures, start with focuser steps of ~1000. Precision of ~100 units can be reached in 1-2 minutes.
> * Update the value in the database: mastXX --> focuser --> known_as_good_position. If you want, refine with autofocus.
* Match fiber and optical axis.
> * Use ASICap on-sky and locate roughly the optical axis in the image.
> * For FIFA1: open XILab, move the stage until optical center coincides approximately with sky_x.
>> * Set sky stage value in database: mastw --> stage --> presets --> sky.
>> * Units in XILab (0-400,000) are different from API (0-19,000); if S is the stage value in XILab, enter to the database SKY = 19,00 * S/400,000.
>> * Set spec stage value in database: mastw --> stage --> presets --> spec. SPEC = SKY - 4500.
>> * This procedure "brings the optical axis to the fiber".
> * For FIFA2: find the ASI294MM column "X0" where the optical center is.
>> * Since FIFA2 is fixed w.r.t the telescope, we need to "bring the fiber to the optical axis".
>> * Give Oren the value of X0. Lab calibration gives a corresponding Y0 and stage value SPEC.
>> * Set values in the database.
* Perform guiding calibration through the PHD2 GUI (required every time guide camera is moved).
# Beginning of Night
* Start PHD2.
* Confirm database values.
* Start MAST_unit in VS Code (Arie's code).
* Focus the telescope.
## Binning
To switch between bin1/bin2:
* Change PHD2 profile: disconnect equipment --> load profile at the top (bin1/bin2 and 16 bpp) --> reconnect equipment.
* In database: set "mastxx --> PHD2 --> profile" to match chosen profile.
* In database: set "mastXX --> acquisition --> binning" to either 1 or 2.
* In database: set "mastXX --> guiding --> binning" to either 1 or 2.
# Taking data
* Open XIMEA CamTool:
> * Set exposure time = 5 sec.
> * Set gain = 0.
> * Open "Intensity Profile" --> "Cross" to mark the target pixel.
* Restart Arie's code if needed.
* Open Oren's Jupyter notebook:
> * Open a fresh VS code window.
> * File --> Open Folder --> C:\Users\mast\Desktop\ximea_python_workspace --> oren_notebook.ipynb
* Follow instructions in the notebook:
> * Query target coordinates by nearby bright star.
>> * WIS: 10th mag
>> * NS: 12th mag
> * Copy coordinates to the FastAPI "start acquisition and guiding" (format is compatible). I use 3 second exposures.
> * If all works well, acquisition will converge and a star will appear on the bullseye in XIMEA CamTool.
> * Once guiding starts, close XIMEA CamTool and run the data acquisition cell in Oren's notebook.




