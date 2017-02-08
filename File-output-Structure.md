**sub** -> **reg** -> *T1toMNI_warp.nii.gz
                      *func2T1.mat
                      *func2MNI_warp.nii.gz
                      *MNI2func_warp.nii.gz

           **func** -> **PRE_ICA** -> **mc** -> mcImg output
                                      PRE_ICA_func.nii.gz
                                      **QA** -> html report of outliers and if motion is extreme (generate warning text if there are too many outliers)
                       **ICA** -> ICA_AROMA output
                       **POST_ICA** -> **Nuisance_Regressors** -> subspace rois, nuisance_ts (may include motion scrubbing?)
                                       Prepped_func.nii.gz
                       **Beta_Calculation** -> output from 3dLSS
                       **Seed_Regions** -> subspace rois (.nii.gz)
                       **Beta_Correlation** -> **ev1** -> pearson's r map (nii.gz)
                                                          z(r) map (nii.gz)
                                                          MNI_zmap (.nii.gz)
                                               **ev2** -> pearson's r map (nii.gz)
                                                          z(r) map (nii.gz)
                                                          MNI_zmap (.nii.gz)
                                               **ev..** -> pearson's r map (nii.gz)
                                                           z(r) map (nii.gz)
                                                           MNI_zmap (.nii.gz)
                       RawFunc.nii.gz
                       
           **anat**
       