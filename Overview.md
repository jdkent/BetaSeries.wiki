Inputs: 
func 
T1_head 
T1_brain 
evs 
nuisance regressors (either time series or rois) 
seed regions (or seed ts)
smooth (how much or none)

Structure of Code:

###ICA PREP
 make transforms:
*  T1toMNI
*  func2T1
*  (combine transforms)
*  (reverse transforms)

 prep func data:
*  motion correction
*  skull strip (based off of T1?)
*  spatial smoothing (susan)

 QC:
* graphs of motion
*  3dtoutcout?
*  fsl_motion_out

###ICA RUN-
* run ICA_AROMA

###POST ICA_AROMA-
* temporal smoothing
*  bandpass filter?
*  nuisance regessors (standard space) (option for subject space)

###Fit Betas to data (afni LSS)-
* afni LSS

###Extract seed betas-
 for each ev:
  for each seed:
   3dmaskave (seed regions)
   fslmeants (seed regions)

###Calculate Beta correlation map-
* pearson's correlation
*  (spearman's correlation?)
*  QC: check normality of residuals
*  fisher's r-z transform

