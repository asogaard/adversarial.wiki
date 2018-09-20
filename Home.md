# Instructions manual

Welcome to the adversarial wiki! For specific topics, see the table of contents on the right. Below, you will find details about what the point of the package is, what it contains, and how to use it.



## What's the point?

Substructure observables can be used to classify jets based on their radiation patterns, which is used e.g. for distinguishing hadronically decaying W bosons from non-resonant multijets. Additionally, machine learning (ML) methods can be used to combine several such observables into a more powerful classifier. 

However, these observables may be correlated with other properties of the jets, like its invariant mass, which leads to a sculpting of jet distributions when performing a selection on an observables with which they are correlated. This is shown in the below figure, from the [ATL-PHYS-PUB-2017-004](https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2017-004) note.

<img src="https://atlas.web.cern.ch/Atlas/GROUPS/PHYSICS/PUBNOTES/ATL-PHYS-PUB-2017-004/fig_10a.png" width="400">

Here, it is seen that the distribution of the invariant mass of multijets before any selection (green, hashed) is sculpted after performing a selection on the D<sub>2</sub> substructure observable (pink, line). Since signal process has a resonant mass, the invariant mass of the jet is a powerful discriminator against the non-resonant background. ML taggers approximately _learn_ the jet mass as a feature, and use this for discrimination, resulting in increased sculpting, leading the background distribution after performing a selection on an ML-tagger (red and blue, line) to resemble the signal distribution (yellow, hashed).

The aim of this package is to provide a range of tools to mitigate such (non-linear) correlation with the jet mass, for both single-variable and ML-based taggers.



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
    If the script complains about unknown variables or dividing by zero in `np.log`, or if you want to impose some selection before doing the conversion, you can edit [prepro/converterROOT.py:L143-L151](https://github.com/asogaard/adversarial/blob/master/prepro/converterROOT.py#L143-L151).

    Alternatively, if you don't have any data yourself and just want to run the package, you can use the [scripts/get_data.sh](https://github.com/asogaard/adversarial/blob/master/scripts/get_data.sh) script to download a pre-prepared HDF5 file:
    ```bash
    $ source scripts/get_data.sh
    ```

6. **Place your data somewhere convenient.** By default, all of the scripts in the package expects the input HDF5 file to be located in `input/data.h5`. If you used the [get_data.sh](https://github.com/asogaard/adversarial/blob/master/scripts/get_data.sh) script, it should have put the file in the correct place. Otherwise, you may want to move your own HDF5 file there. If you want to use a separate input directory, e.g. putting your HDF5 file at `my-test-input/data.h5` (the `data.h5` bit is hard-coded -- sorry) you can either use the `--input my-test-input/` flag which should be supported by all scripts, or you can change the default in [adversarial/utils/setup.py:L47](https://github.com/asogaard/adversarial/blob/master/adversarial/utils/setup.py#L47)

## What's in the box?

The `adversarial` package contains the following directories, in approximate order of when you'll need them:

* [envs](https://github.com/asogaard/adversarial/tree/master/envs) YAML files specifying the software environments, as set up using conda, which in the package is intended to run. These ensure that all of the necessary software libraries (ROOT, numpy, tensorflow, etc.) are installed.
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