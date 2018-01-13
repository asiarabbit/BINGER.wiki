# BINGER WIKI
## TAEventProcessor
**virtual void RefineTracks(int &n3Dtr, t3DTrkInfo *trk3DIf, const double *tof2, const double *taHitX);**
> To correct _drift time_ and refit with the update.
> Note that this correction is only for 3D tracks. The 3D track would be fitted using 4-D BFGS algorithm.
> This function currently is placed just before 3D PID, in the etf/src/TAEventProcessor/fill_post.C.
