# BINGER WIKI
## TAMWDCArray
**static void cleanUp(vector<TATrack *> &tr, const int n);**
> Clean up the unmatched and redundant tracks.
> Note that Uprojs and Vprojs with the same nFiredAnodeLayer would not experience an incompatibility check. Because they are not assigned with drift time starts, so chi would not be representative of their track quality.
> Therefore there may be more than one Uprojs or Vprojs that match one Xproj. CleanUp function would then implement an incompatibility check using chi information. So in this sense, CleanUp is not only a trivial procedure for just saving disk space purposes. They are necessary in reconstruct 3D tracks.
