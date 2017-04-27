Inputs:   
func  
T1_head  
T1_brain  
evs (3 column txt files)  
nuisance regressors (either time series or rois)  
seed regions  
NOTE: every seed region (presumably a midbrain region) gets its own list of nuisance regressors (to regress out the influence of nearby midbrain rois).

Structure of Code:

###ICA PREP
 make transforms (pulled from resting state scripts):
*  T1toMNI 
*  func2T1
*  (combine transforms)
*  (reverse transforms)

 prep func data:
*  motion correction (3dvolreg)
*  skull strip (based off of T1)
*  spatial smoothing (susan 2.5mm fwhm)

 QC (todo):
* graphs of motion
*  3dtoutcout?
*  fsl_motion_out

###ICA RUN-
* run ICA_AROMA on smoothed data
* remove noise components from unsmoothed data.

###POST ICA_AROMA-
* temporal smoothing (on unsmoothed data) (highpass_sigma=25.0, equivalent to 100 sec in our data)

*  nuisance regessors (rois in standard space)
*  extract seed timeseries (either eigenvariate or mean)

###Fit Betas to data (LSS)-
* pybetaseries used 
* applied to both the seed region and the entire brain.
* outputs a 4-D volume for each task condition, the length of the 4-D volume is the number of trials for that task condition 




###Calculate Beta correlation map-
* pearson's correlation
* fisher's r-z transform
* Transform to standard space

