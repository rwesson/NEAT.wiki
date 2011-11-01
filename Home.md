NEAT roadmap:

Tasks:

1. Read in all atomic data before first iteration, then read from arrays instead of files during calculations. (PS)
2. Parallelise (PS)
3. CUDA version (PS)
4. develop ICFs: include an HII region ICF scheme, incorporate latest work on ICFs (Goncalves et al in preparation)
5. Provide a way of conveniently reading in line lists
6. Work out good ways of providing the output - binning routines
7. Remove all hard-coding of atomic data (after 1 is implemented) (RW)
8. Extensive testing on as many line lists as possible (RW, PS, DS)
9. Write documentation (RW, PS, DS)
10. Write paper (RW, DS, PS)

Future wishlist

1. Use more helium lines to determine the helium abundance
2. Simplify the output - either all to terminal or all to file and not a mixture of the two
3. latex tables of line IDs, fluxes, abundances
4. perhaps a separate program to set the wavelengths.  Easy enough for shallow line lists but potentially a headache for deep ones
5. some sort of automatic treatment of uncertainties for runs>1, instead of or as well as giving the user all the raw results.
6. input switches so user can set their own c(Hb), Te and ne.
7. calculate density from high-order Balmer lines
8. correct CEL diagnostics for recombination contribution.  Start by assuming average PN abundances, later on consider doing it iteratively.
9. simplify diagnostic_equib and abundance_equib into one file as all the subroutines are common to both.