# Instructions manual

Welcome to the adversarial wiki! For specific topics, see the table of contents on the right. Below, you will find details about what the point of the package is, what it contains, and how to use it.



## What's the point?

Substructure observables can be used to classify jets based on their radiation patterns, which is used e.g. for distinguishing hadronically decaying W bosons from non-resonant multijets. Additionally, machine learning (ML) methods can be used to combine several such observables into a more powerful classifier. 

However, these observables may be correlated with other properties of the jets, like its invariant mass, which leads to a sculpting of jet distributions when performing a selection on an observables with which they are correlated. This is shown in the below figure, from the [ATL-PHYS-PUB-2017-004](https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2017-004) note.

<img src="https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2017-004/fig_10a.png" width="400">

Here, it is seen that the distribution of the invariant mass of multijets before any selection (green, hashed) is sculpted after performing a selection on the D<sub>2</sub> substructure observable (pink, line). Since signal process has a resonant mass, the invariant mass of the jet is a powerful discriminator against the non-resonant background. ML taggers approximately _learn_ the jet mass as a feature, and use this for discrimination, resulting in increased sculpting, leading the background distribution after performing a selection on an ML-tagger (red and blue, line) to resemble the signal distribution (yellow, hashed).

The aim of this package is to provide a range of tools to mitigate such (non-linear) correlation with the jet mass, for both single-variable and ML-based taggers. The package provides **five different techniques** for constructing mass-decorrelated jet taggers:

1. **Designed decorrelated taggers (DDT):** Performs a linear transform of tau<sub>21</sub> vs. rho<sup>DDT</sup> = log[m<sup>2</sup> / (p<sub>T</sub> x 1 GeV)] for the dominant background to construct tau<sub>21</sub><sup>DDT</sup> which is independent of the jet mass and p<sub>T</sub> in a large region of phase-space. Only works for tau<sub>21</sub>.
2. **_k_-nearest neighbour regression (_k_-NN)**: Performs a non-parametric regression of the value of _any_ substructure variable _X_ which corresponds to a fixed background efficiency, as a function of (log p<sub>T</sub>, rho = log[m<sup>2</sup>/p<sub></sub>T<sup>2</sup>]) for the dominant background to construct _X_<sup>_k_-NN</sup> which is independent of the jet mass and pT throughout phase-space for a cut at the fixed target background selection efficiency.
3. **Convolved substructure:** In bins of the jet mass, this method convolved the _distribution_ of any jet substructure observable to morph it to become coherently closer to the distribution at some reference mass. This is intended to remove the dependence on mass of both the average of the distribution but also of higher-order moments. No independence of p<sub>T</sub>, and works best if the intrinsic shape if the substructure observable distributions at different masses are not too different.
4. **Boosting for uniform selection efficiency (uBoost):** Method for using adaptive boosting of decision trees (BDT) to penalise not just classification error but also non-uniformity in background selection efficiency wrt. some target variable, here the jet mass. p<sub>T</sub> dependence can be mitigated by re-weighting training data to uniformity in this variable; is able to reduce correlation with the jet mass, but features still remain.
5. **Adversarially trained neural networks (ANN):** A standard neural network (NN) classifier is pitted against an adversary network, tasked with inferring the jet mass from the classifier output and (optionally) additional, auxiliary variables (e.g. log p<sub>T</sub>); using gradient reversal, the classifier network is penalised if this is possible, and is therefore trained to make the tagger variable independent of the jet mass. This method is almost Pareto-efficient in terms of background rejection vs. mass-decorrelation (1/Jensen-Shannon divergence of pass- and fail jet mass distributions), but some p<sub>T</sub>-dependence remained despite re-weighting.

A study of the performance of each of these methods was conducted in [ATL-PHYS-PUB-2018-014](https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2018-014/). Each methods have pros and cons, as detailed in the PUB, so there is no one-size-fits-all solution to all analysis needs.



## How do I get started?

We'll assume that you are working on lxplus, and that you have a set of signal and background ROOT files containing features that you want to use for classification.

1. **Log on to lxplus.**
    ```bash
    $ ssh <username>@lxplus.cern.ch
    ```

2. **Clone the package.**
    ```bash
    $ git clone git@github.com:asogaard/adversarial.git
    $ cd adversarial
    ```

3. **Install miniconda and create the appropriate software environments.** Here you have two options: 
Either install it yourself using the utility script, following the prompts:
    ```bash
    $ source install.sh
    ```
    Make sure your install location is somewhere with sufficient space (> ca. 9 GB), so either your AFS workarea or EOS. Alternatively, use the common, maintained installation by doing:
    ```bash
    $ export PATH="/afs/cern.ch/work/a/asogaard/public/miniconda2/bin:$PATH"
    ```
    every time you start a clean shell.

4. **Activate the conda environment.** This can be done using the utility script:
    ```bash
    $ source activate.sh
    ```

5. **Convert your ROOT files to a single HDF5 file.** The package assumes the input is in the form of a single, flat HDF5 file (for speed and portability). To perform this conversion, you can use the [prepro/converterROOT.py](https://github.com/asogaard/adversarial/blob/master/prepro/converterROOT.py) script. To see how it is used, run the script with the help flag from the base of the package:
    ```bash
    $ python -m prepro.converterROOT --help
    ```
    This script takes a variable number of signal (`--sig`) and background (`--bkg`) ROOT files, each containing lists of events with some number of jets in them.<sup>1</sup> For the `--sig` and `--bkg` flags, you can use wildcards and specify a white space-separated list of multiple paths, e.g.: `--sig PATH1 PATH2/*.root MYDIR/*FILE3.root`. As an example, the conversion can be run as shown:
    ```bash
    $ MYBASEPATH=/afs/cern.ch/work/e/ehansen/public/DDT-studies-FourJets/
    $ python -m prepro.converterROOT --sig $MYBASEPATH/zprime/*zprime*.root \
                                     --bkg $MYBASEPATH/jetjet/*.root \
                                     --output mytest-susy-fourjet.h5
    ```
    If the script complains about unknown variables or dividing by zero in `np.log`, or if you want to impose some selection before doing the conversion, you can edit [prepro/converterROOT.py:L145-L153](https://github.com/asogaard/adversarial/blob/master/prepro/converterROOT.py#L145-L153).

    Alternatively, if you don't have any data yourself and just want to run the package, you can use the [scripts/get_data.sh](https://github.com/asogaard/adversarial/blob/master/scripts/get_data.sh) script to download a pre-prepared HDF5 file:
    ```bash
    $ source scripts/get_data.sh
    ```

6. **Place your data somewhere convenient.** By default, all of the scripts in the package expects the input HDF5 file to be located in `input/data.h5`. If you used the [get_data.sh](https://github.com/asogaard/adversarial/blob/master/scripts/get_data.sh) script, it should have put the file in the correct place. Otherwise, you may want to move your own HDF5 file there. If you want to use a separate input directory, e.g. putting your HDF5 file at `my-test-input/data.h5` (the `data.h5` bit is hard-coded -- sorry) you can either use the `--input my-test-input/` flag which should be supported by all scripts, or you can change the default in [adversarial/utils/setup.py:L47](https://github.com/asogaard/adversarial/blob/master/adversarial/utils/setup.py#L47)

7. **Train a first method.** Now you should be able to start using each of the five methods mentioned above. These are all implemented in the package's [run/](https://github.com/asogaard/adversarial/blob/master/run) directory. The simplest one is the DDT method. The [run/ddt/](https://github.com/asogaard/adversarial/blob/master/run/ddt) directory contains a script for performing the linear fit ([run/ddt/train.py](https://github.com/asogaard/adversarial/blob/master/run/ddt/train.py)) and a script for plotting the result ([run/ddt/test.py](https://github.com/asogaard/adversarial/blob/master/run/ddt/test.py)). To perform the fit yourself, you run:
    ```bash
    $ python -m run.ddt.train [--input my-test-input/]
    ```
    If you get errors talking about unknown variable names, you can edit the default tau<sub>21</sub>, rho<sup>DDT</sup>, and weight variable names in [run/ddt/common.py:L22-L24](https://github.com/asogaard/adversarial/blob/master/run/ddt/common.py#L22-L24).

    Once the DDT training script concludes, the trained model is saved in the [models/ddt/](https://github.com/asogaard/adversarial/blob/master/models/ddt) directory. It is pickled and gzipped for portability and size. This trained model can then be used for studies to test it's performance.

8. **Perform first test.** To test the DDT trained in the above item, you can run the following script:
    ```bash
    $ python -m run.ddt.test [--input my-test-input/]
    ```
    This loads in the trained model from the [models/ddt/](https://github.com/asogaard/adversarial/blob/master/models/ddt) directory and plots the profile of tau<sub>21</sub> vs. rho<sup>DDT</sup> before (red, open markers) and after (blue, filled markers) the transform, as well as the linear fit itself. Hopefully you'll see the transform make the profile flatter (in the fit range).

9. **Continue exploring.** Now you can tinker away with the DDT transform in [run/ddt/train.py](https://github.com/asogaard/adversarial/blob/master/run/ddt/train.py), perform additional studies in [run/ddt/test.py](https://github.com/asogaard/adversarial/blob/master/run/ddt/test.py), or start looking into the four other methods in the [run/](https://github.com/asogaard/adversarial/blob/master/run) directory -- they all have the same structure. Once you have trained a few different methods, you can start performing comparison tests. The [tests/studies](https://github.com/asogaard/adversarial/blob/master/tests/studies) directory already contains a lot of such studies in separate python scripts. These are run collectively using the [tests/comparison.py](https://github.com/asogaard/adversarial/blob/master/tests/comparison.py) script as:
    ```bash
    $ python -m tests.comparison [--input my-test-input/]
    ```
    Here, you can modify studies or add new one particular to your own analysis needs.


## What's in the box?

The `adversarial` package contains the following directories, in approximate order of when you'll encounter them:

* [envs](https://github.com/asogaard/adversarial/tree/master/envs): YAML files specifying the software environments, as set up using conda, which in the package is intended to run. These ensure that all of the necessary software libraries (ROOT, numpy, tensorflow, etc.) are installed.
* [prepro](https://github.com/asogaard/adversarial/tree/master/prepro): Scripts for preprocessing ROOT files and converting them to the supported HDF5 file format.
* [run](https://github.com/asogaard/adversarial/tree/master/run): Contains one sub-directory for each mass-decorrelation method, each of these then contains scripts for training and testing the methods.
* [models](https://github.com/asogaard/adversarial/tree/master/models): Where all trained models are stored.
* [tests](https://github.com/asogaard/adversarial/tree/master/tests): Holds all perfomance and validation tests to study the different mass-decorrelation methods.
* [configs](https://github.com/asogaard/adversarial/tree/master/configs): Configuration files for the neural network classifier, specifying the architecture, training procedure, etc.
* [optimisation](https://github.com/asogaard/adversarial/tree/master/optimisation): Scripts for performing Bayesian optimisation of neural network hyper-parameters.
* [adversarial](https://github.com/asogaard/adversarial/tree/master/adversarial): Common definitions.
* [scripts](https://github.com/asogaard/adversarial/tree/master/scripts): Common bash scripts.
* [fixes](https://github.com/asogaard/adversarial/tree/master/fixes): Miscellaneous minor patch files.

---
<sup>1</sup> Notice that currently, all variable length branches in the ROOT files are treated the same. This means that if you are requesting only the two leading jets (`--nleading 2`), then only the two first entries in each vector-like container is kept, which may also include e.g. tracks.