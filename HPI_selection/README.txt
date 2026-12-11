We present here the code used to estimate the transition rates (HPI gain or loss), and hence HPI selection, by estimating the ancestral character states along the tree using a continuous-time Markov chain model (R package phytools (Revell 2024)). 

1) Parameter estimation (get_MCMC_parameters.r)
Estimation of the most likely rate matrix Q for each subclade and of the mean q01 (gain rate) and q10 (loss rate). 

2) Ancestral State Reconstruction analysis (run_ASR.R)
For each subclade, we sampled 1000 evolutionary histories of the character from their posterior probability distribution. We calibrated the prior distribution of each parameter (q01 and q10) as a gamma distribution with the means of q01 and q10 across subclades (step 1), and the variance set to 1x10-03. 

3) Compute HPI frequency through time
Estimation of the mean HPI frequency through time (and 95%CI) over the 1000 character histories of each subclade.


