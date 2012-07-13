# Possible Papers

***

## Meta-uncertainties?

How do the uncertainties on line measurements vary with different tools for measuring them? E.g. Dipso, IRAF, MIDAS.. Possibly make some kind of baseline model fit in scipy to compare them all to? What is the correct way of doing it?

### Ways to measure lines

* IRAF 
* PyRAF
* ESO/MIDAS
* DIPSO
* Other Starlink?
* IDL
* IDL/PAN?


_Pros: Easy, interesting, uses the word **meta**._

_Cons: what is correct? Quantifying the differences is not necessarily going to be enough..__

## The rate of change of uncertainty with exposure time

Find a deep line list in the literature that was made up of many shorter integrations. Make a linelist for each combination, e.g. 1, 1+2, 1+2+3, 1+2+3,.... N. Run each line list through NEAT and make a plot of uncertainty on the derived quantities versus time. See if they all behave similarly?

_Pros: Awesome plot to finish on._

_Cons: Constructing all the line lists will be soul destroying._

## IFU Observations?

Take some massive datacube of a PNe and run NEAT on each pixel. Produce maps of every derived quantity.

_Pros: Awesome._

_Cons: Difficult._

***
