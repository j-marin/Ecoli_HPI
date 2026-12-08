We present here the code used to estimate the divergence times using the LSD and TDR methods.

1) Parametrization of the TDR curve (parametrization.R)
- We estimated the molecular rate of evolution (slope of the relationship between root-to-tip distances and sampling dates) and the age of calibration (mrca) for the STs with a molecular clock and the whole data-set.
- We fitted a vertically translated exponential curve to the relationship between calibration age and rate and obtained the estimates for μ and λ.

2) Estimation of divergence times with LSD (LSD_dating.R)

3) Estimation of divergence times with TDR (TDR_dating.R)
- We estimated the molecular rates according to the TDR method as follows (Ho et al. 2005) using the parameters estimated in step 1).

4) Figures (plotTree.R and BranchRate_nodeAge_plots.R)
- Code to plot the time-tree (TDR) and rate estimation through time of both dating methods.
