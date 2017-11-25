# Interpretation of Fired Status Code for Plastic Scintillator Strip
> This is an interpretation of code for fired status of plastic scintillator strip with both-end readout. Note that for each end, there are two readout channels under _very high resolution_ (25 picoseconds) mode and _hight resolution_ (25 picoseconds) of High Performance Time Digital Converter (**HPTDC**) of __CERN__.
> List of codes and their meaning:
* (**V**: very high resolution mode of HPTDC; **H**: high resolution mode of HPTDC)
* (**U**: upper end of the plastic scintillator strip; **D**: down end of the plastic scintillator strip)

1. -2: not assigned;
1. -1: error code, not supposed to happen;
1.  0: all the four channels are not fired;
1.  1: UV end is fired, while DV end is not, regardless of U ends;
1.  2: DV end is fired, while UV end is not, regardless of U ends;
1.  3: both UV and DV are fired, regardless of U ends;
1.  4: both UV and DV are fired, regardless of U ends, and the hit point is within the strip;
1. 11: UH end is fired, while DH end is not, regardless of V ends;
1. 12: DH end is fired, while UH end is not, regardless of V ends;
1. 13: both UH and DH are fired, regardless of V ends;