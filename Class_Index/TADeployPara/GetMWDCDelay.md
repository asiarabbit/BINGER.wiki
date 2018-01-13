# BINGER WIKI
## TADeployPara
**double GetMWDCDelay(unsigned uid) const;**
> MWDCs do not provide overall time offset for anodes anymore. In BINGER project, every anode takes care of their own time offset in TAAnodePara::fDelay, which is initialized by values extracted from TADeployPara::GetMWDCDelay(). Any other amendments to delay would only take effect by appendage, instead of replacement.

> Delay hereby is referenced by T0, whose presence is assumed in every experiment, including pion experiments and secondary beam experiments. It is usually a plastic scintillator detector placed before the target . The delay of T0 is set by definition to be __zero__. 

> By this configuration, delay management would be clear and simple.
