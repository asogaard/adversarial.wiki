Below is a list of items which should ideally be addressed as part of the development and study of de-correlated tagger(s). Developers should feel free to assign themselves to any task they see fit.

## PUBNOTE
- **High priority**
    - [X] Infrastructure
        - [X] Decide on road-map/structure
        - [X] Create note skeleton
    - [ ] Ntuple production ([@asogaard])
        - [ ] Add N2-tool to ntuple-dumper
        - [ ] Get rel. 21 MC ntuples with N2 included
    - [ ] Adversarial training
        - [ ] Determine optimisation metric for adversary
        - [ ] Determine convergence condition for adversarial training
        - [ ] Get feedback from ATLAS Machine Learning Forum
    - [ ] Adaboost/uBoost optimisation ([@gmarceca])
    - [ ] Final classifier optimisation (already ~done)
    - [X] Implement simpler decorrelation methods (mass-reweighting, linear decorrelation loss)
    - [X] Finalise metrics, e.g. ROC-type plot of AUC vs. JSD @ fixed eff<sub>sig.</sub>, scanning lambda
- **Low priority**
    - [ ] Study adversarial training with flatness re-weighting
    - [ ] Determine scheme for feature selection
    - [ ] Parametrised training
        - [X] Request varied-mass signal samples in JETM6 ([@gmarceca])
            - Prodtask link: [https://prodtask-dev.cern.ch/prodtask/inputlist_with_request/15428/](https://prodtask-dev.cern.ch/prodtask/inputlist_with_request/15428/)
        - [ ] Run ntuple-dumper on varied-mass signal samples ([@gmarceca])
        - [ ] Implement parametrised training ([@gmarceca])

## Data studies
- [ ] Implementation in BoostedJetTaggers
- [ ] Get data/MC files from W/top-tagging CONF/paper
- [ ] Test on e.g. W/Z-peak in data

[@asogaard]: http://www.github.com/asogaard
[@gmarceca]: http://www.github.com/gmarceca