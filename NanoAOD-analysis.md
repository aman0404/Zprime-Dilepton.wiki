## Step 1: Analysis of NanoAOD events

The `dimuon_processor.py` and `dielectron_processor.py` are the main scripts in which the analysis workflow is defined. In these scripts, we list out the object level selections, corrections and output variables that need to be stored. We read nanoaod events and convert them to pandas dataframes. For example, `hlt = ak.to_pandas(df.HLT[self.parameters["mu_hlt"]])` selects the rows (which are per-event) which pass the muon triggers. 

### Object-level selections

The muon selections are defined as:
```
muons["selection"] = (
                (muons.pt > self.parameters["muon_pt_cut"])
                & (abs(muons.eta_raw) < self.parameters["muon_eta_cut"])
                & (muons.tkRelIso < self.parameters["muon_iso_cut"])
                & (muons[self.parameters["muon_id"]] > 0)
                & (abs(muons.dxy) < self.parameters["muon_dxy"])
                & (abs(muons.dz) < self.parameters["muon_dz"])
                & (
                    (muons.ptErr.values / muons.pt.values)
                    < self.parameters["muon_ptErr/pt"]
                )
```

where the cut values are defined in `config/parameters.py`. More details about the configuration files are listed [here](https://github.com/aman0404/Zprime-Dilepton/wiki/Configuration-files)

Similarly, jet selections are defined as:
```
jets.loc[
            ((jets.pt > 20.0) & (abs(jets.eta) < 2.4) & (jets.jetId >= 2) & (jets.clean) & (jets.HEMVeto >= parameters["2018HEM_veto"][self.years])

            ),
            "selection",
        ] = 1
```

followed by b-tagging selections:
```
        jets["bselection"] = 0
        jets.loc[
            (
                (jets.pt > 20.0)
                & (abs(jets.eta) < 2.4)
                & (jets.btagDeepFlavB > parameters["UL_btag_medium"][self.years])
                & (jets.jetId >= 2)
                & (jets.clean)
                & (jets.HEMVeto >= parameters["2018HEM_veto"][self.years])
            ),
            "bselection",
        ] = 1
```

### Scale factor corrections and systematic uncertainties

Several POG-recommended and analysis specific scale factors are applied. All these corrections are defined in `processNano/corrections` folder. The weights are then later added to the nominal weight (cross section and luminosity normalization) using `add_weight` function defined in `processNano/weights.py`. The beauty of this function is that one can handle if the weight applied should just be the nominal one or should be with up/down systematic uncertainty. The up/down systematic uncertainty column will then be added automatically separately in the output dataframe. For instance, to apply the POG-recommended muon ID scale-factors:
```
weights.add_weight("muID", muID, how="all")
```

This would apply the scale factor and would create a `wgt_muID_up` and `wgt_muID_down` columns as well, which will eventually be used to get the systematic uncertainty from muon ID.

Similarly, all other necessary corrections and weights are applied in the analysis.

### Writing the output variables

The necessary output variables such as muon/electron kinematics [for e.g. leading muon pT (`mu1_pt`), sub-leading muon pT (`mu2_pt`)], jet kinematics, b jet kinematics, dimuon kinematics and other event information, are written as columns to the output dataframe. 

The dataframe is defined as:
```
output = pd.DataFrame(
            {"run": df.run, "event": df.event, "luminosityBlock": df.luminosityBlock}
        )
```

The information/columns are added with standard pandas functionality. For instance, to add dataset name and year in the output,
```
            output["dataset"] = dataset
            output["year"] = int(self.year)
```

To add lepton and jet kinematics, `fill_muons`, `fill_electrons`, `fill_jets` and `fill_bjets` functions are used which are defined in `processNano/muons.py`, `processNano/electrons.py`, and `jets.py`, respectively. The output dataframe is then updated as:
```
fill_muons(self, output, mu1, mu2, is_mc, self.year, weights)
fill_jets(output, variables, Jets, is_mc=is_mc)
fill_bjets(output, variables, bJets, muons, is_mc=is_mc)
```

A snapshot of output dataframe is provided below as an example.

![](https://github.com/aman0404/Zprime-Dilepton/blob/main/output_dataframe.png)



