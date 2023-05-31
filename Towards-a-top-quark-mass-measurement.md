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

| Variable  | Comments |
| ------------- | ------------- |
| `Run`  | Run number  |
| `Evt`  | Event number  |
| `LumiBlock`  | Lumi section  |
| `nPV`  | Nmber if reconstructed vertices  |
| `nPUtrue`  | Number of pileup vertices generated|
| `PUWeights`  | Pileup weights: nominal/down/up |
| `LepSelEffWeights`  | Lepton selection scale factors: nominal/down/up   |
| `TrigWord`  |  Each bit is a trigger fired   |
| `nLepton`  | Number of isolated leptons  |
| `Lepton_pt`  | Isolated lepton pT  |
| ...  | ...  |
| `MET_pt`  | Missing transverse energu pT  |
| ...  | ...  |
| `nJet`  | Number of jets  |
| `Jet_uncs`  | Jet energy resolution and scale uncertainties   |
| `Jet_pt`  | Jet pT  |
| ...  | ...  |
| `Jet_genpt`  | Jet p_T at gen level  |
| `Jet_CombIVF`  |  CSV discriminator   |
| `Jet_flavour`  |  Jet flavor at gen level   |

A useful tool to have a quick glance at the contents of an ntuple is TTree::Scan, for example: 
```
t.Scan("nPV:nJet")
```
to get:
```
************************************
*    Row   *       nPV *      nJet *
************************************
*        0 *        14 *         2 *
*        1 *        17 *         4 *
*        2 *        31 *         3 *
*        3 *        20 *         2 *
*        4 *        30 *         2 *
*        5 *        30 *         2 *
*        6 *        21 *         6 *
*        7 *        17 *         3 *
*        8 *        29 *         2 *
*        9 *        22 *         2 *
*       10 *        25 *         3 *
...
Type <CR> to continue or q to quit ==>
```

_Question: What are the proper categories to analyze top-pair events ? Which conditions (cuts) would you apply to study dileptonic eμ candidate events alone ? Which other process should be the main background ?_

Let's start by plotting the transverse momentum of jets and b-tagged jets. 
```
t.Draw("Jet_pt")
t.Draw("Jet_pt", "Jet_CombIVF>0.5426", "e1same")
```

Let's now turn to MC: it's interesting to take a look at the same quantities as above, as expected from simulation. For that purpose open a file with simulated top-pair events. 
```
mcinF=TFile.Open("/eos/user/c/cmsdas/2023/long-ex-top/TTJets.root")
mct=mcinF.Get("data")
mct.Draw("Jet_genpt")
mct.Draw("Jet_genpt", "abs(Jet_flavour)==5", "e1same")
```

_Question: In the `familiarization` folder, write a macro which automatically performs the previous distributions._

** Checkpoint: Your macro may look like familiarization/controlPlots.py. **