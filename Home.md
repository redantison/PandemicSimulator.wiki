# Welcome to the PandemicSimulator wiki!

I wrote this simulator to model the SARS-2-CoV / CoVID-19 epidemic. It lets Python programmers experiment with the parameters that control the growth and extinguishment of disease outbreaks. For individual outbreaks, the parameters include

* size of population
* whether to model the development of "herd immunity"
* mean spread rate in a naive population, which epidemiologists call R0
* statistical dispersion of the mean spread rate, as a log-normal distribution
* death rate
* infectious cycle time (typically one week)
* whether and when an extinguishing event occurs, such as development of a vaccine or imposition of isolation/quarantine
* the spread rate after the extinguishing event occurs. 

The program includes a number of "experiments" you can run, with variations on these parameters. You can also set up your own experiments. Because the spread rate is modeled as a log-normal distribution (to represent the super-spreader phenomenon), the simulation outcome is stochastic. You can run a number of trials, e.g. 20, to get an idea of the range of outcomes that may be possible with different parameter settings. You'll find that the dispersion parameter can make the outcomes highly variable.

A pandemic is a set of geographically dispersed outbreak centers that communicate, so travelers spread the disease between 
centers. The program allows two kinds of geographic layout: centers that are randomly distributed in a circle around the root outbreak, and centers laid out on a straight line with distances between adjacent centers increasing by powers of 2. The probability of travel between any two centers declines exponentially with the distance between them.

The pandemic model will help you understand the importance of stringent, early control of infected cases, and the benefit of imposing a global travel quarantine. 