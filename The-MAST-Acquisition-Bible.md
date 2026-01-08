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
>> * 
