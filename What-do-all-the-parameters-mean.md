## Mode and Front/Rear
This is just the name of the mode and front or rear. It is important that these stay in order since it affects how the .pdts file is assembled.
## Comfort
Use this parameter to set the stiffness of the shock at the comfort rate. The scale is 0-100 and corresponds to a percentage of the stiffness of the shock from min to max. *This is not the same as the % used in DSC Tuning software*
## ZeroG
Use this parameter to set the stiffness of the shock at the center of the G Table. The scale is 0-100 and corresponds to a percentage of the stiffness of the shock from min to max. *This is not the same as the % used in DSC Tuning software*
## MaxG
Use this parameter to set the maximum stiffness of the shock at the edge of the G Table. The scale is 0-100 and corresponds to a percentage of the stiffness of the shock from min to max. *This is not the same as the % used in DSC Tuning software, and the shock calibration table produced by this program will exceed this value, this is not an error - it accounts for the velocity table as well*
## Comfort Sensitivity
Same as DSC Tuning software parameter
## Comfort G Rate Max
Same as DSC Tuning software parameter
## G Limit Threshold
Same as DSC Tuning software parameter. This is for the speed table.
## Speed Factor
Use this parameter to set the additonal damping at 150mph on the speed table. The program will auto fill from 0% at 60 mph to this value at 150 mph. *This is not the same as the % used in DSC Tuning software*
## Fast Compression | Med Compression |	Slow Compression |	Slow Rebound |	Med Rebound |	Fast Rebound
These are the +/- deltas for the velocity table. The scale is 0-100 and corresponds to a percentage of the stiffness of the shock from min to max. *This is not the same as the % used in DSC Tuning software*
## Curb Factor
This is a factor to change how aggressively damping is reduced on the inside wheel during turns. This factor determines the "shape" of the G table. The results are reasonable for 0-100, but higher numbers could be used.
## Brake Decay
Same as DSC Tuning software parameter
## Brake Threshold
Same as DSC Tuning software parameter
## Brake Min Speed
Same as DSC Tuning software parameter