Note: **Read this only when there is 1h35m until the end of the exercise 😉**

Congratulations! you have successfully arrived to the end of your long exercise!

Well... you're almost there. Now you have to:

1. unblind your analysis smile
2. communicate to others what you did in a plenary 

If you want, you can compare your unblinded result with the standard top-quark mass measurements performed at 8 TeV. In the `finalize` folder, you will find a C macro named `showComparison`. To produce this summary plot, do:
```
root -l
.L showComparison.C
showComparison(lumi, value, stat, syst)
.q
```
replacing `value` by the top-quark mass you measured, and `stat` and `syst` respectively by the statistical and systematic uncertainties of this measurement. You will get a comparison between your measurement and the standard top-quark mass measurements performed with 8 TeV data.

The final portion of the analysis school is dedicated to compile a summary of the long exercise (including both group and individual parts) and to present it in public. Each team can produce 2-3 slides to include in the presentation. We propose that google docs is used so that everyone has access to the same draft online and can work out the progress. The measurement will be presented by the whole team in front of a panel of eminent physicists. The presentation must not exceed 15mn, and will be followed by 5mn of questions. 