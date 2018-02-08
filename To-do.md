Below is a list of items which should ideally be addressed as part of the development and study of de-correlated tagger(s). Developers should feel free to assign themselves to any task they see fit.

**PUBNOTE**
- [X] Request varied-mass signal samples in JETM6 ([@gmarceca])
    - Prodtask link: [https://prodtask-dev.cern.ch/prodtask/inputlist_with_request/15428/](https://prodtask-dev.cern.ch/prodtask/inputlist_with_request/15428/)
- [ ] Add N2-tool to ntuple-dumper
- [ ] Run ntuple-dumper on varied-mass signal samples ([@gmarceca])
- [ ] Implement parametrised training ([@gmarceca])
- [ ] Get rel. 21 MC ntuples
- [ ] Complete code restructuring ([@asogaard])
- [ ] Validation tests
- [X] Setup optimisation framework
- [X] Implement re-weighting for flat prior
- [ ] Perform adversarial training with flatness re-weighting
- [ ] Determine scheme for feature selection
- [ ] Optimise classifier
- [ ] Determine optimisation metric for adversary
- [ ] Determine convergence condition for adversarial training
- [X] uBoost implementation
- [X] uBoost comparison study
- [ ] uBoost optimisation

**Data studies**
- [ ] Implementation in BoostedJetTaggers
- [ ] Get data/MC files from W/top-tagging CONF/paper
- [ ] Test on e.g. W/Z-peak in data

[@asogaard]: http://www.github.com/asogaard
[@gmarceca]: http://www.github.com/gmarceca