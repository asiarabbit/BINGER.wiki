# BINGER WIKI
## TAMWDCArray
**static int compare(TATrack newTrack, TATrack *oldTrack, int dcType, bool show);**
> compare two tracks for similarity and incompatibility. This is one part of the core algorithm of multi-track recognition.
> There is a varible called **stripTolerance**, which is to distinguish tracks *after* cell vicinity check fails. This is what matters. The stripTolerance itself alone could not judege a track is part of another, unless *after* the **vicinity check fails**.