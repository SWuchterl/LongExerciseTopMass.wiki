We will first get familiar with the format of the input files and one way to read and apply a selection to the events that it contains, in order to get the b-jet energy spectrum for top-pair events decaying in the eμ channel.

#  Analyzing the inputs 

Let's inspect an input file from Python.
First, have a look at the list of input files:
`ls /eos/user/c/cmsdas/2023/long-ex-top/`

As you can see, for simulations, we have not only top-pair processes but also Drell-Yan, diboson...

Now, open one of the data file:
```
python
from ROOT import *
inF=TFile.Open("/eos/user/c/cmsdas/2023/long-ex-top//MuonEG_2016Hv2.root")
inF.ls()
```
and get the following output:
```
TFile**		/eos/user/c/cmsdas/2023/long-ex-top//MuonEG_2016Hv2.root
 TFile*		/eos/user/c/cmsdas/2023/long-ex-top//MuonEG_2016Hv2.root
  KEY: TTree	data;1	data
```

The file contains only one tree, named data. The contents of this tree can be listed as follows:

t=inF.Get("data")
t.Print()

The output is long and skipped for brevity. The meaning of the variables is listed in the table below: 