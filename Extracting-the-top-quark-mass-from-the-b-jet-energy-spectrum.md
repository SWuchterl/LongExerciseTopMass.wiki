At this point, you are familiar with everything needed to extract the top-quark mass from the b-jet energy spectrum. A small group will setup a code to calibrate the b-jet energy peak measured to the expected b-jet energy peak (from which the top-quark mass can be easily extracted) and evaluate the performance of the method, while two other groups will work on systematic uncertainties. 

# Calibration and fit performance

In principle, the top-quark mass could be directly extracted from the b-jet energy peak through

$m_t= E_{b,peak}+\sqrt{m_W^2 - m_b^2 + E^2_{b,peak}}$

(the Particle Data Group giving $m_W = (80.385 \pm 0.015)$ GeV and $m_b = (4.18 \pm 0.03)$ GeV.)

Compute using your fitted peak.

However, after extracting top quark mass from MC, you can see that the mass is not exactly the same as the MC generated mass.

_Question: what can bias this relation?_

_Question: Given the top mass of the nominal sample, 172.5 [GeV](https://twiki.cern.ch/twiki/bin/view/CMS/GeV), what is the predicted value of_ $E_{b,peak}$ ?

## Calibration

Different sources of bias will affect the position of the energy peak. Therefore, you need to compute the b-jet energy peak from simulations for several top-quark masses in order to precisely know the relation between the b-jet energy peak measured for the set of selection criteria previously defined to the expected b-jet energy peak. At 8 TeV, this lead to the following figure:
![image](https://github.com/SWuchterl/LongExerciseTopMass/assets/28142775/7f9859d1-0489-4a42-9c4a-47669a23ebe3)

The nominal samples that have been used to check the data to simulation agreement have been generated for a top-quark mass of 172.5 GeV. Samples for the top-pair process are also available for top-quark masses of 169.5 GeV and 175.5 GeV. The other samples may be considered as invariable whatever the value of the top-quark mass. 

For each mass point, you may consider the possibility of completing the
```
fitPeak.py
```
script to:

1. generate pseudo-experiments from the 'bjetenls' distribution with Poissonian fluctuations
2. fit each pseudo-experiments to get a distribution of peak positions
3. take the mean of all the peak positions to complete the calibration curve 

_Question: What is the main point of using pseudo-experiments ?_

A class named `TRandom3()` is implemented in Root so that if you want to compute a `Poissonian` fluctuation for a given value `x`, you can simply do:
```
random3 = TRandom3()
random3.SetSeed(1)
fluctuation = random3.PoissonD(y*math.exp(x))/math.exp(x)
```
Here, `y` is the bin content, and `x` is the bin center for each bin of the `bjetenls` energy distribution.

**Checkpoint: Your macro may look like fitNcalibrate/answers/fitPeak_pseudo.py.**

When you have the values for the 3 different mass points, you can use the
```
peakplotter.py
```
macro to get the relation between the b-jet energy peak measured and the calibrated energy.

Once you have a calibration curve to correct the b-jet energy peak, you may be tempted to convert the b-jet energy peak you got from data into a top-quark mass. **Do not until the end of the exercise!** The Top Mass Working Group has indeed a blinding policy... and you have many other things to do before 😉  


## Fit performance and uncertainty 

# Systematic uncertainties