Welcome to the HVSR wiki!

The horizontal to vertical spectral ratio (HVSR) of ambient noise provides information on the fundamental natural frequency of the local sediments when there is a large acoustic impedance contrast between sediments and underlying rocks. 

The HVSR curve, computed for a seismic station, in effect represents station’s site response and may contain peaks at resonant frequencies associated with local sediments. For stations at high-latitudes (like TA stations in Alaska) these HVSR peaks may be affected by seasonal temperature variations due to impedance contrasts between frozen and thawed ground (Lee et al., 2004). 

Estimate of natural frequency of the deposits obtained by HVSR technique also has engineering applications. McNamara et al. (2014) computed HVSR peak frequencies for 218 seismic stations in the eastern US and demonstrated that HVSR can be used as a proxy to estimate Vs30* in eastern US. 

The HVSR package provides a set of tools to compute and plot HVSR curves using combination of "IRIS's MUSTANG":http://service.iris.edu/mustang/
 noise-psd web service (returns Power Spectral Density estimates for seismic channels) and MUSTANG’s noise-pdf web service (returns Probability Density Functions for seismic channels). The package also adopts SESAME** 2004 guidelines for automated identification of potential HVSR’s peaks corresponding to the fundamental natural frequency (f0) of the deposits.




***


* * Vs30 is the time-weighted average shear-wave velocity between 0 and 30-meters depth and is in wide-spread use for characterizing site response for earthquake resistant design of buildings and large structures.

* ** European Site EffectS assessment using AMbient Excitations

