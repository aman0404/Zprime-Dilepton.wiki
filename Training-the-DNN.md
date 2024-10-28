In the final state consisting 1 and >= 2 b-tagged jets, the ttbar background has a dominant contribution.  A deep neural network based discriminator is trained in dimuon and dielectron channel separately to select the signal-like events and reject ttbar events. Different kinematic variables for the ttbar background and the signal process are studied, which are later chosen as input variables in the network. The list of kinematic variables is as follows:

* lepton1->[pT, eta, phi], lepton2->[pT, eta, phi], bjet1->[pt, eta, phi]
* number of b jets
* MET
* minimum 3D angle between b jet and lepton
* minimum mass of lepton and b jet

As the background contribution is consistent when two lepton are in barrel (barrel-barrel) or at least one lepton is in endcap (barrel-endcap) regions, the network is trained on events inclusive in pseudorapidity regions and with at least one b jet, to have enough events for training and testing. 

***

###  Training the network

The network is trained using `pytorch` libraries. An option is given while training the network to run on `GPU`, if available.

`device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')`

The complete training code can be found [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/ML_study/simple_train.py).

For the training the network, the ttbar and single top processes are considered as background and the signal samples with mass ranging from 200 GeV to Infinity are considered as signal. The network is trained to classify for the signal and background events using the binary cross entropy classifier function. For training the network, 80% of the total sample has been selected whereas, remaining 20% has been chosen for the validation. The network has been set to have four hidden layers with 128, 64, 32 and 16 nodes in each layer. The network has been trained to 20 epochs, where it reaches the minimum validation loss. To avoid overtraining and overfitting, we have kept the network rather simple with only four layers. The learning rate is varied at each epoch using exponential decay scheduler and is gradually decreasing. This helps the model converge more effectively and finds a good balance between fast initial convergence and fine-tuning as training progresses. 

***

### Testing the network

The network is validated with 20% of the sample while training to keep track of the validation loss. Besides this, the network performance i.e. AUC and ROC curve,  is tested with other signal scenarios and it was found consistent across different signal models. The code to test the trained network with different signal scenario can be found [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/ML_study/ROC_eval.py).

***

### Evaluating the network

Before using the network in the main framework, the DNN score is plotted for different SM processes, signal model and data. Before unblinding, the DNN score is plotted for region below DNN cut of 0.6. The code to plot DNN output can be found [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/ML_study/dnn_output.py). 

***

### Applying DNN selection on control regions and signal regions

Before using the DNN based selection for different control regions and signal regions, the network definition is saved [here](https://github.com/aman0404/Zprime-Dilepton/blob/main/doAnalysis/dnn_eval_vtest.py). Please keep in mind that the network is trained separately for each data-taking year and dielectron/dimuon channels. Therefore, while applying the DNN selection, make sure to use the appropriate trained model. 

The DNN cut is optimized based on best signal significance and is spanned from 0.5 to 0.9 to find the final selection. Based on the best signal selection, the selection of DNN score > 0.6 is considered as signal selection and the rest is considered for the ttbar control region.

The trained model is imported in the `doAnalysis/categorizer.py` script as follows:

`from doAnalysis.dnn_eval_vtest import model_eval`

and the signal selection is applied for 1b and 2b channels as follows:

`scores = model_eval(df)`

`df.loc[((df["nbjets"] == 1) & (df["scores"] > 0.6) & (df.bjet1_mb1_dR == True) & (df.bjet1_mb2_dR == True)), "channel"] = "1b"`

`df.loc[((df["nbjets"] >= 2) & (df["scores"] > 0.6) & (df.bjet1_mb1_dR == True) & (df.bjet1_mb2_dR == True) & (df.bjet2_mb1_dR == True) & (df.bjet2_mb2_dR == True)), "channel"] = "2b"`

For the control region selection, the cut `df["scores"] > 0.6` can be inverted to `df["scores"] < 0.6`. This would create histograms for 1b and 2b regions with this DNN based selection. More details on creating the histograms can be found [here](https://github.com/aman0404/Zprime-Dilepton/wiki/Running-the-framework).



 

