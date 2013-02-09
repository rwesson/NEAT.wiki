Ideas for Paper II
==================

Scope
-----

Investigation of systematic uncertainties in nebular abundance determinations

Methodology
-----------

Analysis of a large number of line lists, using different combinations of
 - ICF (PTP92 or KB94)
 - reddening law (CCM, Fitzpatrick, Howarth galactic, Howarth LMC, Prevot SMC)
 - atomic data for collisional lines (ad hoc compilation, chianti 5.2, chianti 6.0, chianti 7.0)
 - atomic data for helium (Smits 96, Porter et al. 2012)

Additional effects that could be investigated
 - effect of systematic uncertainties in the uncertainty estimation itself, ie artificially vary the estimated uncertainty on line fluxes and see how it affects the derived quantities.
 - effect of bugs.  Download and compile every revision of NEAT, analyse a line list with every one of them, see how the derived abundances vary with time.  I think I could script this.  Not sure how revealing it would be but I'd quite like to try it.

What we are investigating
-------------------------

Basic idea is to compare the statistical uncertainty distributions resulting from different analyses, to see if the different choices made have a statistically significant effect on the result.

Kind of conclusions we might draw
---------------------------------

We might be able to say which factors introduce the largest systematic uncertainty into abundance determinations.  For example, maybe the choice of reddening law can result in statistically significant differences in derived abundances, while the choice of helium atomic data does not.  This would be extremely useful for nebular people to know.