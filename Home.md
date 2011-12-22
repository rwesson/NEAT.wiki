NEAT roadmap:

Immediate concerns (by end of Nov?):

1. test on as many line lists as possible (RW, PS, DS)
2. fix any bugs that become apparent
3. freeze development
4. analyse real data, we can do lots of nebulae and then choose the most illuminating results
5. analyse mocassin model output
6. obtain results on:
  * effect of methodology, eg by comparing literature results with NEAT results
  * effect of zones, by means of hacking the diagnostic bits
  * effect of reddening, by using different laws on real and also synthetic data - PS has done a lot
  * effect of different atomic data sets - PS has done a lot
  * anything else?
7. write paper (RW, PS, DS)

Medium term - after paper is written

1. write documentation (RW, PS, DS)
2. read in all atomic data before first iteration, then read from arrays instead of files during calculations. (PS)
3. Parallelise (PS)
4. CUDA version (PS)
5. develop ICFs: include an HII region ICF scheme, incorporate latest work on ICFs (Goncalves et al in preparation)
6. Provide a way of conveniently reading in line lists
7. Work out good ways of providing the output - binning routines (DS?)
8. Remove all hard-coding of atomic data (after 2 is implemented) (RW)
9. output to indicate which lines were used in the analysis and which were ignored
10. web page!  logo!

Further work, for whenever we feel like coding.

1. use more helium lines to determine the helium abundance
2. simplify the output - either all to terminal or all to file and not a mixture of the two
3. latex tables of line IDs, fluxes, abundances
4. perhaps a separate program to set the wavelengths.  Easy enough for shallow line lists but potentially a headache for deep ones
5. some sort of automatic treatment of uncertainties for runs>1, instead of or as well as giving the user all the raw results.
6. input switches so user can set their own c(Hb), Te and ne.
7. calculate density from high-order Balmer lines
8. correct CEL diagnostics for recombination contribution.  Start by assuming average PN abundances, later on consider doing it iteratively.
9. simplify diagnostic_equib and abundance_equib into one file as all the subroutines are common to both.
10. simplify dereddening routines, the pre-loop version can be disposed of and a different call to the loop version used instead